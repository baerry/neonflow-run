# NeonFlow

NeonFlow is a BPMN 2.0 workflow engine written in Rust, with a modeller for drawing processes and a monitor for running them.

This repository is where you get it running and report problems. The images are public; the source code is not yet.

| Image | What it is | Address after start |
|---|---|---|
| `ghcr.io/baerry/neonflow-engine` | The engine and its HTTP API | http://localhost:3000 |
| `ghcr.io/baerry/neonflow-modeller` | Draw processes, forms and decisions, and deploy them | http://localhost:5174 |
| `ghcr.io/baerry/neonflow-monitor` | Watch and operate processes, work on tasks, manage users | http://localhost:5175 |
| `ghcr.io/baerry/neonflow-docs` | The documentation | http://localhost:4173 |
| `ghcr.io/baerry/neonflow-connectors` | Optional worker for REST, email, Slack and more | |

Images are built for `linux/amd64` and `linux/arm64`.

> **Early release.** Until 1.0.0 a minor version may change how something behaves. The [release notes](release-notes/) say so at the top: read them before you upgrade.

## Start

You need Docker with Compose.

1. Download [`docker-compose.yaml`](docker-compose.yaml) and [`.env.example`](.env.example) into an empty folder.
2. Copy `.env.example` to `.env` and fill in the database password, the signing secret and the administrator password.
3. Start it:

   ```sh
   docker compose up -d
   ```

4. Open the monitor at http://localhost:5175, keep the engine address it proposes and sign in as `admin` with the password from `.env`.

To try it: draw a process in the modeller, deploy it, then start it from the monitor.

## Signing in

In releases after 0.4.0 the monitor and the modeller reach the engine at their own `/api`, and keep a sign-in to it in a cookie that scripts cannot read. No token is written to the browser's storage, and you sign in once after the upgrade.

The cookie is used over HTTPS, and over plain HTTP only at `localhost`, `127.0.0.1` and `[::1]`; elsewhere the sign-in lasts until the tab is reloaded. A proxy that you put in front of an app must pass on the `Host` and `Origin` headers as the browser sent them.

## Connectors

The connector worker signs in to the engine like any user.

1. In the monitor, open **Admin**, and make a user with the `operator` role.
2. Put its name and password in `.env` as `NEONFLOW_CONNECTORS_USERNAME` and `NEONFLOW_CONNECTORS_PASSWORD`.
3. Check the settings and start the worker.

   ```sh
   docker compose --profile connectors run --rm --no-deps connectors-check
   docker compose --profile connectors up -d
   ```

The profile runs `connectors-check` automatically before the worker starts. It exits once and names any missing or blank settings without printing their values. If startup fails, inspect `docker compose --profile connectors logs connectors-check`, correct `.env` and rerun `up`. The check verifies presence only. Confirm successful operator sign-in with `docker compose --profile connectors logs --tail 50 connectors`. The base stack needs no connector credentials.

## Check readiness

`/health` only says that the engine process is alive. `/ready` answers HTTP 503 when PostgreSQL does not answer, and the Compose probe uses it. Check `docker compose ps` and `curl -fsS http://localhost:3000/ready`. A 503 means the process is alive but storage needs attention. Compose gates dependent startup. It won't stop running services during a later outage. The engine of 0.3.0 and earlier has no `/ready`, so this Compose file needs 0.4.0 or later.

## Back up

These examples use a POSIX shell in the installation directory. Select the active project and its profile in each new shell, including for restore, upgrade and shutdown. Stop on any failed command.

```sh
export COMPOSE_PROFILES=connectors  # Worker installations
# For a base installation instead, run unset COMPOSE_PROFILES
docker compose ls
docker compose config --services
docker compose images
```

Record the backup time, project name, image versions and digests, PostgreSQL major version, key row counts and a few workflow IDs and states. Pause writes for an exact comparison. Protect a separate copy of the matching Compose file, `.env` and external secrets.

```sh
set -eu
umask 077
backup="neonflow-$(date -u +%Y%m%dT%H%M%SZ)"
mkdir "$backup"
docker compose exec -T postgres pg_dump -U neonflow -Fc -f "/tmp/$backup.dump" neonflow
docker compose cp "postgres:/tmp/$backup.dump" "$backup/neonflow.dump"
docker compose exec -T postgres rm "/tmp/$backup.dump"
```

Keep a protected copy off the host. Rehearse the copied archive before relying on it.

## Restore into a separate project

### Verify the data first

Use the saved configuration in a separate directory. Match `NEONFLOW_VERSION` and the PostgreSQL major version to the backup. Select the profile above and set `backup` to the directory containing the copied archive. These commands assume the default project-scoped volume. If you customized storage, confirm the restore cannot mount the original volume or bind path. Use a fresh project name on every attempt.

```sh
set -eu
test -s "$backup/neonflow.dump"
target="nf-restore-$(date -u +%Y%m%d%H%M%S)"
echo "$target"
docker compose -p "$target" config --services
docker compose -p "$target" config --images
docker compose -p "$target" up -d --wait postgres
docker compose -p "$target" cp "$backup/neonflow.dump" postgres:/tmp/restore.dump
docker compose -p "$target" exec -T postgres pg_restore --list /tmp/restore.dump >/dev/null
docker compose -p "$target" exec -T postgres pg_restore -U neonflow -d neonflow \
  --exit-on-error --single-transaction /tmp/restore.dump
docker compose -p "$target" exec -T postgres rm /tmp/restore.dump
docker compose -p "$target" exec -T postgres psql -U neonflow -d neonflow -v ON_ERROR_STOP=1 <<'SQL'
SELECT count(*) AS definitions FROM process_definitions;
SELECT count(*) AS instances FROM runners;
SELECT count(*) AS user_tasks FROM tasks;
SELECT id, definition_id, status, current_activity_id FROM runners ORDER BY id LIMIT 10;
SQL
```

Compare counts, workflow IDs, states and pending work against the backup record. Query specific IDs if needed. A readable listing alone can miss truncated data. On any failure or discrepancy, stop here. Leave the source untouched and repeat with a fresh project after investigating. End a rehearsal here. Starting the engine can resume timers and jobs even before anyone signs in.

### Cut over after verification

1. Block traffic, pause external workers and isolate outbound effects. In the **original** installation with its original profile, run `docker compose stop`, then `docker compose up -d --wait postgres` and take a final backup. Stop the original project again. Retain its volume, configuration and images until acceptance. For migration, verify this final snapshot in a fresh project as above. For recovery to an earlier time, confirm the intended snapshot and reconcile later work before switching.
2. On the **target**, confirm the recorded project name and profile. A base installation lists five services. With `COMPOSE_PROFILES=connectors` expect seven entries, including `connectors` and the one-shot `connectors-check`. Run `docker compose -p "$target" run --rm --no-deps connectors-check` before cutover. After startup, six services stay running and the check exits with code zero. Check the worker and engine image tags match. Verify `NEONFLOW_CONNECTORS_USERNAME` and `NEONFLOW_CONNECTORS_PASSWORD` against the restored operator account. Restore the required `NEONFLOW_SECRET_*` mappings, values and `NEONFLOW_CONNECTORS_ALLOWED_HOSTS`. Keep real destinations isolated until it is safe to resume pending work.
3. With the original services stopped, start the verified project. The default ports must be free.

   ```sh
   docker compose -p "$target" up -d --wait
   docker compose -p "$target" ps
   curl -fsS http://localhost:3000/ready
   ```

4. Confirm `/ready` answers, sign in and check the sample instances again. With connectors, check `docker compose -p "$target" logs --tail 50 connectors` for successful sign-in. Run a synthetic REST task against an approved test endpoint and verify its response and completion. Resolve unexpected pending work before reopening traffic.
5. Record the new active project. Use `-p "$target"` or set `COMPOSE_PROJECT_NAME` in the target directory for future commands. If acceptance fails, stop the target with its profile, reconcile writes and external effects, then restart the retained original project from its directory with its original profile and versions. Never run both sets of workers against live destinations.

## Upgrade

1. Read the [release notes](release-notes/) of every version after yours.
2. Take and verify a backup. An older version may need the pre-upgrade snapshot after database changes.
3. In the active project select the same profile as above. Set `NEONFLOW_VERSION` to the new release. Check that the selected services include the worker if used and that its version matches the engine.

   ```sh
   docker compose config --services
   docker compose config --images
   docker compose pull
   docker compose up -d --wait
   docker compose ps
   ```

## Stop

Select the active project and the same profile used at startup. For a worker installation, run `export COMPOSE_PROFILES=connectors` first, including in a new shell.

```sh
docker compose stop
```

The data stays in the project volume. Removing the volume deletes the database. Stopping can take up to 30 seconds with the connectors: the worker is given that long to finish the jobs it has.

## Report a problem or ask for something

[Open an issue](../../issues/new/choose). Include the version and what you did, what you expected and what happened. A diagram that shows the problem helps most. Issues are public: leave out passwords, keys and personal data.

Security problems are reported in private: see [SECURITY.md](SECURITY.md).

## License

NeonFlow is free to use: to run your own business, also inside a company, and for personal, educational and other noncommercial purposes. **Selling it needs permission**, and so does offering it to others as a service or including it in a product you sell. Open an issue to ask.

The terms are in [LICENSE.md](LICENSE.md), and they decide, not this summary. The images also contain open source software by others, under its own licenses.

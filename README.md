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

4. Open the monitor at http://localhost:5175, keep the engine address `http://localhost:3000` and sign in as `admin` with the password from `.env`.

To try it: draw a process in the modeller, deploy it, then start it from the monitor.

## Connectors

The connector worker signs in to the engine like any user.

1. In the monitor, open **Admin**, and make a user with the `operator` role.
2. Put its name and password in `.env` as `NEONFLOW_CONNECTORS_USERNAME` and `NEONFLOW_CONNECTORS_PASSWORD`.
3. Start it:

   ```sh
   docker compose --profile connectors up -d
   ```

## Back up

```sh
docker compose exec postgres pg_dump -U neonflow -f /tmp/backup.sql neonflow
docker compose cp postgres:/tmp/backup.sql neonflow-backup.sql
```

To restore it, set `NEONFLOW_VERSION` in `.env` to the version the backup was made with. The first command **deletes what is in the database now**.

```sh
docker compose down -v
docker compose up -d --wait postgres
docker compose cp neonflow-backup.sql postgres:/tmp/backup.sql
docker compose exec postgres psql -U neonflow -d neonflow -v ON_ERROR_STOP=1 -f /tmp/backup.sql
docker compose up -d
```

## Upgrade

1. Read the [release notes](release-notes/) of every version after yours.
2. Back up. An upgrade changes the database, and an older version may not start on it afterwards. Going back means restoring the backup.
3. Set `NEONFLOW_VERSION` in `.env` to the new version, then:

   ```sh
   docker compose pull
   docker compose up -d
   ```

   Add `--profile connectors` to both if you run the connector worker. Keep it on the same version as the engine.

## Stop

```sh
docker compose down
```

Your data stays. `docker compose down -v` **deletes it**.

## Report a problem or ask for something

[Open an issue](../../issues/new/choose). Include the version and what you did, what you expected and what happened. A diagram that shows the problem helps most. Issues are public: leave out passwords, keys and personal data.

Security problems are reported in private: see [SECURITY.md](SECURITY.md).

## License

NeonFlow is free to use: to run your own business, also inside a company, and for personal, educational and other noncommercial purposes. **Selling it needs permission**, and so does offering it to others as a service or including it in a product you sell. Open an issue to ask.

The terms are in [LICENSE.md](LICENSE.md), and they decide, not this summary. The images also contain open source software by others, under its own licenses.

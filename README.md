# Radicle Seed + Explorer (Docker Compose)

This repository runs a Radicle node (`rad` + `radicle-httpd`) and a Radicle Explorer UI using Docker Compose.

## What this stack includes

- `node` service
  - Debian-based image with `radicle` installed from the official APT repo
  - Runs:
    - `radicle-httpd` on `0.0.0.0:8080`
    - `rad node start --foreground`
  - Persists Radicle state in a Docker named volume: `rad_home`
- `explorer` service
  - Builds Radicle Explorer from `https://github.com/radicle-dev/radicle-explorer`
  - Serves static files with Nginx
  - Uses runtime config mounted from `explorer/config.runtime.json`

## Prerequisites

- Docker
- Docker Compose (v2)
- Internet access during image build (downloads Radicle packages and clones explorer source)

## Quick start

1. Build and start services:

```bash
docker compose up --build -d
```

2. Follow logs:

```bash
docker compose logs -f node explorer
```

3. Open services:

- Explorer UI: `http://localhost:8081`
- Node HTTP API (`radicle-httpd`): `http://localhost:8080`
- Radicle P2P port: `localhost:8776`

## Service and port mapping

From `docker-compose.yaml`:

- `8776:8776` -> Radicle node P2P
- `8080:8080` -> `radicle-httpd`
- `8081:80` -> Explorer (Nginx)

## Configuration

### Node config

Node settings are in `node/config.json`:

- `alias`: node alias
- `listen`: bind address (`0.0.0.0:8776`)
- `externalAddresses`: public address announced to peers
- `seedingPolicy.default`: currently set to `block`

If you change hostnames/ports, update `externalAddresses` to a reachable public address.

### Explorer runtime config

Explorer runtime settings are in `explorer/config.runtime.json` and mounted as `/usr/share/nginx/html/config.json`.

By default it points explorer to:

- `scheme`: `http`
- `hostname`: `localhost`
- `port`: `8080`

### Persistence

Radicle state is persisted in Docker volume `rad_home` mounted at:

- `/home/seed/.radicle`

## Common commands

Start in foreground:

```bash
docker compose up --build
```

Stop services:

```bash
docker compose down
```

Stop and remove volume (deletes node state):

```bash
docker compose down -v
```

Rebuild without cache:

```bash
docker compose build --no-cache
```

Open a shell in node container:

```bash
docker compose exec node sh
```

## Notes

- Explorer image currently clones the upstream repository at build time, so builds are not pinned unless you set a specific tag/commit in `explorer/Dockerfile`.
- `radicle-httpd` and `rad node` are started together by `node/entrypoint.sh`.

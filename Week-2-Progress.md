# Week 2 - Docker & Bash orchestration

## Done

- **#10** postgres container in `start.sh`, waits with `pg_isready` (PR #16)
- **#11** app image is built in `start.sh` and runs as `sis-app` on `sis-net`, new `./sis` wrapper (PR #17)
- **#12** `status.sh` shows network, volume, containers and if postgres accepts connections (PR #18)
- **#14** bug: plain `shellcheck scripts/*.sh` failed (SC1091), fixed with `.shellcheckrc` (PR #15)

## Problems I ran into

- `postgres:latest` is now 19, the data dir layout changed in 18+. Volume is mounted on `/var/lib/postgresql` so it works with both.
- On first start postgres runs a temp server only on the unix socket, so `pg_isready` checks over TCP (`-h 127.0.0.1`) to not say "ready" too early.
- Docker Desktop adds a provenance attestation with a timestamp to every build, so the image id changed every time and `start.sh` recreated the app container on every run. Fixed with `--provenance=false`.
- When Docker Desktop is closed the scripts failed without a message, added `require_docker`.

## Still open

- **#13** push the image to Docker Hub (needs the Docker Hub account)

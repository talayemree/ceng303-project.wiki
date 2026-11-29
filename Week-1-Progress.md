# Week 1 Progress (25.11 - 01.12)

## Done

- Created the repo with `main` and `develop`, both protected with a ruleset (PR required, no force push / delete)
- PR template with a self-review checklist and issue templates (#1)
- C++ skeleton with CMake, `sis --help` and `sis --version` work (#2)
- Multi-stage Dockerfile, final image runs as non-root user (#3)
- `start.sh` / `stop.sh` skeleton: network + volume creation is idempotent, shellcheck clean (#4)
- Milestones for all 3 weeks, issues for week 1 and 2, project board
- Dev environment: WSL2 Ubuntu 24.04 with g++, cmake, libpqxx-dev, postgresql-client, shellcheck

## Problems I ran into

- Ubuntu first-run setup got stuck at "waiting for OOBE". Terminated the distro and ran the setup again, then it worked.
- First `git push` was rejected (403) because git was using the credentials of another GitHub account. Fixed by setting the username for this repo only.
- Docker is not reachable from inside Ubuntu yet, WSL integration in Docker Desktop still needs to be turned on (#5).

## Plan for week 2

- run postgres container and wait with `pg_isready` (#10)
- build and run the app container on `sis-net` (#11)
- `status.sh` (#12)
- first image push to Docker Hub (#13)

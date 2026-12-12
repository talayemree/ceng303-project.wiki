# Problems and fixes

Things that went wrong during the project and how they were solved.

| Problem | Cause | Fix |
|---------|-------|-----|
| `shellcheck scripts/*.sh` failed with SC1091 | it can't follow `source lib/common.sh` without `-x` | `.shellcheckrc` with `external-sources=true` (#14, PR #15) |
| the usual volume path `/var/lib/postgresql/data` doesn't fit `postgres:latest` | since postgres 18 the image keeps its data in a versioned folder under `/var/lib/postgresql` | mount the volume at `/var/lib/postgresql` (PR #16) |
| `start.sh` said "ready" too early on the first start | during init postgres only listens on the unix socket | `pg_isready -h 127.0.0.1` checks over TCP (PR #16) |
| app container was recreated on every `start.sh` | Docker Desktop adds a provenance attestation, so the image id changes every build | `docker build --provenance=false` (PR #17) |
| first CI run: docker build failed | `tests/` is not copied into the image but cmake tried to build the tests | `-DSIS_BUILD_TESTS=OFF` in the Dockerfile (PR #27) |
| CI warning about Node 20 | old `actions/checkout` version | `actions/checkout@v5` (PR #27) |
| reading the log with Git Bash failed | Git Bash turns `/var/log/...` into a Windows path | `MSYS_NO_PATHCONV=1 docker exec ...` |

# SIS Term Project

Student Information System for the System Programming course: a C++ command line app that stores students in PostgreSQL. Everything runs in Docker containers and is started with plain Bash scripts (no docker-compose).

## Pages

- [[Week 1 Progress|Week-1-Progress]]
- [[Week 2 Progress|Week-2-Progress]]
- [[Week 3 Progress|Week-3-Progress]]
- [[Testing]]
- [[Logging]]
- [[Problems and Fixes|Problems-and-Fixes]]

Install guide and user manual are in the repo: [INSTALL.md](https://github.com/talayemree/ceng303-project/blob/develop/INSTALL.md), [MANUAL.md](https://github.com/talayemree/ceng303-project/blob/develop/MANUAL.md)

## Links

- Project board: https://github.com/users/talayemree/projects/1
- Milestones: https://github.com/talayemree/ceng303-project/milestones
- CI runs: https://github.com/talayemree/ceng303-project/actions
- Docker Hub image: https://hub.docker.com/r/talayemree/sis-project-app

## Workflow

- `main` = stable, `develop` = integration, `feature/*` = one branch per task
- every change goes through a PR into `develop` with the self-review checklist
- `main` and `develop` are protected (PR required, no force push, no delete)
- CI (shellcheck, build + tests, docker build) runs on every PR

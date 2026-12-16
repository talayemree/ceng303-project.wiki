# Week 3 - CRUD, tests & release

## Done

- **#19** `sis add / list / update / delete` work against postgres with libpqxx (PR #26)
  - every write runs in its own transaction
  - input is checked before connecting: id only digits, names without digits (Turkish letters ok), dept 2-10 letters, email format
  - duplicate id / email gives a clear message
  - exit codes: 0 ok, 1 bad input, 2 not found / duplicate, 3 db error
- **#20** `reset.sh` wipes the data volume and starts clean, asks first (`--yes` to skip) (PR #28)
- **#21** 17 unit tests + 9 db tests with ctest (PR #27)
- **#22** GitHub Actions: shellcheck, build + tests with a postgres service, docker build (PR #27)
- **#13** `push.sh` + first push to Docker Hub, `talayemree/sis-project-app:v1.0` and `:latest` are public (PR #29)
- **#23** every command is logged to `/var/log/sis/sis.log` with time, result and error, passwords masked (PR #30)
- **#24** INSTALL.md and MANUAL.md, README updated (PR #31)

## Notes

- db tests only run when `PGDATABASE` contains "test", so they can never wipe the real `sis_db`
- first CI run failed: the Docker image doesn't contain `tests/` but cmake tried to build them. Fixed with `-DSIS_BUILD_TESTS=OFF` in the Dockerfile. Good thing CI caught it, start.sh would have broken too.

- before the release I followed INSTALL.md and MANUAL.md from a clean clone with a fresh database, outputs and exit codes matched

## Release

- **#25** version is 1.0.0 (PR #32), develop merged into main (PR #33), tag `v1.0`
- image pushed again as `v1.0` and `latest`, pulled it back and `sis --version` prints 1.0.0

All issues are closed.

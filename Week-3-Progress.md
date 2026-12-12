# Week 3 - CRUD, tests & release

## Done so far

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

- `sis --version` still says 0.1.0, has to be bumped before the release

## Todo

- **#25** version 1.0.0, merge develop into main, tag v1.0, push the image again

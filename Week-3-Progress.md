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

## Notes

- db tests only run when `PGDATABASE` contains "test", so they can never wipe the real `sis_db`
- first CI run failed: the Docker image doesn't contain `tests/` but cmake tried to build them. Fixed with `-DSIS_BUILD_TESTS=OFF` in the Dockerfile. Good thing CI caught it, start.sh would have broken too.

## Todo

- **#23** logging
- **#24** INSTALL.md and MANUAL.md
- **#13** / **#25** Docker Hub push, v1.0 tag, merge to main

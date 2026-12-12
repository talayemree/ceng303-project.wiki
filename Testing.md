# Testing

```bash
cmake -S . -B build
cmake --build build
ctest --test-dir build --output-on-failure
```

## unit_tests (21)

No database needed.

- validation: id, names (Turkish letters, length counted in characters not bytes), dept, email
- option parsing: unknown / duplicate options, missing values
- logger: line format, password masking, `SIS_LOG_FILE`, appending to the file

## db_tests (9)

Run against a real postgres, only if `PGDATABASE` contains `test`, otherwise they exit with 77 and ctest shows them as skipped. This way they can never delete the real `sis_db`.

- schema can be created twice
- add + list, ordering
- duplicate id, duplicate email
- update changes only the given fields, unknown id, unknown column
- a failed update is rolled back
- delete twice

Locally with a throwaway container:

```bash
docker run -d --name sis-test-pg -p 127.0.0.1:55432:5432 \
  -e POSTGRES_USER=sis_user -e POSTGRES_PASSWORD=test -e POSTGRES_DB=sis_test postgres:latest
PGHOST=127.0.0.1 PGPORT=55432 PGUSER=sis_user PGPASSWORD=test PGDATABASE=sis_test \
  ctest --test-dir build --output-on-failure
docker rm -f sis-test-pg
```

## CI

`.github/workflows/ci.yml` runs on every push / PR to `main` and `develop`:

1. `shellcheck` on all scripts
2. build with `-Werror` + all tests against a postgres service container
3. docker build + `--version` smoke test

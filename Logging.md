# Logging

Every `sis` command (except `--help` / `--version`) writes one line to a log file:

```
2026-12-12T14:59:12Z INFO  add --id 220201099 --name "Ayşe Gül" --surname Test --dept ce --email Ayse@Test.com -> ok
2026-12-12T14:59:12Z ERROR update --id 999 --name X -> exit 2: no student with id 999
```

- time is UTC, then the level (`INFO` = ok, `ERROR` = exit code is not 0), the command line and the result
- location: `SIS_LOG_FILE`, in the image `/var/log/sis/sis.log`, without the variable `~/sis.log`
- anything like `password=...` or `--password x` is replaced with `***` before writing
- if the file can't be written the command still runs, there is only one warning on stderr

Read it:

```bash
docker exec sis-app tail -20 /var/log/sis/sis.log
```

Code: `include/sis/logger.hpp`, `src/logger.cpp`, unit tests in `tests/unit_tests.cpp` (PR #30).

The log lives inside the app container, so it starts empty when the container is recreated (for example after a new image). Good enough for this project, a volume would be the next step.

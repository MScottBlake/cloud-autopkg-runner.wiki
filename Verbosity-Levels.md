# Verbosity Levels

Verbosity Levels can be set using the command line argument `-v` (or `--verbose`) or using `settings.verbosity_level` in Python.

```bash
cloud-autopkg-runner -vv --recipe Firefox.pkg.recipe
```

```python
from cloud_autopkg_runner import Settings

settings = Settings()
settings.verbosity_level = 2
```

These statements are identical; they both set the verbosity level to 2.

| Verbosity Level      | Log Level | Description                                                   |
| -------------------- | --------- | ------------------------------------------------------------- |
| 0 (Default)          | ERROR     | Displays only error messages.                                 |
| 1 (`-v`)             | WARNING   | Displays warning messages in addition to errors.              |
| 2 (`-vv`)            | INFO      | Displays informational messages, warnings, and errors.        |
| 3 (`-vvv` or higher) | DEBUG     | Displays detailed debug messages, info, warnings, and errors. |

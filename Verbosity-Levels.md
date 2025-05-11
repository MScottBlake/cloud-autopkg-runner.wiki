# Verbosity Levels

Verbosity Levels can be set using the command line argument `-v` or using `settings.verbosity_level = 1` in Python.

```bash
uv run cloud-autopkg-runner -vv --recipe Firefox.pkg.recipe
```

```python
from cloud_autopkg_runner import Settings

settings = Settings()
settings.verbosity_level = 2
```

These statements are identical; they both set the verbosity level to 2.

| Verbosity Level | Script Output                              |
| --------------- | ------------------------------------------ |
| 0               | Display errors only.                       |
| 1 (`-v`)        | Display warnings and errors.               |
| 2 (`-vv`)       | Display info, warnings, and errors.        |
| 3 (`-vvv`)      | Display debug, info, warnings, and errors. |

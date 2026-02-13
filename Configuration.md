# Configuration

Cloud AutoPkg Runner supports flexible configuration from multiple sources. This allows you to define settings globally, per-environment, or for individual runs.

## Configuration Sources and Precedence

Configuration settings are resolved in the following order, with later sources overriding earlier ones:

1. **Configuration Files:** Settings defined in `config.toml` or `pyproject.toml`.
1. **Command-Line Arguments:** Values provided directly on the command line take the highest precedence.

## Configuration Files

Cloud AutoPkg Runner automatically discovers and loads configuration from `config.toml` or `pyproject.toml` files in the current working directory.

### `config.toml`

You can create a `config.toml` file in your project's root directory. All Cloud AutoPkg Runner specific settings should be placed under the `[cloud_autopkg_runner]` table:

```toml
# config.toml
[cloud_autopkg_runner]
cache_plugin = "sqlite"
cache_file = "metadata_cache.sqlite"
max_concurrency = 8
log_file = "runner.log"
verbosity_level = 2

[tool.cloud_autopkg_runner.input_variables]
KEY1 = "VALUE"
KEY2 = "VALUE"
```

### `pyproject.toml`

If your project already uses `pyproject.toml` (e.g., for Python packaging), you
can integrate Cloud AutoPkg Runner's configuration within the
`[tool.cloud_autopkg_runner]` table:

```toml
# pyproject.toml
[tool.cloud_autopkg_runner]
cache_plugin = "json"
cache_file = "metadata_cache.json"
max_concurrency = 4

[tool.cloud_autopkg_runner.input_variables]
KEY1 = "VALUE"
KEY2 = "VALUE"
```

### Available Configuration Options

The following options can be configured in your `config.toml` or `pyproject.toml` file. Refer to the [[Command Line Arguments|Command-Line-Arguments]] for detailed descriptions of each option.

- `autopkg_pref_file`
- `azure_account_url`
- `cache_file`
- `cache_plugin`
- `cloud_container_name`
- `log_file`
- `log_format`
- `max_concurrency`
- `post_processors`
- `pre_processors`
- `recipe_timeout`
- `recipes`
- `report_dir`
- `verbosity_level`

## Command Line (CLI)

If you are using Cloud AutoPkg Runner as a command line tool, configuration
options can also be set as command line arguments. These arguments take
precedence over settings in configuration files.

Please refer to the [[Command Line Arguments|Command-Line-Arguments]] for a
description of each argument.

## Python Import

When using Cloud AutoPkg Runner as a Python import, settings can be
programmatically controlled using the `Settings` class. This allows for dynamic
configuration within your Python applications.

```python
from cloud_autopkg_runner import Settings
from pathlib import Path

settings = Settings()

# Logging
settings.log_file = Path("autopkg_runner.log")
settings.log_format = "json"
settings.verbosity_level = 2

# Execution
settings.max_concurrency = 10
settings.recipe_timeout = 600 # 10 minutes
settings.report_dir = Path("recipe_reports/")
settings.recipes = ["Firefox.download.recipe", "GoogleChrome.download.recipe"]

# Cache
settings.cache_plugin = "json"
settings.cache_file = "metadata_cache.json"
settings.cloud_container_name = "my-bucket" # For cloud plugins
settings.azure_account_url = "https://myaccount.blob.core.windows.net"

# Processors
settings.pre_processors = ["com.example/ExamplePreProcessor"]
settings.post_processors = ["com.example/ExamplePostProcessor"]

# AutoPkg
settings.autopkg_pref_file = Path("/Library/Application Support/AutoPkg/Preferences.plist")
```

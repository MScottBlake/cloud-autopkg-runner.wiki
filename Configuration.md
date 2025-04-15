# Configuration

Since Cloud AutoPkg Runner is a wrapper for AutoPkg, it makes use of [AutoPkg Preferences](https://github.com/autopkg/autopkg/wiki/Preferences) for core features like finding the overrides directory, looking up recipes, etc.

Specific options can be  configured in one of two ways, depending on how you are using the tool.

## Command Line (CLI)

If you are using Cloud AutoPkg Runner as a command line tool, configuration options are set as command line arguments.

Please refer to the [[Command Line Arguments|Command-Line-Arguments]] for a description of each argument.

## Python Import

If you are using Cloud AutoPkg Runner as a Python import, most of the same options are available, but they are set using the `AppConfig` class.

```python
from cloud_autopkg_runner import AppConfig

AppConfig.set_config(
    cache_file="metadata_cache.json",
    log_file="autopkg_runner.log",
    max_concurrency=10,
    report_dir="recipe_reports/",
    verbosity_level=1,
)
```

# Configuration

Since Cloud AutoPkg Runner is a wrapper for AutoPkg, it makes use of [AutoPkg Preferences](https://github.com/autopkg/autopkg/wiki/Preferences) for core features like finding the overrides directory, looking up recipes, etc.

Specific options can be  configured in one of two ways, depending on how you are using the tool.

## Command Line (CLI)

If you are using Cloud AutoPkg Runner as a command line tool, configuration options are set as command line arguments.

Please refer to the [[Command Line Arguments|Command-Line-Arguments]] for a description of each argument.

## Python Import

If you are using Cloud AutoPkg Runner as a Python import, most of the same options are available, but they are set using `Settings()`.

```python
from cloud_autopkg_runner import Settings

settings = Settings()
settings.cache_plugin = "json"
settings.cache_file = "metadata_cache.json"
settings.log_file = "autopkg_runner.log"
settings.max_concurrency = 10
settings.pre_processors = ["com.example/ExamplePreProcessor"]
settings.post_processors = ["com.example/ExamplePostProcessor"]
settings.report_dir = "recipe_reports/"
settings.verbosity_level = 1
```

# Example Usage (CLI)

The `cloud-autopkg-runner` library provides a command-line interface (CLI) for running AutoPkg recipes. [uv](https://docs.astral.sh/uv/) is recommended (`uv run cloud-autopkg-runner [OPTIONS]`), but you can also call it from the command line as a Python module (`python3 -m cloud_autopkg_runner [OPTIONS]`).

Please refer to [[Command Line Arguments|Command-Line-Arguments]] for a complete list of available command line arguments.

> [!NOTE]
> For simplicity, the examples in this document will assume you are using `uv` and installed with `uv tool install cloud-autopkg-runner`.

## Running Recipes

### Running a Single Recipe

```bash
cloud-autopkg-runner --recipe Firefox.pkg.recipe
```

### Running Multiple Recipes

```bash
cloud-autopkg-runner --recipe Firefox.pkg.recipe --recipe GoogleChrome.pkg.recipe
```

### Specifying a Recipe List from a JSON File

Create a JSON file (`recipes.json`) containing a list of recipe names:

```json
[
    "GoogleChrome.pkg.recipe",
    "MicrosoftEdge.pkg.recipe"
]
```

Then, run the recipes using the `--recipe-list` option:

```bash
cloud-autopkg-runner --recipe-list recipes.json
```

### Specifying a Recipe List and an Individual Recipe

You can use a combination of these command line arguments for maximum flexibility. Cloud AutoPkg Runner will combine the lists, de-duplicating recipes.

```bash
cloud-autopkg-runner --recipe Firefox.pkg.recipe  --recipe-list recipes.json
```

## Configuration File Usage

You can specify a configuration file to load settings. You can specify it with `--config-file`. Otherwise, settings found in `config.toml` or `pyproject.toml` will be auto-loaded.

```toml
# config-prod.yoml
[cloud_autopkg_runner]
recipes = [
    "GoogleChrome.pkg.recipe",
    "MicrosoftEdge.pkg.recipe"
]
```

```bash
cloud-autopkg-runner --config-file config-prod.toml
```

## Setting the Verbosity Level

Use the `-v` option to control the verbosity level. You can specify it multiple times for increased verbosity (e.g., `-vvv`). Refer to [[Verbosity Levels|Verbosity-Levels]] for more information.

```bash
cloud-autopkg-runner -vv --recipe Firefox.pkg.recipe
```

## Specifying Log Options

### Specifying a Log File

All logging is sent to the screen (`stdout`) according to the verbosity level. Use the `--log-file` option to send all output (regardless of verbosity level) to a log file as well.

```bash
cloud-autopkg-runner --log-file /path/to/autopkg_runner.log --recipe Firefox.pkg.recipe
```

### Specifying a Log Format

You can also specify the log format for the log file using `--log-format`.

```bash
cloud-autopkg-runner --log-file /path/to/autopkg_runner.log --log-format json --recipe Firefox.pkg.recipe
```

## Specifying a Report Directory

Cloud AutoPkg Runner calls each recipe with the `--report-plist` AutoPkg argument. If you need to save this output, specify a report directory with `--report-dir`.

```bash
cloud-autopkg-runner --report-dir /path/to/AutoPkg/reports --recipe Firefox.pkg.recipe
```

## Setting a Recipe Timeout

You can set a timeout for each individual recipe run using `--recipe-timeout`.

```bash
cloud-autopkg-runner --recipe-timeout 600 --recipe Firefox.pkg.recipe
```

## Specifying Pre and/or Post Processors

You can specify `--pre-processor` and/or `--post-processor` multiple times. Cloud AutoPkg Runner will make sure they are all added to the AutoPkg run command in the order they are defined.

```bash
cloud-autopkg-runner --recipe Firefox.pkg.recipe --pre-processor MunkiSetDefaultCatalog
```

## Using Different Cache Plugins

You can designate how the metadata cache is stored by changing the cache plugin that is used during operation.

> [!IMPORTANT]
> Make sure your desired plugin is [[installed|Installation]].

When you run the script, you will need to define which plugin to use with `--cache-plugin`, then configure it. Please refer to the [[Command Line Arguments|Command-Line-Arguments]] for a description of each argument.

```bash
cloud-autopkg-runner --recipe Firefox.pkg.recipe --cache-plugin azure --cloud-container-name container_name_here --cache-file path/to/cache/file --azure-account-url https://fake_storage_account.blob.core.windows.net
```

```bash
cloud-autopkg-runner --recipe Firefox.pkg.recipe --cache-plugin gcs --cloud-container-name bucket_name_here --cache-file path/to/cache/file
```

```bash
cloud-autopkg-runner --recipe Firefox.pkg.recipe --cache-plugin json --cache-file path/to/cache/file
```

```bash
cloud-autopkg-runner --recipe Firefox.pkg.recipe --cache-plugin s3 --cloud-container-name bucket_name_here --cache-file path/to/cache/file
```

```bash
cloud-autopkg-runner --recipe Firefox.pkg.recipe --cache-plugin sqlite --cache-file path/to/cache/file
```

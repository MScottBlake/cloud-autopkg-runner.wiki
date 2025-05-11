# Example Usage

The cloud-autopkg-runner library provides a command-line interface (CLI) for running AutoPkg recipes. [uv](https://docs.astral.sh/uv/) is recommended (`uv run cloud-autopkg-runner [OPTIONS]`), but you can also call it from the command line as a Python module (`python3 -m cloud_autopkg_runner [OPTIONS]`).

Please refer to [[Command Line Arguments|Command-Line-Arguments]] for a complete list of available command line arguments.

> [!NOTE]
> For simplicity, the examples in this document will assume you are using `uv`.

## Running Recipes

### Running a Recipe

```bash
uv run cloud-autopkg-runner --recipe Firefox.pkg.recipe
```

### Running Multiple Recipes

```bash
uv run cloud-autopkg-runner --recipe Firefox.pkg.recipe --recipe GoogleChrome.pkg.recipe
```

### Specifying a Recipe List from a JSON File

Create a JSON file (`recipes.json`) containing a list of recipe names:

```json
[
    "GoogleChrome.pkg.recipe"
    "MicrosoftEdge.pkg.recipe",
]
```

Then, run the recipes using the `--recipe-list` option:

```bash
uv run cloud-autopkg-runner --recipe-list recipes.json
```

### Specifying a Recipe List and an individual Recipe

You can use a combination of these command line arguments for maximum flexibility and Cloud AutoPkg Runner will combine the list, de-duplicating recipes.

```bash
uv run cloud-autopkg-runner --recipe Firefox.pkg.recipe  --recipe-list recipes.json
```

## Setting the Verbosity Level

Use the `-v` option to control the verbosity level. You can specify it multiple times for increased verbosity (e.g., `-vvv`). Refer to [[Verbosity Levels|Verbosity-Levels]] for more information.

```bash
uv run cloud-autopkg-runner -vv --recipe Firefox.pkg.recipe
```

## Specifying a Log File

All logging is sent to the screen (`stdout`) according to the verbosity level. Use the `--log-file` option to send all output (regardless of verbosity level) to a log file as well.

```bash
uv run cloud-autopkg-runner --log-file /path/to/autopkg_runner.log --recipe Firefox.pkg.recipe
```

## Specifying a Report Directory

Cloud AutoPkg Runner calls each recipe with the `--report-plist` AutoPkg argument. If you need to save this output, specify a report directory with `--report-dir`.

```bash
uv run cloud-autopkg-runner --report-dir /path/to/AutoPkg/reports --recipe Firefox.pkg.recipe
```

## Specifying Pre and/or Post Processors

You can specify `--pre-processor` and/or `--post-processor` multiple times and Cloud AutoPkg Runner will make sure they are all added to the AutoPkg run command in the order they are defined.

```bash
uv run cloud-autopkg-runner --recipe Firefox.pkg.recipe --pre-processor MunkiSetDefaultCatalog
```

## Using different cache plugins

You can designate how the metadata cache is stored by changing the cache plugin that is used during operation.

> [!IMPORTANT]
> Make sure your desired plugin is [[installed|Installation]].

When you run the script, you will need to define which plugin to use with `--cache-plugin`, then configure it. Please refer to the [[Command Line Arguments|Command-Line-Arguments]] for a description of each argument.

```bash
uv run cloud-autopkg-runner --recipe Firefox.pkg.recipe --cache-plugin azure --cloud-container-name container_name_here --cache-file path/to/cache/file --azure-account-url https://fake_storage_account.blob.core.windows.net
```

```bash
uv run cloud-autopkg-runner --recipe Firefox.pkg.recipe --cache-plugin gcs --cloud-container-name bucket_name_here --cache-file path/to/cache/file
```

```bash
uv run cloud-autopkg-runner --recipe Firefox.pkg.recipe --cache-plugin json --cache-file path/to/cache/file
```

```bash
uv run cloud-autopkg-runner --recipe Firefox.pkg.recipe --cache-plugin s3 --cloud-container-name bucket_name_here --cache-file path/to/cache/file
```

```bash
uv run cloud-autopkg-runner --recipe Firefox.pkg.recipe --cache-plugin sqlite --cache-file path/to/cache/file
```

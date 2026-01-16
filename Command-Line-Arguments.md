# Command Line Argument Reference

This page contains a list of all the command line arguments available.

## General Options

| Argument                            | Description                                                             |
| ----------------------------------- | ----------------------------------------------------------------------- |
| `-h`, `--help`                      | Show help message and exit.                                             |
| `--version`                         | Show program's version number and exit.                                 |
| `-v`, `--verbose`                   | Verbosity level. Can be specified multiple times. (`-vvv`)              |
| `--config-file CONFIG_FILE`         | Path to a Cloud AutoPkg Runner config file.                             |
| `--log-file LOG_FILE`               | Path to the log file. If not specified, no file logging will occur.     |
| `--log-format {text,json}`          | Sets the log file format. Requires `--log-file` be configured.          |
| `--report-dir REPORT_DIR`           | Path to the directory used for storing AutoPkg recipe reports.          |
| `--max-concurrency MAX_CONCURRENCY` | Limit the number of concurrent tasks.                                   |
| `--recipe-timeout RECIPE_TIMEOUT`   | Timeout in seconds for each recipe task. Defaults to `300` (5 minutes). |

## Recipe Selection

| Argument                    | Description                                                                                                      |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `-r`, `--recipe RECIPE`     | A recipe name. Can be specified multiple times. (`--recipe Firefox.pkg.recipe --recipe GoogleChrome.pkg.recipe`) |
| `--recipe-list RECIPE_LIST` | Path to a list of recipe names in JSON format.                                                                   |

## Pre/Post Processors

| Argument                          | Description                                                                                     |
| --------------------------------- | ----------------------------------------------------------------------------------------------- |
| `--pre-processor PRE_PROCESSOR`   | Specify a pre-processor to run before the main AutoPkg recipe. Can be specified multiple times. |
| `--post-processor POST_PROCESSOR` | Specify a post-processor to run after the main AutoPkg recipe. Can be specified multiple times. |

## Cache Options

| Argument                                      | Description                                               |
| --------------------------------------------- | --------------------------------------------------------- |
| `--cache-plugin {azure,gcs,json,s3,sqlite}`   | The cache plugin to use.                                  |
| `--cache-file CACHE_FILE`                     | Path to the file that stores the download metadata cache. |
| `--cloud-container-name CLOUD_CONTAINER_NAME` | Bucket/Container name for cloud plugins (azure, gcs, s3). |
| `--azure-account-url AZURE_ACCOUNT_URL`       | Azure account URL.                                        |

## AutoPkg Preferences

| Argument                                | Description                           |
| --------------------------------------- | ------------------------------------- |
| `--autopkg-pref-file AUTOPKG_PREF_FILE` | Path to the AutoPkg preferences file. |

# Command Line Argument Reference

This page contains a list of all the command line arguments available.

| Argument                          | Description                                                                                                      |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| -h, --help                        | Show help message and exit.                                                                                      |
| -v, --verbose                     | Verbosity level. Can be specified multiple times. (`-vvv`)                                                       |
| -r, --recipe RECIPE               | A recipe name. Can be specified multiple times. (`--recipe Firefox.pkg.recipe --recipe GoogleChrome.pkg.recipe`) |
| --recipe-list RECIPE_LIST         | Path to a list of recipe names in JSON format.                                                                   |
| --log-file LOG_FILE               | Path to the log file. If not specified, no file logging will occur.                                              |
| --pre-processor PRE_PROCESSOR     | A Pre-Processor name. Can be specified multiple times. (`--pre-processor Foo --pre-processor Bar`)               |
| --post-processor POST_PROCESSOR   | A Post-Processor name. Can be specified multiple times. (`--post-processor Foo --post-processor Bar`)            |
| --report-dir REPORT_DIR           | Path to the directory used for storing AutoPkg recipe reports. Defaults to the current directory.                |
| --max-concurrency MAX_CONCURRENCY | Limit the number of concurrent tasks.                                                                            |
| --cache-plugin PLUGIN_NAME        | The name of the cache plugin to use. Available options: `azure`, `gcs`, `json`, `s3`, `sqlite`. Default: `json`. |

## Plugin Arguments

Each plugin requires different arguments. Each of these arguments are required for the plugins listed.

| Argument                           | Plugins                      | Description                                                                                                                     |
| ---------------------------------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| --cache-file CACHE_FILE            | azure, gcs, json, s3, sqlite | Path to the file that stores the download metadata cache. If the plugin is cloud-hosted, this is the path within the container. |
| --cloud-container-name BUCKET_NAME | azure, gcs, s3               | The name of the container/bucket.                                                                                               |
| --azure_account_url                | azure                        | The full account url. (`https://<storageaccountname>.blob.core.windows.net`)                                                    |

## AutoPkg-specific Preferences

| Argument                      | Description                                                                   |
| ----------------------------- | ----------------------------------------------------------------------------- |
| --autopkg-pref-file FILE_NAME | Path to an AutoPkg preferences file. The file can be in Plist or JSON format. |

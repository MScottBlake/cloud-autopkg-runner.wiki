# Command Line Argument Reference

This page contains a list of all the command line arguments available.

| Argument                          | Description                                                                                                      |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| -h, --help                        | Show help message and exit.                                                                                      |
| -v, --verbose                     | Verbosity level. Can be specified multiple times. (`-vvv`)                                                       |
| -r, --recipe RECIPE               | A recipe name. Can be specified multiple times. (`--recipe Firefox.pkg.recipe --recipe GoogleChrome.pkg.recipe`) |
| --recipe-list RECIPE_LIST         | Path to a list of recipe names in JSON format.                                                                   |
| --cache-file CACHE_FILE           | Path to the file that stores the download metadata cache.                                                        |
| --log-file LOG_FILE               | Path to the log file. If not specified, no file logging will occur.                                              |
| --pre-processor PRE_PROCESSOR     | A Pre-Processor name. Can be specified multiple times. (`--pre-processor Foo --pre-processor Bar`)               |
| --post-processor POST_PROCESSOR   | A Post-Processor name. Can be specified multiple times. (`--post-processor Foo --post-processor Bar`)            |
| --report-dir REPORT_DIR           | Path to the directory used for storing AutoPkg recipe reports. Defaults to the current directory.                |
| --max-concurrency MAX_CONCURRENCY | Limit the number of concurrent tasks.                                                                            |

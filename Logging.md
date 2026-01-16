# Logging

Cloud AutoPkg Runner provides flexible logging capabilities. While [[Verbosity Levels]] control the amount of output, you can also control the output format of logs written to a file.

## Log Format

You can control the output format of logs written to a file using the `--log-format` command-line argument or `settings.log_format`.

Available formats are `text` (default) and `json`. The `json` format provides structured logs suitable for SIEM systems.

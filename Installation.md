# Installation

Even though Cloud AutoPkg Runner can be run as a command line tool, it is installed with `pip`, `poetry`, or `uv` like any other Python dependency.

## Prerequisites

- Requires macOS
- Python 3.10 or higher
- [AutoPkg](https://github.com/autopkg/autopkg) installed and configured

## UV

```bash
# Adds to an existing Python project
uv add cloud-autopkg-runner
```

```bash
# Installs as a standalone binary for CLI
uv tool install cloud-autopkg-runner
```

## Pip

```bash
python3 -m pip install cloud-autopkg-runner
```

## Poetry

```bash
poetry add cloud-autopkg-runner
```

## Installing Optional Cache Plugin Dependencies

Some of the cache plugins require extra dependencies to function. These "optional dependencies" can be installed alongside the main package.

> [!NOTE]
> Available options: `azure`, `gcs`, `json`, `s3`, `sqlite`.

### Azure Blob Storage

```bash
uv add cloud-autopkg-runner[azure]
```

```bash
uv tool install cloud-autopkg-runner[azure]
```

### Google Cloud Storage

```bash
uv add cloud-autopkg-runner[gcs]
```

```bash
uv tool install cloud-autopkg-runner[gcs]
```

### JSON

```bash
uv add cloud-autopkg-runner[json]
```

```bash
uv tool install cloud-autopkg-runner[json]
```

### AWS S3

```bash
uv add cloud-autopkg-runner[s3]
```

```bash
uv tool install cloud-autopkg-runner[s3]
```

### SQLite

```bash
uv add cloud-autopkg-runner[sqlite]
```

```bash
uv tool install cloud-autopkg-runner[sqlite]
```

### Combinations

Multiple optional dependencies can be installed together if you need to ensure dependencies are fully installed for all possibilities.

```bash
uv add cloud-autopkg-runner[json,s3]
```

```bash
uv tool install cloud-autopkg-runner[json,s3]
```

> [!NOTE]
> While multiple plugins may be installed, only one plugin can be used at a time via the `--cache-plugin` command-line argument or configuration.

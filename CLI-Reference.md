The Menmos CLI ( `mmos` ) can be used manually or in scripts to interact with a menmos cluster. It supports most basic operations (upload, download, query & delete), and commands can be chained together to achieve more complex things.

## Installation
Simply grab the latest `mmos` binary from our [Releases](https://github.com/menmos/menmos/releases) page.

## Configuration
When using the CLI for the first time, it will prompt you to enter all relevant information.

The CLI configuration is stored at `${XDG_CONFIG_HOME}/menmos/client.toml` on linux, `~/Library/Application Support/menmos/client.toml` on MacOS, and `%APPDATA%\menmos\client.toml` on Windows.

## Uploading
mmos can recursively upload files or directory to a menmos cluster via the `push` command.

### Usage Example
```bash
$ mmos push --concurrency 4 --tag work my_directory/
```

Take a look at the CLI help (with `mmos push --help`) for the complete documentation.

## Querying
mmos can query a menmos cluster via the `query` command.

### Usage Example
```bash
$ mmos query "work && extension=jpg" --from 10 --size 150
```

Take a look at the CLI help (with `mmos query --help`) for the complete documentation.

## Downloading
mmos can also download files from the cluster via the `download` command.

### Usage Example
```bash
$ mmos download fb08ec1f-f8ab-4242-a90b-80c543e0869a --out myfiles/
```

Passing blob IDs to the download command gets old pretty quickly, so the CLI also supports piping the query output into the download command:
```bash
$ mmos query "work && extension=jpg" --all | mmos download --out myfiles/
```

## Deleting
mmos can delete files from the cluster given their blob ID.

```bash
$ mmos delete fb08ec1f-f8ab-4242-a90b-80c543e0869a
```

Take a look at the CLI help (with `mmos delete --help`) for the complete documentation.
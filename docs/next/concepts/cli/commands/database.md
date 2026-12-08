# serverpod database

https://docs.serverpod.dev/next/concepts/cli/commands/database

This is unreleased documentation for Serverpod Next version. For up-to-date documentation, see the [latest version (4.2.0)](https://docs.serverpod.dev/concepts/cli/commands/database.md).

The `serverpod database` command manages the embedded PostgreSQL database of a Serverpod project. Use `serverpod database start` to boot the database on its own, without starting the server, and keep it running until you stop it with Ctrl+C. This is useful for connecting external database tools while the server is stopped.

The database configuration comes from the run mode selected with `--mode`, which must have `database.dataPath` set. For that option and its default, see the [Configuration reference](https://docs.serverpod.dev/next/concepts/lookups/configuration-reference.md).

## Usage

```console
Manage the embedded PostgreSQL database used by a Serverpod project.

Usage: serverpod database <subcommand> [arguments]

Options:
-h, --help    Print this usage information.

Available subcommands:
  start   Start the configured embedded PostgreSQL database and print how to connect to it.

Run "serverpod help" to see global options.
```

### Sub commands

#### `start`

```console
Start the configured embedded PostgreSQL database and print how to connect to it.

Usage: serverpod database start [--server-dir=<path>] [--mode=<mode>] [--port=<integer>]

Options:
-h, --help          Print this usage information.
-s, --server-dir    Server project directory. Defaults to auto-detection.
                    path
-m, --mode          Serverpod run mode whose database config should be used.
                    (defaults to "development")
-p, --port          TCP port override. Defaults to the configured database port. Requires a database password for the run mode.
                    integer
                    values: [1 - 65535]

Run "serverpod help" to see global options.
```

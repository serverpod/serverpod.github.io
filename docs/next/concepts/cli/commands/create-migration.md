# serverpod create-migration

https://docs.serverpod.dev/next/concepts/cli/commands/create-migration

This is unreleased documentation for Serverpod Next version. For up-to-date documentation, see the [latest version (4.2.0)](https://docs.serverpod.dev/concepts/cli/commands/create-migration.md).

The `serverpod create-migration` command compares your current models and database definition to the last migration and writes a new migration for the difference. Run it after changing your model files.

Use `--force` to proceed when a change may drop data, `--tag` to label the revision (lowercase letters, numbers, and dashes only), or `--empty` to create a migration even when nothing has changed. For the full workflow, see [Migrations](https://docs.serverpod.dev/next/concepts/data-and-the-database/database/migrations.md).

## Usage

```console
Creates a migration from the last migration to the current state of the database.

Usage: serverpod create-migration [--empty] [--force] [--tag=<tag>]

Options:
-h, --help     Print this usage information.
--empty        Creates the migration even if there are no database changes.
               (defaults to "false")
-f, --force    Creates the migration even if there are warnings or information that may be destroyed.
               (defaults to "false")
-t, --tag      Add a tag to the revision to easier identify it.

Run "serverpod help" to see global options.
```

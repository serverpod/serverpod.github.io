# serverpod run

https://docs.serverpod.dev/next/concepts/cli/commands/run

This is unreleased documentation for Serverpod Next version. For up-to-date documentation, see the [latest version (4.2.0)](https://docs.serverpod.dev/concepts/cli/commands/run.md).

`serverpod run` runs a script defined in the `serverpod/scripts` section of your `pubspec.yaml`. Pass `--list` to see the available scripts.

See [Run scripts](https://docs.serverpod.dev/tools/run-scripts.md).

## Usage

```console
Run a script defined in the "serverpod/scripts" section of pubspec.yaml.

Usage: serverpod run [<script>] [--[no-]list]

Options:
-h, --help         Print this usage information.
{0}, --script      The name of the script to run.
-l, --[no-]list    List all available scripts.
                   (defaults to "false")

Run "serverpod help" to see global options.
```

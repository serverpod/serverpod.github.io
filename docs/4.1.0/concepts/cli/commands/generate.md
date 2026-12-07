# serverpod generate

https://docs.serverpod.dev/4.1.0/concepts/cli/commands/generate

This is documentation for Serverpod 4.1.0, which is no longer actively maintained. For up-to-date documentation, see the [latest version (4.2.0)](https://docs.serverpod.dev/concepts/cli/commands/generate.md).

`serverpod generate` reads your model and endpoint definitions and generates the server and client Dart code that connects them. Run it whenever you add or change a model or an endpoint.

Pass `--watch` to regenerate automatically as you edit, or `--force` to rebuild after hand-editing generated files. For what gets generated, see [Working with endpoints](https://docs.serverpod.dev/4.1.0/concepts/endpoints-and-apis.md) and [Models](https://docs.serverpod.dev/4.1.0/concepts/data-and-the-database/models.md).

## Usage

```console
Generate code from yaml files for server and clients.

Usage: serverpod generate [arguments]
-h, --help         Print this usage information.
-w, --watch        Watch for changes and continuously generate code.
-d, --directory    The directory to generate code for (defaults to current directory).
                   (defaults to "")
-f, --force        Regenerate even when the output looks up to date. Use this to rebuild after hand-editing or reverting generated files.

Run "serverpod help" to see global options.
```

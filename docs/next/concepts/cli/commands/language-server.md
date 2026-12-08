# serverpod language-server

https://docs.serverpod.dev/next/concepts/cli/commands/language-server

This is unreleased documentation for Serverpod Next version. For up-to-date documentation, see the [latest version (4.2.0)](https://docs.serverpod.dev/concepts/cli/commands/language-server.md).

`serverpod language-server` starts a Serverpod language server that communicates over JSON-RPC 2.0. It is meant to be launched by an IDE integration rather than run directly, and it powers features like diagnostics in your model files (`.spy.yaml`, `.spy.yml`, and `.spy`).

See [Language server](https://docs.serverpod.dev/tools/lsp.md).

## Usage

```console
Launches a serverpod language server communicating with JSON-RPC-2 intended to be used with a client integrated in an IDE.

Usage: serverpod language-server [--[no-]stdio]

Options:
-h, --help      Print this usage information.
--[no-]stdio    
                (defaults to "true")

Run "serverpod help" to see global options.
```

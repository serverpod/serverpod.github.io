# serverpod quickstart

https://docs.serverpod.dev/next/concepts/cli/commands/quickstart

This is unreleased documentation for Serverpod Next version. For up-to-date documentation, see the [latest version (4.2.0)](https://docs.serverpod.dev/concepts/cli/commands/quickstart.md).

`serverpod quickstart` creates a new Serverpod project with a small set of options, suited to a quick experiment or a simple app. It is a streamlined version of `serverpod create`.

Choose a template with `--template`:

- `fullstack` (default): a server and a Flutter app.
- `server`: a server only.
- `module`: a shareable module.

For a guided first project, see [Quickstart](https://docs.serverpod.dev/next/quickstart.md).

## Usage

```console
Creates a new Serverpod project with basic options.
Suitable for a simple project or quick experiment.
Specify project name (must be lowercase with no special characters).

Usage: serverpod quickstart <name> [--force] [--template=<template>]

Options:
-h, --help         Print this usage information.
-f, --force        Create the project even if there are issues that prevent it from running out of the box.
                   (defaults to "false")
-t, --template     Template to use when creating a new project
                   [fullstack]  Fullstack project including a server and a companion Flutter app (default)
                   [server]     Server project with standard features including database
                   [module]     Serverpod Module project
{0}, -n, --name    The name of the project to create.
                   Can also be specified as the first argument.
                   (mandatory)

Run "serverpod help" to see global options.
```

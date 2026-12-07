# Introduction to the Serverpod CLI

https://docs.serverpod.dev/4.1.0/concepts/cli/introduction

This is documentation for Serverpod 4.1.0, which is no longer actively maintained. For up-to-date documentation, see the [latest version (4.2.0)](https://docs.serverpod.dev/concepts/cli/introduction.md).

The Serverpod CLI (`serverpod`) creates projects, generates server and client code, and manages your database migrations from the command line. This reference covers every command, option, and flag.

## Install the CLI

Install the CLI with Dart before running any command:

```bash
dart install serverpod_cli
```

See [Installation](https://docs.serverpod.dev/4.1.0/installation.md) for the full setup, including the prerequisites.

## Command syntax

Every `serverpod` invocation follows the same shape:

```text
serverpod [global options] <command> [<subcommand>] [arguments] [options]
```

Run `serverpod help` to list the commands, or `serverpod help <command>` for the options of a single command.

## Global options

A small set of options applies to every command: output verbosity (`-q` / `--quiet`, `-v` / `--verbose`), analytics (`-a` / `--analytics`), interactive prompts (`--interactive`), and experimental features (`--experimental-features`). The full list lives on the [Global options](https://docs.serverpod.dev/4.1.0/concepts/cli/global_options.md) page.

## Environment variables

The CLI reads a single environment variable, described on the [Environment variables](https://docs.serverpod.dev/4.1.0/concepts/cli/env_vars.md) page.

## How this reference is organized

Most command pages combine a hand-written introduction with the auto-generated subcommand and option listings drawn from `serverpod help`. The sidebar lists commands alphabetically. Use the search box for fast lookup by flag or argument name.

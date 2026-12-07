# scloud help

https://docs.serverpod.dev/cloud/reference/cli/commands/help

`scloud help` lists every available command with a short description. Run `scloud help <command>` to drill into one command's arguments and examples; every command also accepts `--help` directly.

For options that apply to every command, see [Global options](https://docs.serverpod.dev/cloud/reference/cli/global_options.md).

## Usage

```console
Show help for a command.

Usage: scloud help [<command>]

Options:
-h, --help    Print this usage information.

Available subcommands:
  completion   Generate a shell completion script.
  settings     Manage local CLI user settings.
  version      Prints the version of the Serverpod Cloud CLI.

Getting started
  launch       Common command to launch and deploy Serverpod Cloud projects.

Management
  auth         Manage user authentication.
  me           Show information about the current user.
  project      Manage Serverpod Cloud projects.

Mission Control
  app          Publish and follow the apps of a Serverpod project.
  build        View build logs and manage build secrets.
  db           Manage Serverpod Cloud DBs.
  deploy       Deploy a Serverpod project to the cloud.
  domain       Bring your own domain to Serverpod Cloud.
  log          Fetch Serverpod Cloud logs.
  password     Manage Serverpod Cloud passwords.
  status       Show project and deployment status.
  storage      Manage file storage for a project.
  top          Show a live overview of a project.
  variable     Manage Serverpod Cloud environment variables and secrets for a project.

Run "scloud help" to see global options.

```

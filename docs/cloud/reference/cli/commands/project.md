# scloud project

https://docs.serverpod.dev/cloud/reference/cli/commands/project

`scloud project` creates and manages projects on Serverpod Cloud. For an interactive walkthrough that also deploys for the first time, use `scloud launch`.

To create a project from the command line:

```bash
scloud project create my-project --enable-db
```

If the project doesn't need a database, pass `--no-enable-db` instead. In a script or CI, add `--yes` to answer the cost confirmation. Then link your codebase to the project and [deploy](https://docs.serverpod.dev/cloud/reference/cli/commands/deploy.md):

```bash
scloud project link my-project
scloud deploy
```

## Link an existing project

`scloud project link <project-id>` connects a local Serverpod codebase to an existing Cloud project. Use it when you've created the project in the Cloud console or when joining a teammate's project.

The link command writes or updates three files in your local project directory:

1. **`scloud.yaml`**: contains the project ID that ties your codebase to the Cloud project. Created in your server package directory (or the one specified with `--project-dir`).
2. **`.scloudignore`**: created from a template if it doesn't exist, in your server package directory and, for a workspace, in the workspace root. It defines which files are excluded when uploading to Cloud (syntax mirrors `.gitignore`).
3. **`.gitignore`**: if your project is a workspace, the `.scloud/` directory is added to keep deployment artifacts out of version control.

## Usage

```console
Manage Serverpod Cloud projects.

Usage: scloud project <subcommand> [arguments]

Options:
-h, --help    Print this usage information.

Available subcommands:
  create   Create a Serverpod Cloud project.
  delete   Delete a Serverpod Cloud project.
  link     Link your local project to an existing Serverpod Cloud project.
  list     List the Serverpod Cloud projects.
  show     Show the profile of a Serverpod Cloud project.

Management
  user     Manage Serverpod Cloud project users.

Run "scloud help" to see global options.


See the full documentation at: https://docs.serverpod.dev/cloud/reference/cli/commands/project


```

### Sub commands

#### `create`

```console
Create a Serverpod Cloud project.

Usage: scloud project create <project> [--plan=<plan>] --[no-]enable-db

Options:
-h, --help            Print this usage information.
{0}, -p, --project    The ID of the project. Can be passed as the first argument.
                      (mandatory)
--plan                Selects the plan to use.
                      values: [starter, growth]
--[no-]enable-db      Flag to enable the database for the project.
                      (mandatory)

Run "scloud help" to see global options.


See the full documentation at: https://docs.serverpod.dev/cloud/reference/cli/commands/project


```

#### `delete`

```console
Delete a Serverpod Cloud project.

Usage: scloud project delete <project>

Options:
-h, --help            Print this usage information.
{0}, -p, --project    The ID of the project. Can be passed as the first argument.
                      (mandatory)

Run "scloud help" to see global options.


See the full documentation at: https://docs.serverpod.dev/cloud/reference/cli/commands/project


```

#### `list`

```console
List the Serverpod Cloud projects.

Usage: scloud project list [--all] [--[no-]utc]

Options:
-h, --help        Print this usage information.
--all             Include deleted projects.
                  (defaults to "false")
-u, --[no-]utc    Display timestamps in UTC timezone instead of local. Set
                  SERVERPOD_CLOUD_DISPLAY_UTC=true to make UTC the default for all commands.
                  env "SERVERPOD_CLOUD_DISPLAY_UTC"
                  (defaults to "false")

Run "scloud help" to see global options.


See the full documentation at: https://docs.serverpod.dev/cloud/reference/cli/commands/project


```

#### `show`

```console
Show the profile of a Serverpod Cloud project.

Shows when the project was created, the region it runs in, its plan, and its compute and database
capacity.

Usage: scloud project show <project> [--[no-]utc]

Options:
-h, --help            Print this usage information.
{0}, -p, --project    The ID of the project. Can be passed as the first argument.
                      Can be omitted for existing projects that are linked (see the "project link"
                      command) or if a global project context is set (see the "settings set
                      projectContext" command).
                      env "SERVERPOD_CLOUD_PROJECT_ID"
                      key "scloud:/project/projectId"
                      key "settings:/project_context"
                      (mandatory)
-u, --[no-]utc        Display timestamps in UTC timezone instead of local. Set
                      SERVERPOD_CLOUD_DISPLAY_UTC=true to make UTC the default for all commands.
                      env "SERVERPOD_CLOUD_DISPLAY_UTC"
                      (defaults to "false")

Run "scloud help" to see global options.


See the full documentation at: https://docs.serverpod.dev/cloud/reference/cli/commands/project


```

#### `link`

```console
Link your local project to an existing Serverpod Cloud project.

This command creates or updates the project configuration files in your local codebase to connect it
to an existing Serverpod Cloud project. It will:
  - Create or update the scloud.yaml configuration file with the project ID
  - Create a .scloudignore file if it does not exist
  - Update .gitignore to exclude the .scloud/ directory (if in a workspace)

The scloud.yaml file contains the project ID and is used by other scloud commands to identify which
Serverpod Cloud project to use. This file can be safely committed to version control as it only
contains the project identifier, not sensitive credentials.

Usage: scloud project link <project> [--dart-version=<dart-version>]

Options:
-h, --help            Print this usage information.
{0}, -p, --project    The ID of the project. Can be passed as the first argument.
                      (mandatory)
--dart-version        Overrides the Dart SDK version to use for building the project.
                      env "SERVERPOD_CLOUD_DEPLOY_DART_VERSION"

Run "scloud help" to see global options.


See the full documentation at: https://docs.serverpod.dev/cloud/reference/cli/commands/project


```

#### `user`

```console
Manage Serverpod Cloud project users.

Usage: scloud project user <subcommand> [arguments]

Options:
-h, --help    Print this usage information.

Available subcommands:
  invite   Invite a user to a Serverpod Cloud project.
  list     List users in a Serverpod Cloud project.
  revoke   Revoke a user from a Serverpod Cloud project.

Run "scloud help" to see global options.


See the full documentation at: https://docs.serverpod.dev/cloud/reference/cli/commands/project


```

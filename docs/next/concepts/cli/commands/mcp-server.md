# serverpod mcp-server

https://docs.serverpod.dev/next/concepts/cli/commands/mcp-server

This is unreleased documentation for Serverpod Next version. For up-to-date documentation, see the [latest version (4.2.0)](https://docs.serverpod.dev/concepts/cli/commands/mcp-server.md).

`serverpod mcp-server` starts a Model Context Protocol bridge to the `serverpod start` runner of a server project. An agent can use it to create and apply migrations, reload the server and Flutter app, and read logs.

The server directory is auto-detected from the current working directory. Pass `--server-dir` explicitly in monorepos that contain more than one server project.

The bridge drives a running session, so start one with `serverpod start`, or with `serverpod runner start` to run it in the background, before asking an agent to use these tools. The bridge itself can stay connected while the session stops and starts.

## Set up your editor

The `serverpod create` command writes the MCP configuration for the editors you select, so a new project needs no manual setup. Each editor gets its own file:

| Editor      | File                                              |
| ----------- | ------------------------------------------------- |
| Claude      | `.mcp.json`                                       |
| Cursor      | `.cursor/mcp.json`                                |
| VS Code     | `.vscode/mcp.json`                                |
| Antigravity | `.agents/plugins/serverpod-local/mcp_config.json` |
| Codex       | `.codex/config.toml`                              |
| OpenCode    | `opencode.json`                                   |

For an existing project, register the servers by hand as described in [Register the MCP servers](https://docs.serverpod.dev/next/upgrading/upgrade-to-four.md#register-the-mcp-servers). Don't run `serverpod create .` there, because it overwrites your server and config files.

In Cursor, once the file is created, open **Customize** in the sidebar and click **MCPs**. There, make sure both the `serverpod` and `dart` servers are turned on.

### Set up any other MCP client

Serverpod registers two servers, its own bridge and the Dart MCP server. Any client that speaks MCP over stdio can run them, so write these two commands in whatever format your client expects.

```json
{
  "mcpServers": {
    "serverpod": {
      "command": "serverpod",
      "args": ["mcp-server", "--server-dir", "<project>_server"]
    },
    "dart": {
      "command": "dart",
      "args": ["mcp-server"]
    }
  }
}
```

The shape differs per editor. VS Code names the block `servers` rather than `mcpServers`. Antigravity and OpenCode name the Dart entry `dart-mcp-server`, and OpenCode puts both under an `mcp` block. Codex uses TOML.

:::note
Module projects get only the Dart MCP server. A module has no runnable server, so there is no `serverpod start` session for the bridge to connect to.
:::

## Migrations and your data

The bridge exposes three migration tools. The `create_migration` and `create_repair_migration` tools write migration files without changing your database. Both accept a `force` parameter that proceeds past Serverpod's warning that a change may destroy data. The `apply_migrations` tool then applies the pending migrations to your database.

:::warning
The `apply_migrations` tool takes no parameters and applies every pending migration, including one an agent created with `force`. Keep `serverpod start` in its default `development` run mode, because another mode loads that environment's database. Review each `apply_migrations` call before you approve it.
:::

## Usage

```console
Start an MCP bridge to the `serverpod start` runner of one server project.

Usage: serverpod mcp-server [--server-dir=<server-dir>]

Options:
-h, --help          Print this usage information.
-s, --server-dir    Path to the server project directory (the package that contains a `serverpod` dependency). Auto-detected from the current working directory if omitted. Pass this flag explicitly in monorepos with multiple server projects.

Run "serverpod help" to see global options.
```

## Tools

The bridge exposes the following tools. Each one acts on the running `serverpod start` session, so they report an error when no session is running. The exception is `tail_runner_logs`, which the bridge answers from the runner's log file whether or not a session is running.

### `apply_migrations`

Apply pending database migrations without restarting the server. Call after creating a migration.

Takes no parameters.

### `create_migration`

Create a new database migration from the current model definitions. Only writes the migration files to disk, without applying to the database. Follow up with `apply_migrations` to apply the changes.

| Parameter | Type      | Required | Description                                                                                                     |
| --------- | --------- | -------- | --------------------------------------------------------------------------------------------------------------- |
| `force`   | `boolean` | No       | Create the migration even if warnings are present (data may be destroyed). Required for destructive migrations. |
| `tag`     | `string`  | No       | Optional tag appended to the migration version name.                                                            |

### `create_repair_migration`

Create a repair migration that brings the live database in line with the target migration version (default: latest). Connects to the running server to read the live schema, diffs it against the target, and writes a `.sql` repair file. Use when a migration was partially applied or the database drifted out of sync. Does not apply the migration; follow up with `apply_migrations`.

| Parameter | Type      | Required | Description                                                                                                             |
| --------- | --------- | -------- | ----------------------------------------------------------------------------------------------------------------------- |
| `force`   | `boolean` | No       | Create the repair migration even when warnings are present or when no schema drift is detected (data may be destroyed). |
| `tag`     | `string`  | No       | Optional tag appended to the repair migration version name.                                                             |
| `version` | `string`  | No       | Optional target migration version to repair against. Defaults to the latest migration version.                          |

### `get_flutter_app_dtd`

Return the Dart Tooling Daemon (DTD) URI for Flutter apps started by the runner. The JSON object is keyed by app id, the same ids used as keys under `serverpod: flutter_apps:` in the server pubspec. Apps that have not been launched are absent from the map; apps that have not published their DTD yet map to null; apps that have published their DTD map to their DTD URI.

Takes no parameters.

### `hot_reload`

Hot-reload the running server isolate, preserving in-memory state, and hot-reload the Flutter app (if one is running) so it picks up the changes. In `--watch` mode the runner auto-reloads on file changes, so this is mainly useful with `--no-watch`.

Takes no parameters.

### `hot_restart`

Restart the running server process, dropping all in-memory state, then hot-restart the Flutter app (if one is running) so it reconnects to the fresh server. Use when reload would not suffice (e.g. `main()` changes) or to recover a stuck isolate.

Takes no parameters.

### `spawn_flutter_app`

Start a Flutter app configured under `serverpod: flutter_apps:` in the server pubspec.yaml. No-op if the app is already running.

| Parameter | Type     | Required | Description                                                                                                                                                                                                                                                                                                                  |
| --------- | -------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `appId`   | `string` | No       | Which Flutter app to target. The id is the map key on the server pubspec under `serverpod: flutter_apps:`. Ids are case-sensitive; pass the key exactly as written. Optional when only one app is configured. When multiple apps are configured and no `appId` is provided, the tool returns an error listing available ids. |

### `tail_flutter_logs`

Return recent raw stdout/stderr lines for a Flutter app started by the runner, newest last.

| Parameter | Type      | Required | Description                                                                                                                                                                                                                                                                                                                  |
| --------- | --------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `appId`   | `string`  | No       | Which Flutter app to target. The id is the map key on the server pubspec under `serverpod: flutter_apps:`. Ids are case-sensitive; pass the key exactly as written. Optional when only one app is configured. When multiple apps are configured and no `appId` is provided, the tool returns an error listing available ids. |
| `limit`   | `integer` | No       | Max lines to return (default 200, max 10000).                                                                                                                                                                                                                                                                                |

### `tail_runner_logs`

Return the last lines of the runner log file, which records everything the runner printed: code generation, compilation, Docker, the server's raw stdout/stderr and Flutter output. Newest last, with a `--- serverpod runner <pid> started ---` line at the start of each run. Unlike the other tools, this works while the server is still starting and after it stopped or crashed, so call it to find out why a tool reports the server is not running.

| Parameter | Type      | Required | Description                                   |
| --------- | --------- | -------- | --------------------------------------------- |
| `limit`   | `integer` | No       | Max lines to return (default 200, max 10000). |

### `tail_server_logs`

Return recent log entries from the running server (structured log entries plus completed operations). Newest last.

| Parameter | Type      | Required | Description                                     |
| --------- | --------- | -------- | ----------------------------------------------- |
| `limit`   | `integer` | No       | Max entries to return (default 200, max 10000). |

## Resources

| Resource                 | Description                                                                                                                                                                                   |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `serverpod://vm-service` | Dart VM service HTTP URI for the running server isolate. Stable across hot reloads; changes on restart (e.g. `hot_restart` or crash recovery). Subscribe to be notified when the URI changes. |

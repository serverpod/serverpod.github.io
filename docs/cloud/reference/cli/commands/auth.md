# scloud auth

https://docs.serverpod.dev/cloud/reference/cli/commands/auth

The `scloud auth` command manages your login session. It logs you in to Serverpod Cloud, logs you out, and revokes other sessions or tokens. Most `scloud` commands authenticate against the cloud API, so you need to be logged in (or pass a token) to do anything that touches your projects.

For long-lived authentication (CI pipelines, scripts), see [Personal access tokens](https://docs.serverpod.dev/cloud/concepts/personal-access-tokens.md), which covers token creation, the `SERVERPOD_CLOUD_TOKEN` environment variable, and the `--token` flag.

## Credentials storage

After running `scloud auth login`, your authentication token is stored locally at:

```text
~/.serverpod/cloud/serverpod_cloud_auth.json
```

This file contains a JSON object with your token:

```json
{"token": "your-token-here"}
```

Delete the file (or run `scloud auth logout`) to clear stored credentials.

## Usage

```console
Manage user authentication.

Usage: scloud auth <subcommand> [arguments]

Options:
-h, --help    Print this usage information.

Available subcommands:
  create-token   Create a personal access token.
  list           List the current authentication sessions.
  login          Log in to Serverpod Cloud.
  logout         Log out from Serverpod Cloud.
  revoke-token   Revoke an authentication token.

Run "scloud help" to see global options.


See the full documentation at: https://docs.serverpod.dev/cloud/reference/cli/commands/auth


```

### Sub commands

#### `login`

```console
Log in to Serverpod Cloud.

Usage: scloud auth login [--time-limit=<integer[us|ms|s|m|h|d]>] [--[no-]persistent]

Options:
-h, --help           Print this usage information.
--time-limit         The time to wait for the authentication to complete.
                     integer[us|ms|s|m|h|d]
                     values: [0s - ] (defaults to "5m")
--[no-]persistent    Store the authentication credentials.
                     (defaults to "true")

Run "scloud help" to see global options.


See the full documentation at: https://docs.serverpod.dev/cloud/reference/cli/commands/auth


```

#### `logout`

```console
Log out from Serverpod Cloud.

By default the current session is logged out.
Use options to log out other sessions and CLI / personal access tokens.
See also "scloud auth list", to list the current authentication sessions.

Usage: scloud auth logout [--token-id=<token-id>... | --all]

Options:
-h, --help    Print this usage information.

Sessions
--token-id    The token IDs to log out. Logs out the current session if not provided.
--all         Log out from all sessions including API tokens.
              (defaults to "false")

Run "scloud help" to see global options.


See the full documentation at: https://docs.serverpod.dev/cloud/reference/cli/commands/auth


```

#### `list`

```console
List the current authentication sessions.

Usage: scloud auth list [--[no-]utc]

Options:
-h, --help        Print this usage information.
-u, --[no-]utc    Display timestamps in UTC timezone instead of local. Set
                  SERVERPOD_CLOUD_DISPLAY_UTC=true to make UTC the default for all commands.
                  env "SERVERPOD_CLOUD_DISPLAY_UTC"
                  (defaults to "false")

Run "scloud help" to see global options.


See the full documentation at: https://docs.serverpod.dev/cloud/reference/cli/commands/auth


```

#### `create-token`

```console
Create a personal access token.

Creates an additional CLI / personal access token for the current user.
This token can be used to authenticate scloud commands by using
the --token option or the SERVERPOD_CLOUD_TOKEN environment variable.

Usage: scloud auth create-token [--expire-at=<YYYY-MM-DDTHH:MM:SSZ>]
       [--idle-ttl=<integer[us|ms|s|m|h|d]> | --no-idle-ttl]

Options:
-h, --help       Print this usage information.
--expire-at      The calendar time to expire the token at.
                 YYYY-MM-DDTHH:MM:SSZ

TTL: Expire after non-use
--idle-ttl       The duration of non-use after which the token will expire.
                 (defaults to "30d")
                 integer[us|ms|s|m|h|d]
--no-idle-ttl    Do not expire the token after a duration of non-use.
                 (defaults to "false")

Run "scloud help" to see global options.


See the full documentation at: https://docs.serverpod.dev/cloud/reference/cli/commands/auth


```

#### `revoke-token`

```console
Revoke an authentication token.

Revokes a specific login session or CLI / personal access token.
See also "scloud auth list", to list the current authentication sessions.

Usage: scloud auth revoke-token <token-id>

Options:
-h, --help         Print this usage information.
{0}, --token-id    The ID of the token to revoke. Can be passed as the first argument.
                   (mandatory)

Run "scloud help" to see global options.



Examples

  Revoke a token by ID.

    $ scloud auth revoke-token <token-id>


See the full documentation at: https://docs.serverpod.dev/cloud/reference/cli/commands/auth


```

# CLI environment variables

https://docs.serverpod.dev/4.0.0/concepts/cli/env_vars

This is documentation for Serverpod 4.0.0, which is no longer actively maintained. For up-to-date documentation, see the [latest version (4.2.0)](https://docs.serverpod.dev/concepts/cli/env_vars.md).

These environment variables affect the `serverpod` command:

- **`SERVERPOD_HOME`** points to the Serverpod framework directory. It is only required when running the CLI in development mode, from a checkout of the Serverpod repository. A normal installation does not need it.
- **Server configuration variables**, the `SERVERPOD_*` and `SERVERPOD_PASSWORD_*` variables, apply to commands that load your project's config, such as `serverpod start` and `serverpod database`. See the [Configuration reference](https://docs.serverpod.dev/4.0.0/concepts/lookups/configuration-reference.md).

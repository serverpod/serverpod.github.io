# Experimental and legacy features

https://docs.serverpod.dev/4.0.0/concepts/lookups/experimental-and-legacy-features

This is documentation for Serverpod 4.0.0, which is no longer actively maintained. For up-to-date documentation, see the [latest version (4.2.0)](https://docs.serverpod.dev/concepts/lookups/experimental-and-legacy-features.md).

Most Serverpod features are stable. An experimental feature can change in a breaking way, or be removed, in a future version. A legacy feature keeps working, and new projects use its replacement.

Each feature below links to the page that documents it:

| Feature                                                                                                                                      | Status       | What it does                                                                                                                                                                 |
| -------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Offline sync](https://docs.serverpod.dev/4.0.0/concepts/data-and-the-database/database/client-side-database.md#sync-tables-with-the-server) | Experimental | Syncs tables marked `database: sync` between the device and the server, including changes made offline.                                                                      |
| [Anonymous sign-in](https://docs.serverpod.dev/4.0.0/concepts/authentication/providers/anonymous/setup.md)                                   | Experimental | Creates accounts without any credentials, so people can try an app before they register.                                                                                     |
| [Passkey sign-in](https://docs.serverpod.dev/4.0.0/concepts/authentication/providers/passkey/setup.md)                                       | Experimental | Signs people in with passkeys instead of passwords.                                                                                                                          |
| [Exception monitoring](https://docs.serverpod.dev/4.0.0/concepts/operations/exception-monitoring.md)                                         | Experimental | Sends exceptions to a monitoring service as they happen.                                                                                                                     |
| [Shutdown tasks](https://docs.serverpod.dev/4.0.0/concepts/server-fundamentals/running-your-server.md#run-code-on-shutdown)                  | Experimental | Runs code when the server shuts down.                                                                                                                                        |
| [Legacy auth migration packages](https://docs.serverpod.dev/4.0.0/upgrading/migrate-from-legacy-auth.md)                                     | Experimental | Moves an app from the legacy auth module to the current one, with `serverpod_auth_bridge` and `serverpod_auth_migration`.                                                    |
| [Legacy auth module](https://docs.serverpod.dev/4.0.0/concepts/authentication/legacy/setup.md)                                               | Legacy       | Adds sign-in through the `serverpod_auth` packages. New projects use the [current authentication module](https://docs.serverpod.dev/4.0.0/concepts/authentication/setup.md). |

## Related

- [Breaking changes in 4.0](https://docs.serverpod.dev/4.0.0/upgrading/breaking-changes-in-four.md): the features removed in Serverpod 4, such as legacy streaming endpoints, and what replaces each one.
- [Configuration](https://docs.serverpod.dev/4.0.0/concepts/server-fundamentals/configuration.md#experimental-features): how to turn on experimental code generation features.

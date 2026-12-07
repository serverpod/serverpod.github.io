# Logging

https://docs.serverpod.dev/4.1.0/concepts/operations/logging

This is documentation for Serverpod 4.1.0, which is no longer actively maintained. For up-to-date documentation, see the [latest version (4.2.0)](https://docs.serverpod.dev/concepts/operations/logging.md).

Logging is how you find out what your server did after it did it: which calls ran, which queries were slow, and what failed. Serverpod records this for you, and you add your own messages on top.

There are three kinds of record, and the difference matters for everything below:

- **Session records** describe one unit of work, such as an endpoint call: how long it took, whether it failed, and which endpoint it hit.
- **Query records** describe individual database queries run during that session.
- **Log messages** are the entries you write yourself with `session.log`.

## Write your own messages

Call `log` on the [session](https://docs.serverpod.dev/4.1.0/concepts/endpoints-and-apis/sessions.md) you were given:

```dart
session.log('This is working well');
```

Pass a level, an exception, and a stack trace when something goes wrong:

```dart
session.log(
  'Oops, something went wrong',
  level: LogLevel.warning,
  exception: e,
  stackTrace: stackTrace,
);
```

Messages are collected while the session runs and written when it closes, whether it finished normally or threw.

## Where logs go

Records are written to the database, to the console, to both, or to neither.

In the database they land in three tables:

| Table                   | Holds                          |
| ----------------------- | ------------------------------ |
| `serverpod_session_log` | One row per completed session. |
| `serverpod_log`         | Your `session.log` messages.   |
| `serverpod_query_log`   | Database queries.              |

The last two reference the session row, so deleting a session row removes its queries with it.

:::info
The companion app [Serverpod Insights](https://docs.serverpod.dev/4.1.0/tools/insights.md) reads and searches these tables, and can change the runtime settings described below.
:::

## Which sessions get recorded

Not every session produces a row, and the default depends on the run mode.

In `development`, every completed session is recorded. In `staging`, `production`, and `test`, a session is recorded only when it ran longer than one second, it failed, or it produced a log or query entry. Ordinary fast calls leave no row, which keeps the table to the sessions worth looking at.

These thresholds are runtime settings stored in the `serverpod_runtime_settings` table, so you can change them on a running server through Insights without redeploying. They control whether all sessions are logged, whether all queries are logged, what counts as slow, and the minimum level a message must have to be kept. You can also override them per endpoint and per method.

## Configure logging

Session logging is configured under `sessionLogs:` in your config file for the run mode, or through environment variables. Environment variables win over the config file, key by key.

| Setting             | Environment variable                       | Default                                                                 |
| ------------------- | ------------------------------------------ | ----------------------------------------------------------------------- |
| `persistentEnabled` | `SERVERPOD_SESSION_PERSISTENT_LOG_ENABLED` | `true` when a database is configured                                    |
| `consoleEnabled`    | `SERVERPOD_SESSION_CONSOLE_LOG_ENABLED`    | `true` in `development` or when there is no database, otherwise `false` |
| `consoleLogFormat`  | `SERVERPOD_SESSION_CONSOLE_LOG_FORMAT`     | `text` in `development`, otherwise `json`                               |

Three more settings control [purging](#purge-old-records), which behaves differently enough to be worth reading before you rely on it.

```yaml
sessionLogs:
  persistentEnabled: true   # Store records in the database
  consoleEnabled: true      # Also print them
  cleanupInterval: 6h       # Purge every 6 hours
  retentionPeriod: 30d      # Keep 30 days
  retentionCount: 5000      # Keep at most 5,000 sessions
```

Durations use the same format as [model default values](https://docs.serverpod.dev/4.1.0/concepts/data-and-the-database/models.md#supported-default-values), such as `30d`, `6h`, or `1d 2h 30min`.

:::warning
Setting `persistentEnabled` to `true` without a configured database throws a `StateError` on startup. Persistent logging needs somewhere to persist to.
:::

:::warning
Persistent logging is unavailable on SQLite, which cannot handle the concurrent writes it needs. The server warns and skips it, and nothing takes its place, so enable `consoleEnabled` if you want records in the run modes where it defaults to off.
:::

:::info
Every environment variable in the table takes a real value. Setting one to an empty string is not a way to unset it: the server fails to start. To turn a policy off, set the key to `null` in the config file instead.
:::

## Purge old records

Log tables grow with every call your server handles, so Serverpod can delete old records for you. Cleanup runs on the `cleanupInterval`, and removes session rows that are either older than `retentionPeriod` or beyond the newest `retentionCount`, whichever applies first. Deleting a session row takes its query and log rows with it.

| Setting           | Environment variable                     | Default                  |
| ----------------- | ---------------------------------------- | ------------------------ |
| `cleanupInterval` | `SERVERPOD_SESSION_LOG_CLEANUP_INTERVAL` | Unset, so no purging     |
| `retentionPeriod` | `SERVERPOD_SESSION_LOG_RETENTION_PERIOD` | Unset, so no age limit   |
| `retentionCount`  | `SERVERPOD_SESSION_LOG_RETENTION_COUNT`  | Unset, so no count limit |

:::warning
These three fall back to `24h`, `90d`, and `100000` only when `sessionLogs` is absent from your config entirely. Set any one session-log key, in the file or through an environment variable, and the ones you did not set resolve to unset rather than to those values, switching that policy off with no warning.

Generated projects ship a `sessionLogs` block in the `development`, `test`, and `production` configs, so purging is off in those run modes until you set all three explicitly. Set `cleanupInterval`, `retentionPeriod`, and `retentionCount` together whenever you configure any part of `sessionLogs`.
:::

The `cleanupInterval` setting is the switch for the whole job. With no interval set, nothing is purged whatever the two retention values say. Purging also requires `persistentEnabled`, since there is nothing to delete otherwise.

Cleanup is triggered by log writes rather than by a timer, so a server that is not logging anything does not purge. A single pass gives up after an hour, and the next interval starts a fresh one.

## Related

- [Configuration](https://docs.serverpod.dev/4.1.0/concepts/server-fundamentals/configuration.md): the config files these settings live in.
- [Configuration reference](https://docs.serverpod.dev/4.1.0/concepts/lookups/configuration-reference.md): every session-log key with its environment variable.
- [Sessions](https://docs.serverpod.dev/4.1.0/concepts/endpoints-and-apis/sessions.md): what a session is, and the `log` method.
- [Insights](https://docs.serverpod.dev/4.1.0/tools/insights.md): reading logs and editing runtime settings.
- [Load testing](https://docs.serverpod.dev/4.1.0/concepts/operations/load-testing.md): why persisting every session during a run becomes the bottleneck.

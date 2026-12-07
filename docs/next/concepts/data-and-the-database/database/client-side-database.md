# Client-side database

https://docs.serverpod.dev/next/concepts/data-and-the-database/database/client-side-database

This is unreleased documentation for Serverpod Next version. For up-to-date documentation, see the [latest version (4.2.0)](https://docs.serverpod.dev/concepts/data-and-the-database/database/client-side-database.md).

The client-side database stores data on the device your app runs on, such as a phone or a browser, in a SQLite database. You query it with the same generated model methods you use on the server. This is useful for local caches, offline data, and state that belongs to the app rather than the server.

## Enable the client-side database

A table model opts into the device database with the `database` keyword. Without it, the table lives on the server only, which is the default value, `server`. Three values put a table on the device:

| Value    | What it generates                                                                                                                                                   |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `client` | A table on the device only.                                                                                                                                         |
| `all`    | A table on the server and on the device, as two separate databases.                                                                                                 |
| `sync`   | A table on both, with the device's copy kept up to date by [offline sync](https://docs.serverpod.dev/next/concepts/data-and-the-database/database/offline-sync.md). |

The [Tables](https://docs.serverpod.dev/next/concepts/data-and-the-database/database/tables.md#choosing-where-a-table-lives) page covers the keyword in full.

```yaml
class: Company
table: company
database: client
```

When at least one table model has `database: client`, `all`, or `sync`, the generated `Client` class gets a `createSession` method that opens a SQLite database file and returns a `ClientDatabaseSession`.

:::info
The generated code depends on the `serverpod_database` package. Add it to your client package's `pubspec.yaml`.
:::

## Create a session

On Flutter, resolve a file path and call `createSession`:

```dart
import 'package:flutter/foundation.dart';
import 'package:flutter/widgets.dart';
import 'package:path/path.dart' as p;
import 'package:path_provider/path_provider.dart';
import 'package:my_project_client/my_project_client.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();

  // Point the client at your server as usual.
  final client = Client('http://localhost:8080/');

  // Resolve the database path.
  final path = await resolveDatabasePath('app.db');

  // Create the session to use in database operations.
  final session = await client.createSession(path, isDebugMode: kDebugMode);
}

Future<String> resolveDatabasePath(String fileName) async {
  if (kIsWeb) return fileName;
  final dir = await getApplicationSupportDirectory();
  return p.join(dir.path, fileName);
}
```

:::note
For synced tables, call `createSyncSession` instead of `createSession`. See [Set up offline sync](https://docs.serverpod.dev/next/concepts/data-and-the-database/database/offline-sync/setup.md).
:::

Creating the session opens the database file, so keep one session for the lifetime of the app, for example in your state management, instead of creating a new one per operation. Call `close()` on the session to close the underlying database when you are done with it. On the web there is no file system, which is why the example passes a bare name instead of a path.

:::note
On the web, SQLite runs as WebAssembly in a web worker. Your Flutter app's `web/` directory needs two files, which the [`sqlite_async` web setup](https://pub.dev/packages/sqlite_async#web) links to:

- `sqlite3.wasm`, from the release that matches the `sqlite3` version in your `pubspec.lock`. Without it, `createSession` fails.
- `db_worker.js`, from the release that matches the `sqlite_async` version in your `pubspec.lock`. Without it, the database runs on the page's main thread and is not safe to use from several tabs.

:::

:::info
On native platforms, SQLite runs in WAL mode, so `<path>-shm` and `<path>-wal` files may exist next to the database file while the session is open.
:::

## Run migrations on the device

Client tables get their own migrations. Whenever a migration is created for a project with client database tables, matching SQLite migrations are also generated under the client package's `lib/migrations/` directory.

By default, `createSession` applies pending client migrations when it opens the database (`runMigrations: true`). Passing `false` skips them, which can leave the database out of sync with your models, so only do so if you apply migrations through another code path.

With `isDebugMode: true`, the database integrity is verified after migrations are applied. On SQLite this includes a foreign key check that throws a `SqliteMigrationForeignKeyViolationException` if it finds violating rows. See [Database exceptions](https://docs.serverpod.dev/next/concepts/data-and-the-database/database/exceptions.md#sqlite-foreign-key-checks). On Flutter, pass `kDebugMode` so the verification runs in debug builds only.

## Use the database

The session works like a server-side session in database calls. Pass it to the generated model methods:

```dart
var companies = await Company.db.find(
    session,
    where: (t) => t.name.like('%Ltd'),
    orderBy: (t) => t.name,
);
```

[CRUD](https://docs.serverpod.dev/next/concepts/data-and-the-database/database/crud.md), [filtering](https://docs.serverpod.dev/next/concepts/data-and-the-database/database/filtering.md), [sorting](https://docs.serverpod.dev/next/concepts/data-and-the-database/database/sorting.md), [pagination](https://docs.serverpod.dev/next/concepts/data-and-the-database/database/pagination.md), [relations](https://docs.serverpod.dev/next/concepts/data-and-the-database/database/relations.md), and [transactions](https://docs.serverpod.dev/next/concepts/data-and-the-database/database/transactions.md) all work as they do on the server. Because the database is SQLite, the SQLite-specific behaviors apply:

- `like` and `ilike` are both case-insensitive for ASCII characters. See [filtering](https://docs.serverpod.dev/next/concepts/data-and-the-database/database/filtering.md#ilike).
- Transaction isolation levels are ignored, and transactions always run serialized. See [transactions](https://docs.serverpod.dev/next/concepts/data-and-the-database/database/transactions.md#transaction-isolation).
- [Row locking](https://docs.serverpod.dev/next/concepts/data-and-the-database/database/row-locking.md) calls do nothing, since SQLite allows only one write transaction at a time.
- [Vector](https://docs.serverpod.dev/next/concepts/data-and-the-database/database/vector-and-geography-fields.md#vector-fields) queries are not supported, and [geography](https://docs.serverpod.dev/next/concepts/data-and-the-database/database/vector-and-geography-fields.md#geography-fields) values round-trip through CRUD but throw on spatial query operations.
- Column types and encodings differ from Postgres. See [Field types](https://docs.serverpod.dev/next/concepts/data-and-the-database/models/field-types.md#postgres-vs-sqlite).

## Rebuild widgets when data changes

To keep a widget in sync with the database, [watch](https://docs.serverpod.dev/next/concepts/data-and-the-database/database/crud.md#watching-rows) a query and pass the stream to a `StreamBuilder`. The builder runs with the current rows, then again after every committed write to the watched tables. This example assumes the widget receives the session as `session`:

```dart
class _CompanyListState extends State<CompanyList> {
  // Create the stream once, so rebuilds don't restart the query.
  late final _companies = Company.db.watch(
    widget.session,
    orderBy: (t) => t.name,
  );

  @override
  Widget build(BuildContext context) {
    return StreamBuilder(
      stream: _companies,
      builder: (context, snapshot) {
        final companies = snapshot.data ?? [];
        return ListView(
          children: [for (final company in companies) Text(company.name)],
        );
      },
    );
  }
}
```

The `StreamBuilder` cancels its subscription when the widget is removed, which stops the watch.

## Related

- [Offline sync](https://docs.serverpod.dev/next/concepts/data-and-the-database/database/offline-sync.md): keeping synced tables up to date on the server and on every device that shares them.
- [Migrations](https://docs.serverpod.dev/next/concepts/data-and-the-database/database/migrations.md): how migrations are created, including the device migrations.
- [Tables](https://docs.serverpod.dev/next/concepts/data-and-the-database/database/tables.md#choosing-where-a-table-lives): the `database` keyword and the default id type.

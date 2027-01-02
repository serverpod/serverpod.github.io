# Working with endpoints

https://docs.serverpod.dev/next/concepts/endpoints-and-apis

This is unreleased documentation for Serverpod Next version. For up-to-date documentation, see the [latest version (4.2.0)](https://docs.serverpod.dev/concepts/endpoints-and-apis.md).

Endpoints are how your app talks to your server. You write a method on the server, and Serverpod generates a typed Dart method your app calls directly, with no REST layer, JSON parsing, or API contract to maintain. This page covers defining endpoints, calling them from your app, and pointing the app at each environment. The rest of this section builds on it, with pages on [sessions](https://docs.serverpod.dev/next/concepts/endpoints-and-apis/sessions.md), [error handling](https://docs.serverpod.dev/next/concepts/endpoints-and-apis/error-handling-and-exceptions.md), [streaming](https://docs.serverpod.dev/next/concepts/endpoints-and-apis/streaming.md), [server events](https://docs.serverpod.dev/next/concepts/endpoints-and-apis/server-events.md), and [file uploads](https://docs.serverpod.dev/next/concepts/endpoints-and-apis/file-uploads.md). See [Related](#related) for the full map.

For the client code to be generated:

- Place the endpoint file anywhere under the `lib` directory of your server.
- Create a class that extends `Endpoint`.
- Define methods that return a typed `Future` (or a `Stream`, see [Streaming](https://docs.serverpod.dev/next/concepts/endpoints-and-apis/streaming.md)) and take a `Session` object as their first argument.

The [`Session`](https://docs.serverpod.dev/next/concepts/endpoints-and-apis/sessions.md) object holds information about the call being made and provides access to the database.

## Create an endpoint

```dart
import 'package:serverpod/serverpod.dart';

class ExampleEndpoint extends Endpoint {
  Future<String> hello(Session session, String name) async {
    return 'Hello $name';
  }
}
```

The above code creates an endpoint called `example` (the Endpoint suffix is removed) with the single `hello` method. While [`serverpod start`](https://docs.serverpod.dev/next/concepts/server-fundamentals/running-your-server.md) is running, the client-side code is generated automatically when you save. Outside a start session, run `serverpod generate` (or `serverpod generate --watch`) in the server directory.

## Call an endpoint from your app

Your app calls the method through the generated client:

```dart
var result = await client.example.hello('World');
```

The scaffolded Flutter app already creates that client in `lib/client.dart`, connected to your development server, and `main()` initializes it before running the app:

```dart
// lib/client.dart
final serverUrl = getServerUrl();

late final Client client;

Future<void> initializeClient() async {
  client = Client(await serverUrl)
    ..connectivityMonitor = FlutterConnectivityMonitor();
}

// lib/main.dart
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await initializeClient();
  runApp(const MyApp());
}
```

The `getServerUrl()` helper from `serverpod_flutter` picks the server address from the first of these that is set:

1. The `SERVER_URL` compile-time define, for [choosing the URL per build](#point-the-client-at-each-environment).
2. The `apiUrl` value in `assets/config.json`.
3. The default, `http://localhost:8080/`, where localhost adapts to the platform, so an Android emulator reaches your machine through `10.0.2.2` without any changes.

The `connectivityMonitor` lets the client observe network changes. Projects created with authentication also attach an `authSessionManager` here.

On a physical device, localhost is the device itself, so the app needs your machine's network address instead:

1. Find your machine's LAN IP, with `ifconfig` on Linux/macOS or `ipconfig` on Windows.
2. Set it as the server URL, either as `apiUrl` in `assets/config.json` or with `--dart-define=SERVER_URL=http://192.168.1.20:8080/`.

Also set `publicHost` in the development config to the same IP, so URLs the server hands out, such as public file links, point somewhere the device can reach. See [Configuration](https://docs.serverpod.dev/next/concepts/server-fundamentals/configuration.md).

To enable browser credentials for CORS or use platform-native HTTP clients, see [Configure HTTP calls](https://docs.serverpod.dev/next/concepts/endpoints-and-apis/configure-http-calls.md).

## Point the client at each environment

The resolved server URL is the server the app connects to, so it changes between development, staging, and production. Keep the scaffolded client setup and choose the URL per build with `--dart-define`:

```bash
flutter run --dart-define=SERVER_URL=https://staging.example.com/
```

Without the define, the app falls back to `assets/config.json` and then the local server. For a Flutter web app served by your Serverpod web server, the server provides `config.json` at runtime with its own API address, so the deployed web app finds the right server without a rebuild. In production, use your deployed server's public URL. If you deploy to [Serverpod Cloud](https://docs.serverpod.dev/cloud.md), that is the URL of your deployed app.

## Restrict access to your endpoints

Endpoints are open to any client by default. To require a signed-in user, override `requireLogin` and to require specific scopes, override `requiredScopes`:

```dart
class PrivateEndpoint extends Endpoint {
  @override
  bool get requireLogin => true;

  Future<String> onlyForSignedInUsers(Session session) async {
    return 'Hello ${session.authenticated?.userIdentifier}';
  }
}
```

If a call fails the check, the app receives a typed error. See [error handling](https://docs.serverpod.dev/next/concepts/endpoints-and-apis/error-handling-and-exceptions.md).

For how users sign in and how scopes work, see [Authentication](https://docs.serverpod.dev/next/concepts/authentication/basics.md).

## Pass and return data

Parameters and return values can be of type `bool`, `int`, `double`, `String`, `UuidValue`, `Duration`, `DateTime`, `ByteData`, `Uri`, `BigInt`, [`dynamic`](https://docs.serverpod.dev/next/concepts/data-and-the-database/models/dynamic-fields.md), [vector and geography types](https://docs.serverpod.dev/next/concepts/data-and-the-database/database/vector-and-geography-fields.md), or generated serializable objects ([data models](https://docs.serverpod.dev/next/concepts/data-and-the-database/models.md)). You can also use `List`, `Map`, `Record`, and `Set`, strictly typed with the types above. Null safety is supported, and return types follow the same rules as parameters. A `DateTime` is always converted to UTC when passed.

A method can also take optional positional or named parameters, such as `[int? limit]` or `{int? limit}`. Give an optional parameter a nullable type, not a default value. The generated client doesn't keep default values, so `{int limit = 10}` becomes a required parameter in your app.

Parameters are sent by name in the request between app and server, so renaming an endpoint method's parameters breaks older app builds. See [backward compatibility](https://docs.serverpod.dev/next/concepts/endpoints-and-apis/backward-compatibility.md) before changing a published API.

Binary data over a method call is capped by the request size limit, 512 KiB by default (an oversized call fails with an HTTP 413 error). The limit is the `maxRequestSize` key in the [Configuration reference](https://docs.serverpod.dev/next/concepts/lookups/configuration-reference.md). For transferring files, use the [file upload](https://docs.serverpod.dev/next/concepts/endpoints-and-apis/file-uploads.md) interface instead.

## Exclude an endpoint from generation

If you want the code generator to ignore an endpoint definition, annotate either the entire class or individual methods with `@doNotGenerate`. This is useful for keeping a definition in your codebase without generating server or client bindings for it.

### Exclude an entire `Endpoint` class

```dart
import 'package:serverpod/serverpod.dart';

@doNotGenerate
class ExampleEndpoint extends Endpoint {
  Future<String> hello(Session session, String name) async {
    return 'Hello $name';
  }
}
```

The above code generates no server or client bindings for the example endpoint.

### Exclude individual `Endpoint` methods

```dart
import 'package:serverpod/serverpod.dart';

class ExampleEndpoint extends Endpoint {
  Future<String> hello(Session session, String name) async {
    return 'Hello $name';
  }

  @doNotGenerate
  Future<String> goodbye(Session session, String name) async {
    return 'Bye $name';
  }
}
```

In this case the `ExampleEndpoint` only exposes the `hello` method, and the `goodbye` method is not accessible externally. For how the annotation interacts with inheritance, see [Endpoint inheritance](https://docs.serverpod.dev/next/concepts/endpoints-and-apis/endpoint-inheritance.md).

## Test your endpoints

The generated test tools call your endpoints the same way production code does, against a test database. See [Get started with testing](https://docs.serverpod.dev/next/concepts/testing/get-started.md).

## Related

- [Sessions](https://docs.serverpod.dev/next/concepts/endpoints-and-apis/sessions.md): the object every endpoint method receives.
- [Error handling and exceptions](https://docs.serverpod.dev/next/concepts/endpoints-and-apis/error-handling-and-exceptions.md): typed errors between server and app.
- [Streaming](https://docs.serverpod.dev/next/concepts/endpoints-and-apis/streaming.md): push live data to your app.
- [File uploads](https://docs.serverpod.dev/next/concepts/endpoints-and-apis/file-uploads.md): direct-to-storage uploads.
- [Custom cloud storage](https://docs.serverpod.dev/next/concepts/endpoints-and-apis/custom-cloud-storage.md): local disk, NAS, and custom backends.
- [Endpoint inheritance](https://docs.serverpod.dev/next/concepts/endpoints-and-apis/endpoint-inheritance.md): share behavior across endpoints and reshape module endpoints.
- [Server events](https://docs.serverpod.dev/next/concepts/endpoints-and-apis/server-events.md): publish and subscribe to messages across sessions and servers.
- [Endpoint middleware](https://docs.serverpod.dev/next/concepts/endpoints-and-apis/endpoint-middleware.md): wrap every API request for logging or rate limiting.
- [Configure HTTP calls](https://docs.serverpod.dev/next/concepts/endpoints-and-apis/configure-http-calls.md): CORS credentials and native HTTP stacks.
- [Working with models](https://docs.serverpod.dev/next/concepts/data-and-the-database/models.md): define the data your endpoints exchange.

# Serverpod Framework

https://docs.serverpod.dev/next/framework

This is unreleased documentation for Serverpod Next version. For up-to-date documentation, see the [latest version (4.2.0)](https://docs.serverpod.dev/framework.md).

An open-source full-stack framework for Flutter, built from the ground up for agentic coding. Define your data in YAML and call your server from Flutter through generated, type-safe code.

No REST contracts to maintain, no language switching, and no boilerplate code.

[Quickstart](https://docs.serverpod.dev/next/quickstart.md)
[How Serverpod works](https://docs.serverpod.dev/next/how-it-works.md)

Don't have Flutter set up? Try [Serverpod App Studio](https://docs.serverpod.dev/app-studio.md) instead.

```dart title="server / greeting_endpoint.dart"
class GreetingEndpoint extends Endpoint {
  Future<String> hello(
    Session session,
    String name,
  ) async {
    return 'Hello, $name';
  }
}
```

Serverpod generates the client

```dart title="flutter / main.dart"
final greeting =
    await client.greeting.hello('World');
print(greeting); // Hello, World
```

Endpoint methods on the server become typed methods in your app. Serverpod handles serialization, transport, and code generation.

**Want to learn Serverpod step by step?**

[Build your first app](https://docs.serverpod.dev/next/get-started/creating-endpoints.md)

[Watch the video](https://www.youtube-nocookie.com/embed/fQBlQUNxYWE)

## Explore by feature

### Endpoints and APIs

Write server methods and call them from Flutter.

- [Create an endpoint](https://docs.serverpod.dev/next/concepts/endpoints-and-apis.md)
- [Handle errors](https://docs.serverpod.dev/next/concepts/endpoints-and-apis/error-handling-and-exceptions.md)
- [Upload files](https://docs.serverpod.dev/next/concepts/endpoints-and-apis/file-uploads.md)

### Data and the database

Define models in YAML and query with a type-safe ORM.

- [Define your models](https://docs.serverpod.dev/next/concepts/data-and-the-database/models.md)
- [Read and write data](https://docs.serverpod.dev/next/concepts/data-and-the-database/database/crud.md)
- [Add offline sync](https://docs.serverpod.dev/next/concepts/data-and-the-database/database/offline-sync.md)

### Authentication

Sign in with email, Google, Apple, GitHub, and more.

- [Add sign-in](https://docs.serverpod.dev/next/concepts/authentication/get-started.md)
- [Work with users](https://docs.serverpod.dev/next/concepts/authentication/working-with-users.md)
- [Customize the sign-in screen](https://docs.serverpod.dev/next/concepts/authentication/ui-components.md)

### Real-time and scheduling

Stream data live and schedule tasks to run later.

- [Stream data](https://docs.serverpod.dev/next/concepts/endpoints-and-apis/streaming.md)
- [Schedule tasks](https://docs.serverpod.dev/next/concepts/scheduling/future-calls.md)
- [Run recurring tasks](https://docs.serverpod.dev/next/concepts/scheduling/recurring-tasks.md)

### Web server

Serve REST APIs, webhooks, static files, and HTML.

- [Add REST and webhooks](https://docs.serverpod.dev/next/concepts/web-server/routing.md)
- [Serve static files](https://docs.serverpod.dev/next/concepts/web-server/static-files.md)
- [Serve a Flutter web app](https://docs.serverpod.dev/next/concepts/web-server/flutter-web.md)

### Testing

Test endpoints with Serverpod's built-in test tools.

- [Write your first test](https://docs.serverpod.dev/next/concepts/testing/get-started.md)
- [Simulate sign-in and seed data](https://docs.serverpod.dev/next/concepts/testing/writing-tests.md)
- [Testing best practices](https://docs.serverpod.dev/next/concepts/testing/best-practices.md)

### Development tools

Hot reload your server and app, and inspect your server in Serverpod Insights.

- [Use hot reload](https://docs.serverpod.dev/next/concepts/server-fundamentals/running-your-server.md#save-a-file-to-hot-reload)
- [Inspect with Insights](https://docs.serverpod.dev/next/tools/insights.md)
- [Set up the language server](https://docs.serverpod.dev/next/tools/lsp.md)

### Deploy and operate

Deploy to Serverpod Cloud, or host it yourself.

- [Deploy to Serverpod Cloud](https://docs.serverpod.dev/next/deployments/deploy-to-serverpod-cloud.md)
- [Self-host your server](https://docs.serverpod.dev/next/deployments/custom-hosting/choosing-a-strategy.md)
- [Run in production](https://docs.serverpod.dev/next/concepts/operations/overview.md)

### Upgrading

Move your project to the latest Serverpod version.

- [Upgrade to Serverpod 4](https://docs.serverpod.dev/next/upgrading/upgrade-to-four.md)
- [Serverpod 4 breaking changes](https://docs.serverpod.dev/next/upgrading/breaking-changes-in-four.md)
- [See the changelog (opens in new tab)](https://pub.dev/packages/serverpod/changelog)

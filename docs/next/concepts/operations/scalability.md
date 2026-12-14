# Scalability

https://docs.serverpod.dev/next/concepts/operations/scalability

This is unreleased documentation for Serverpod Next version. For up-to-date documentation, see the [latest version (4.2.0)](https://docs.serverpod.dev/concepts/operations/scalability.md).

When traffic jumps, the first bottlenecks are usually a blocked Dart event loop, an undersized database pool across many nodes, or shared state that only lives in one process. This page covers how Serverpod scales out request-serving instances, and what to change so CPU work, Postgres, auth, caching, and long-lived connections keep up.

Elastic scale-out of request handlers is already covered by [server roles](https://docs.serverpod.dev/next/concepts/server-fundamentals/running-your-server.md#choose-a-server-role). The sections below cover what still bites at high daily active users. Serverpod has no built-in read replicas or Postgres tuning recipe, so use your cloud provider's guides and the escape hatches noted here.

## How Serverpod scales

Each Serverpod process runs on one Dart isolate and one event loop. CPU-heavy work on that isolate delays request handling for every concurrent call on the same process.

HTTPS APIs with JWT auth are largely stateless and scale behind a load balancer. Features that keep in-process state (local caches, local server events, long-lived streams without a shared bus) need either sticky routing, Redis, or a redesign so state lives outside the process.

For serverless or auto-scaled fleets, run request nodes in the `serverless` role (or `monolith` if you accept in-process maintenance), and run `maintenance` on a schedule for future calls and health metric collection. See [Hosting elsewhere](https://docs.serverpod.dev/next/deployments/custom-hosting/hosting-elsewhere.md#server-roles) and [Scheduling overview](https://docs.serverpod.dev/next/concepts/scheduling/overview.md).

## Split request and maintenance work

Use roles so request capacity and background work do not share the same scaling curve:

| Role          | Serves requests | Runs future calls and health metrics |
| ------------- | --------------- | ------------------------------------ |
| `monolith`    | Yes             | Yes (continuous)                     |
| `serverless`  | Yes             | No                                   |
| `maintenance` | No              | Once, then exit                      |

```bash
dart run bin/main.dart --mode production --role serverless
```

Schedule a separate process in the `maintenance` role (for example once per minute) when request nodes run as `serverless`. On pure request nodes you can also disable execution with the `SERVERPOD_FUTURE_CALL_EXECUTION_ENABLED` environment variable set to `false`, so the maintenance process, which reads the same config file, keeps running calls. See [Future call configuration](https://docs.serverpod.dev/next/concepts/scheduling/configuration.md).

## Offload CPU work to isolates

Image decoding, password hashing, and other CPU-bound work should not run on the request isolate. Use Dart's `Isolate.run` with plain data only:

```dart
Future<List<int>> buildThumbnail(List<int> bytes) async {
  return Isolate.run(() {
    // CPU-heavy decode, resize, and encode.
    // Pass only serializable data in and out.
    return processImage(bytes);
  });
}
```

Do not pass a `Session`, database connection, or Redis client into the isolate. Do I/O on the main isolate after the isolate returns.

There is no first-party Serverpod helper for this pattern. For sustained background workloads, raise `futureCall.concurrencyLimit` carefully (default `1`), or plan for a dedicated worker model as your product grows.

## Optimize Postgres queries

Declare indexes in your models for columns you filter and sort on. Without an index that covers an `ORDER BY`, Postgres may sort the full result set before applying `OFFSET` / `LIMIT`. See [Indexing](https://docs.serverpod.dev/next/concepts/data-and-the-database/database/indexing.md).

Prefer [cursor-based pagination](https://docs.serverpod.dev/next/concepts/data-and-the-database/database/pagination.md#cursor-based-pagination) over deep `offset` pages on large tables. Filter with `where: (t) => t.id > lastId`, sort with `orderBy` on `id`, and set a `limit`.

At high scale, treat wide `OR` / `inSet` filters carefully, especially expressions like `(A OR B) AND (C OR D)`. Those shapes can explode into many indexed paths. Prefer a denormalized flag, a `UNION` of simpler indexed queries, or a narrower filter design when those queries dominate load.

## Size the connection pool

Each Serverpod process opens its own pool. The default `database.maxConnectionCount` is `10` (override with `SERVERPOD_DATABASE_MAX_CONNECTION_COUNT`). Across a fleet, the pools of all nodes must fit within the Postgres connection limit:

```text
(number of nodes × maxConnectionCount) + headroom ≤ Postgres max_connections
```

Leave headroom for Insights, maintenance jobs, migrations, and admin tools. Unlimited pools (a negative value, or omitting the key) are easy to misconfigure under auto-scaling. See [Database connection](https://docs.serverpod.dev/next/concepts/data-and-the-database/database/connection.md#configure-connection-pool-size).

## Scale Postgres itself

Assigning CPU, memory, and storage to Postgres is owned by your cloud provider (RDS instance class, Cloud SQL machine type, and similar). Point your operators at those guides rather than copying example parameters into Serverpod config.

Serverpod does not ship a read-only query API (there is no `MyTable.dbro`) and does not auto-route reads to replicas. Practical options today:

- Put a proxy or cloud read endpoint in front of the database (PgBouncer, RDS Proxy, or your provider's reader endpoint) when the proxy can classify traffic.
- Or wrap `session.db` with a [database interceptor](https://docs.serverpod.dev/next/concepts/data-and-the-database/database/database-interceptors.md) that routes selected reads yourself.

Treat third-party Postgres tuning examples as illustrative for your workload and instance size, not as Serverpod defaults.

## Prefer JWT for auth at scale

Modern projects use the [JWT token manager](https://docs.serverpod.dev/next/concepts/authentication/token-managers/jwt-token-manager.md). Access-token verification is local and does not query the database on every request. Refresh still hits the database, but refreshes are far less frequent than ordinary API calls.

[Server-side sessions](https://docs.serverpod.dev/next/concepts/authentication/token-managers/managing-tokens.md) make the opposite tradeoff. They query the database on every validation, and in return they can be revoked immediately. Prefer JWT when request volume is the constraint. Legacy auth key handlers that load a row per request do not belong on a high-QPS fleet.

## Share state across instances with Redis

Local caches (`session.caches.local` and `localPrio`) stay on one process. For values every instance must see, use the [global cache](https://docs.serverpod.dev/next/concepts/endpoints-and-apis/caching.md#the-global-cache-and-redis) with Redis enabled.

Cross-instance [server events](https://docs.serverpod.dev/next/concepts/endpoints-and-apis/server-events.md) need Redis as well. `MessageScope.global` throws a `StateError` without Redis, and the default `MessageScope.auto` falls back to local delivery, so without Redis events silently stop reaching other instances.

[Enable Redis in production config](https://docs.serverpod.dev/next/concepts/operations/redis.md#test-staging-and-production) when you run more than one request node that shares cache entries or broadcast events.

## Choose streams carefully

[Streaming endpoints](https://docs.serverpod.dev/next/concepts/endpoints-and-apis/streaming.md) keep a WebSocket session open for the life of the stream. That is the right model for chat, multiplayer, and live dashboards. At very high concurrent clients per node, long-lived connections consume file descriptors and complicate load balancing and autoscaling.

When fan-out volume is the problem, prefer short HTTPS RPCs for client-to-server work and an external push service (FCM, APNs, or similar) for server-to-client wakeups. Firebase in Serverpod is an auth identity provider, not a push delivery product, so wire push as an integration outside the framework.

Keep `websocketPingInterval` (default 30 seconds) in mind under high connection counts, because each open socket pays keepalive cost.

## Configuration cheat sheet

| Setting                          | Default                                  | Why it matters at scale                                                 |
| -------------------------------- | ---------------------------------------- | ----------------------------------------------------------------------- |
| `role` / `SERVERPOD_SERVER_ROLE` | `monolith`                               | Split request nodes from maintenance work.                              |
| `database.maxConnectionCount`    | `10`                                     | Pool size times node count must fit Postgres.                           |
| `redis.enabled`                  | `true` when a `redis` section is present | Required for shared cache and global events.                            |
| `maxRequestSize`                 | `524288`                                 | Large uploads increase memory pressure.                                 |
| `websocketPingInterval`          | `30` (seconds)                           | Keepalive cost under many open streams.                                 |
| `futureCall.concurrencyLimit`    | `1`                                      | Caps background CPU and database load.                                  |
| `sessionLogs.persistentEnabled`  | on when a database is configured         | Extra database writes per request when on.                              |
| `healthCheckInterval`            | 1 minute                                 | Metrics write load. Aggressive liveness elsewhere can cascade restarts. |

For every key and its environment variable, see the [Configuration reference](https://docs.serverpod.dev/next/concepts/lookups/configuration-reference.md).

## Limits

- No first-class read-replica routing or `dbro` API. Use a proxy or a database interceptor instead.
- No Serverpod-owned production Postgres tuning profile. Follow your cloud database guide instead.
- Isolate offloading is a Dart convention in your code, not a framework API.
- Terraform and sample AWS layouts in community examples are starting points, not production scale blueprints.

## Related

- [Server roles](https://docs.serverpod.dev/next/concepts/server-fundamentals/running-your-server.md#choose-a-server-role): which processes serve traffic versus maintenance.
- [Hosting elsewhere](https://docs.serverpod.dev/next/deployments/custom-hosting/hosting-elsewhere.md): roles and Docker on your own host.
- [Indexing](https://docs.serverpod.dev/next/concepts/data-and-the-database/database/indexing.md): declare indexes for filters and sorts.
- [Caching](https://docs.serverpod.dev/next/concepts/endpoints-and-apis/caching.md): local versus Redis-backed global cache.
- [Redis](https://docs.serverpod.dev/next/concepts/operations/redis.md): enabling Redis, the password, and connecting a GUI.
- [Health checks](https://docs.serverpod.dev/next/concepts/operations/health-checks.md): probes and metric collection under load.
- [Configuration reference](https://docs.serverpod.dev/next/concepts/lookups/configuration-reference.md): every scale-related env var.

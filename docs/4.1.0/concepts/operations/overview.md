# Overview

https://docs.serverpod.dev/4.1.0/concepts/operations/overview

This is documentation for Serverpod 4.1.0, which is no longer actively maintained. For up-to-date documentation, see the [latest version (4.2.0)](https://docs.serverpod.dev/concepts/operations/overview.md).

Once your server is written, the work shifts from building features to running them. This section covers what you need after deployment: seeing what the server is doing, proving to a host that it is healthy, securing the traffic it accepts, finding out when something breaks, scaling past a single process, and measuring it under load.

Everything here works the same whether you deploy to [Serverpod Cloud](https://docs.serverpod.dev/4.1.0/deployments/deploy-to-serverpod-cloud.md) or [host it yourself](https://docs.serverpod.dev/4.1.0/deployments/custom-hosting/choosing-a-strategy.md), though the two differ in how much is set up for you.

## What each page covers

- **[Logging](https://docs.serverpod.dev/4.1.0/concepts/operations/logging.md)**: what the server records for every call, where those records go, and how to keep the log tables from growing without bound.
- **[Health checks](https://docs.serverpod.dev/4.1.0/concepts/operations/health-checks.md)**: the HTTP endpoints a host calls to decide whether your server is alive and ready for traffic, plus the metrics Serverpod collects about itself.
- **[Security and TLS](https://docs.serverpod.dev/4.1.0/concepts/operations/security-and-tls.md)**: how traffic to your server is encrypted, and when you need to configure that yourself.
- **[Exception monitoring](https://docs.serverpod.dev/4.1.0/concepts/operations/exception-monitoring.md)**: reporting exceptions to a monitoring service as they happen. This one is an experimental API.
- **[Scalability](https://docs.serverpod.dev/4.1.0/concepts/operations/scalability.md)**: roles for scale-out, isolates for CPU work, Postgres and connection pools, Redis, JWT auth, and streaming tradeoffs.
- **[Redis](https://docs.serverpod.dev/4.1.0/concepts/operations/redis.md)**: the optional service that lets several server instances share a cache, messages, and auth revocation, plus how to enable it, set its password, run it locally in Docker, and connect a GUI.
- **[Load testing](https://docs.serverpod.dev/4.1.0/concepts/operations/load-testing.md)**: measuring how a production-like server behaves under concurrent traffic, with Locust or the generated client.

## Related

- [Configuration](https://docs.serverpod.dev/4.1.0/concepts/server-fundamentals/configuration.md): the config files and environment variables every setting on these pages is read from.
- [Sessions](https://docs.serverpod.dev/4.1.0/concepts/endpoints-and-apis/sessions.md): the object that produces most of what ends up in your logs.
- [Caching](https://docs.serverpod.dev/4.1.0/concepts/endpoints-and-apis/caching.md): storing values in server memory or Redis.
- [Run code on shutdown](https://docs.serverpod.dev/4.1.0/concepts/server-fundamentals/running-your-server.md#run-code-on-shutdown): cleanup work when the server stops.
- [Insights](https://docs.serverpod.dev/4.1.0/tools/insights.md): the companion app for reading logs and metrics.

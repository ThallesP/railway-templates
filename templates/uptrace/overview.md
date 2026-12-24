# Deploy and Host Uptrace on Railway

Uptrace is an open-source APM built on OpenTelemetry and ClickHouse: distributed tracing, logs and metrics with dashboards and alerts in one app. This template runs Uptrace 2.2 on Railway with ClickHouse, Postgres and Redis, an admin account, a first project and its ingest token, all created at deploy time.

## About Hosting Uptrace

Uptrace is a single Go binary that serves the web UI and API and also receives OpenTelemetry data directly, so there is no separate collector to run. Telemetry goes to ClickHouse, while users, projects, dashboards and alert rules live in Postgres, and Redis serves as a cache.

On Railway this becomes:

- **Uptrace**: the official `uptrace/uptrace` image with a config file that reads every setting from Railway variables. Its public domain serves the UI and accepts OTLP over HTTP, which needs the project's DSN.
- **ClickHouse**: the stock ClickHouse 26.3 image with its own database and user for Uptrace. It is private, password-protected and stores data on a volume.
- **Postgres**: Railway's Postgres for Uptrace's metadata.
- **Redis**: Redis 8 with a password, private to the project.

The config and Dockerfile are public at [github.com/ThallesP/uptrace-on-railway](https://github.com/ThallesP/uptrace-on-railway).

## Common Use Cases

- Distributed tracing for the services you run on Railway, with a service map and latency percentiles per endpoint
- Logs from every app in one place, linked to the traces that produced them
- Metrics dashboards and alerts by email, Slack, Telegram or webhooks
- Spotting slow database queries and failing external calls through OpenTelemetry instrumentation

## Dependencies for Uptrace Hosting

- `uptrace/uptrace` (app), `clickhouse/clickhouse-server` (telemetry storage)
- Railway Postgres for metadata and Redis for caching
- Volumes on ClickHouse, Postgres and Redis

### Deployment Dependencies

- [Uptrace documentation](https://uptrace.dev/get)
- [Send data with OpenTelemetry](https://uptrace.dev/get/opentelemetry-otlp)
- [Build files for this template](https://github.com/ThallesP/uptrace-on-railway)
- [OpenTelemetry OTLP exporter settings](https://opentelemetry.io/docs/languages/sdk-configuration/otlp-exporter/)

### Implementation Details

The `UPTRACE_PROJECT_DSN` variable on the Uptrace service is ready to use. To send data from any app with an OpenTelemetry SDK, set:

```
OTEL_EXPORTER_OTLP_ENDPOINT=https://<your Uptrace domain>
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
OTEL_EXPORTER_OTLP_HEADERS=uptrace-dsn=<UPTRACE_PROJECT_DSN>
OTEL_SERVICE_NAME=my-app
```

Uptrace's own SDKs (Go, Python, Node.js and more) take the same DSN directly. To send email alerts or invites, add `SMTP_ENABLED=true` with `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD` and `SMTP_FROM` to the Uptrace service.

## Why Deploy Uptrace on Railway?

You own the whole stack and pay for the CPU, memory and disk it actually uses. Railway connects the four services over a private network, keeps ClickHouse and Redis off the internet, and lets you give ClickHouse more memory or disk as your data grows.

## Frequently Asked Questions

### How do I sign in the first time?

Use the email you entered at deploy time and the `UPTRACE_ADMIN_PASSWORD` variable on the Uptrace service.

### Where do I find the DSN for my apps?

In the `UPTRACE_PROJECT_DSN` variable on the Uptrace service, and in Uptrace under the project's settings. Requests without a valid DSN get a 401.

### Can I add more projects?

Yes. Create them in the Uptrace UI; each one gets its own DSN. The first project and its token come from the template's variables.

### How long is data kept?

Uptrace deletes data older than the retention period, one day at a time. You set retention in Uptrace. Disk use grows with what you send and how long you keep it, so keep an eye on the ClickHouse volume.

### Can I upgrade Uptrace later?

Yes. Uptrace runs its own Postgres and ClickHouse migrations on start, so a newer `uptrace/uptrace` tag in the [build files](https://github.com/ThallesP/uptrace-on-railway) plus a redeploy is all an upgrade takes.

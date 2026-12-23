# Deploy and Host SigNoz on Railway

SigNoz is an open-source observability platform: traces, logs, metrics, dashboards and alerts in one app, built on OpenTelemetry and ClickHouse. This template runs the current SigNoz release on Railway with four services, a key-protected ingest endpoint and an admin account created for you at deploy time.

## About Hosting SigNoz

SigNoz has three moving parts: the SigNoz app (web UI, query API and alert manager), an OpenTelemetry Collector that receives telemetry and writes it to ClickHouse, and ClickHouse itself. SigNoz keeps users, dashboards and alert rules in a relational database, which here is Railway Postgres.

On Railway this becomes:

- **SigNoz**: the official `signoz/signoz` image, on a public domain. Open it and sign in with the admin email you chose and the generated `SIGNOZ_USER_ROOT_PASSWORD`.
- **Ingester**: SigNoz's OpenTelemetry Collector. It runs the ClickHouse schema migrations on boot, then accepts OTLP. Its public domain takes OTLP over HTTP and requires `Authorization: Bearer <INGESTION_KEY>`. Services in the same Railway project can skip the key and send over the private network (gRPC on 4317, HTTP on 4319).
- **ClickHouse**: ClickHouse 25.12 with an embedded ClickHouse Keeper, so no separate ZooKeeper service is needed. It is private, password-protected and stores data on a volume.
- **Postgres**: Railway's Postgres for SigNoz's own metadata.

The ClickHouse and Ingester build files are public at [github.com/ThallesP/signoz-on-railway](https://github.com/ThallesP/signoz-on-railway). They follow SigNoz's official Foundry single-node layout.

## Common Use Cases

- APM for the apps you already run on Railway: distributed traces, latency and error rates per endpoint
- Centralized logs from every service, searchable and linked to traces
- Dashboards and alerts on infrastructure and business metrics, sent to Slack, email, PagerDuty or webhooks
- LLM and AI app monitoring: SigNoz tracks token usage and cost from OpenTelemetry GenAI spans

## Dependencies for SigNoz Hosting

- `signoz/signoz` (app), `signoz/signoz-otel-collector` (Ingester), `clickhouse/clickhouse-server` (storage)
- Railway Postgres for metadata
- A volume on ClickHouse for telemetry data, and one on Postgres

### Deployment Dependencies

- [SigNoz documentation](https://signoz.io/docs/)
- [Send data to SigNoz with OpenTelemetry](https://signoz.io/docs/instrumentation/)
- [Build files for this template](https://github.com/ThallesP/signoz-on-railway)
- [OpenTelemetry OTLP exporter settings](https://opentelemetry.io/docs/languages/sdk-configuration/otlp-exporter/)

### Implementation Details

To send data from any app with an OpenTelemetry SDK, set:

```
OTEL_EXPORTER_OTLP_ENDPOINT=https://<your Ingester domain>
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
OTEL_EXPORTER_OTLP_HEADERS=Authorization=Bearer <INGESTION_KEY>
OTEL_SERVICE_NAME=my-app
```

From a service in the same Railway project, skip the key and use the private network:

```
OTEL_EXPORTER_OTLP_ENDPOINT=http://${{Ingester.RAILWAY_PRIVATE_DOMAIN}}:4317   # gRPC
OTEL_EXPORTER_OTLP_ENDPOINT=http://${{Ingester.RAILWAY_PRIVATE_DOMAIN}}:4319   # HTTP
```

## Why Deploy SigNoz on Railway?

You own the whole stack and pay for the CPU, memory and disk it actually uses. Railway connects the services over a private network, keeps ClickHouse off the internet, and lets you scale the Ingester or give ClickHouse more memory as traffic grows.

## Frequently Asked Questions

### How do I sign in the first time?

Use the email you entered at deploy time and the `SIGNOZ_USER_ROOT_PASSWORD` variable on the SigNoz service.

### Why does the Ingester need a key?

Its public domain lets apps outside Railway send data. Without the key, anyone who found the URL could fill your ClickHouse. Requests without `Authorization: Bearer <INGESTION_KEY>` get a 401.

### How much does it cost to run?

A fresh, idle install uses about 2.3 GB of RAM in total: around 1.8 GB for ClickHouse, and 250 MB or less for each of the other services. Usage grows with how much telemetry you send. ClickHouse's caches are set small so an idle install stays light; give the service more memory as your data grows.

### How long is data kept?

SigNoz's defaults are 15 days for traces and logs and 30 days for metrics. Change them in SigNoz under Settings → General.

### Can I upgrade SigNoz later?

Yes. Keep SigNoz and the Ingester on matching releases (the versions are listed in the [build repository](https://github.com/ThallesP/signoz-on-railway)) and redeploy both. The Ingester applies any new ClickHouse migrations when it starts.

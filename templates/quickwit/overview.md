# Deploy and Host Quickwit on Railway

Quickwit is an open-source search engine for logs and traces, written in Rust on top of the Tantivy library. This template runs a single Quickwit 0.9 node on Railway with its data on a volume, behind a gateway that asks for a username and password, so the UI, the search API and the OpenTelemetry endpoint are ready right after deploy.

## About Hosting Quickwit

Quickwit indexes JSON documents and keeps them as compact splits that it searches in place, which makes it cheap to keep months of logs. It ships a web UI, a REST API, an Elasticsearch-compatible search API and a built-in OpenTelemetry endpoint for logs and traces.

Quickwit has no login of its own, so this template splits it in two:

- **Quickwit**: the official `quickwit/quickwit` image as a single node, private to the project, with indexes and metadata on a volume.
- **Gateway**: a small Caddy proxy with the only public domain. Every request needs the username and password from its variables, except the `/health/livez` health check.

The Dockerfiles and the Caddy config are public at [github.com/ThallesP/quickwit-on-railway](https://github.com/ThallesP/quickwit-on-railway).

## Common Use Cases

- Collecting logs and traces from your apps through OpenTelemetry, with nothing else to run
- Searching application logs from the Quickwit UI or the REST API
- Viewing traces in Jaeger or Grafana, both of which can read from Quickwit
- Sending logs from Vector, Fluent Bit or your own code through the ingest API

## Dependencies for Quickwit Hosting

- `quickwit/quickwit` (search engine) and `caddy` (gateway with basic auth)
- A volume on the Quickwit service for indexes and metadata

### Deployment Dependencies

- [Quickwit documentation](https://quickwit.io/docs/overview/introduction)
- [Send logs and traces with OpenTelemetry](https://quickwit.io/docs/log-management/otel-service)
- [Ingest API reference](https://quickwit.io/docs/reference/rest-api)
- [Build files for this template](https://github.com/ThallesP/quickwit-on-railway)

### Implementation Details

The Gateway service shows the addresses you need in its `QUICKWIT_URL` and `QUICKWIT_OTLP_ENDPOINT` variables. To send logs and traces from any app with an OpenTelemetry SDK, set:

```
OTEL_EXPORTER_OTLP_ENDPOINT=<QUICKWIT_OTLP_ENDPOINT>
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
OTEL_EXPORTER_OTLP_HEADERS=Authorization=Basic%20<base64 of username:password>
OTEL_SERVICE_NAME=my-app
```

Logs land in the `otel-logs-v0_9` index and traces in `otel-traces-v0_9`, both created by Quickwit on first start. Only OTLP over HTTP with protobuf is reachable from outside; gRPC is not exposed.

For your own data, create an index with a doc mapping and send newline-delimited JSON to `/api/v1/<index>/ingest`, with the same username and password.

## Why Deploy Quickwit on Railway?

You own your logs and pay for the CPU, memory and disk Quickwit actually uses. Railway keeps Quickwit on a private network behind the gateway, builds both services from public Dockerfiles, and lets you grow the volume as your data grows.

## Frequently Asked Questions

### How do I sign in?

Open the Gateway's public domain and use the `QUICKWIT_USERNAME` and `QUICKWIT_PASSWORD` variables on the Gateway service. The same pair works for the API with basic auth.

### Can I change the password?

Yes. Change `QUICKWIT_PASSWORD` on the Gateway and redeploy it. Update any app that sends data with the old one.

### How long is data kept?

Forever, unless you set a retention policy on the index. Disk use grows with what you send, so watch the volume on the Quickwit service and add retention to the OpenTelemetry indexes if you need it.

### Can I connect Grafana or Jaeger?

Yes. Quickwit serves a Jaeger-compatible API and has a Grafana data source plugin. Point them at the Gateway's domain with the username and password.

### Can I upgrade Quickwit later?

Yes. Change the `quickwit/quickwit` tag in the [build files](https://github.com/ThallesP/quickwit-on-railway) and redeploy. Read the Quickwit release notes before you jump a version.

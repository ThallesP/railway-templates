# Deploy and Host Debezium on Railway

Debezium is an open-source change data capture platform: it reads a database's transaction log and turns every insert, update and delete into an event. This template runs Debezium Server 3.8 on Railway, streaming every change in a Postgres database into Redis Streams, one stream per table, ready right after deploy.

## About Hosting Debezium

Debezium Server is the standalone form of Debezium: one Java process that connects to a database, takes a snapshot of the existing rows, then follows the log and sends each change to a sink. It needs no Kafka cluster.

On Railway this becomes three services:

- **Debezium**: the official `quay.io/debezium/server` image, configured entirely through `DEBEZIUM_*` variables. It keeps its position in Redis, so it needs no volume and resumes after a restart.
- **Postgres**: Railway's Postgres started with `wal_level=logical`, which logical replication needs.
- **Redis**: Redis 8 with a password. Changes to `public.orders` land in the stream `railway.public.orders`.

The README and icon are at [github.com/ThallesP/debezium-on-railway](https://github.com/ThallesP/debezium-on-railway).

## Common Use Cases

- Reacting to database changes in other services, such as sending an email when an order is created
- Keeping a search index or cache in sync with Postgres without dual writes in your app
- Feeding an audit log or analytics pipeline from every row change
- Replacing polling jobs that look for updated rows

## Dependencies for Debezium Hosting

- `quay.io/debezium/server` (change data capture)
- Railway Postgres with logical WAL (the source)
- Redis (the change streams and Debezium's offsets)

### Deployment Dependencies

- [Debezium Server documentation](https://debezium.io/documentation/reference/stable/operations/debezium-server.html)
- [Debezium Postgres connector](https://debezium.io/documentation/reference/stable/connectors/postgresql.html)
- [Redis Streams](https://redis.io/docs/latest/develop/data-types/streams/)
- [Template files](https://github.com/ThallesP/debezium-on-railway)

### Implementation Details

Each Redis stream entry has one field: the row's key as JSON (`{"id":1}`), holding the change event as JSON with `before`, `after`, `op` (`c` create, `u` update, `d` delete, `r` snapshot read) and `source`. Numeric and decimal columns arrive as strings (`"19.90"`). Read the streams with `XREAD`, or with `XREADGROUP` to share the work between several consumers. In an app in the same project, set `REDIS_URL=${{Redis.REDIS_URL}}`. A minimal Python consumer:

```python
import json, os, redis
r = redis.from_url(os.environ["REDIS_URL"], decode_responses=True)
last = "0"
while True:
    for _, entries in r.xread({"railway.public.orders": last}, block=2000) or []:
        for last, fields in entries:
            event = json.loads(next(iter(fields.values())))
            print(event["op"], event["after"])
```

Keep the `block` time under your Redis client's socket timeout (redis-py raises `TimeoutError` with `block=5000`).

Debezium creates the `debezium` replication slot and a publication for all tables on first start, so new tables are captured too. To capture only some tables, add `DEBEZIUM_SOURCE_TABLE_INCLUDE_LIST=public.orders,public.customers` to the Debezium service. Any Debezium Server property works as a variable: uppercase it and replace dots with underscores.

## Why Deploy Debezium on Railway?

You get change data capture without running Kafka, and pay for the CPU, memory and disk the three services actually use. Railway connects them over a private network and keeps Debezium's settings in plain variables you can change and redeploy.

## Frequently Asked Questions

### Can I capture my own Postgres instead of the one included?

Yes. Start your Postgres with `wal_level=logical`. On Railway Postgres, copy the start command from this template's Postgres service onto yours and redeploy it. Then set these on Debezium, replacing `MyPostgres` with your service's name:

```
DEBEZIUM_SOURCE_DATABASE_HOSTNAME=${{MyPostgres.PGHOST}}
DEBEZIUM_SOURCE_DATABASE_PORT=${{MyPostgres.PGPORT}}
DEBEZIUM_SOURCE_DATABASE_USER=${{MyPostgres.PGUSER}}
DEBEZIUM_SOURCE_DATABASE_PASSWORD=${{MyPostgres.PGPASSWORD}}
DEBEZIUM_SOURCE_DATABASE_DBNAME=${{MyPostgres.PGDATABASE}}
```

The user needs the `REPLICATION` attribute or superuser (Railway's default `postgres` user has both). Debezium snapshots your existing rows, then streams live changes. If you already streamed from the included Postgres, also change `DEBEZIUM_SOURCE_TOPIC_PREFIX`, so Debezium snapshots the new database instead of reusing the old position. The stream names then start with the new prefix. You can then remove the included Postgres.

### What happens to rows that already exist?

On first start Debezium snapshots every existing row into the streams as `r` events, then switches to live changes.

### Does the replication slot use disk?

Yes, while Debezium is stopped. Postgres keeps the WAL a replication slot hasn't read yet, so the Postgres volume grows until Debezium catches up. If you remove Debezium for good, drop the slot with `SELECT pg_drop_replication_slot('debezium');`.

### Can I send changes somewhere other than Redis?

Yes. Debezium Server also has sinks for Kafka, NATS JetStream, Google Pub/Sub, Amazon Kinesis, HTTP and more. Set `DEBEZIUM_SINK_TYPE` and that sink's variables as described in the Debezium Server documentation.

### How do I upgrade Debezium?

Change the image tag on the Debezium service to a newer `quay.io/debezium/server` release and redeploy. Offsets stay in Redis, so it resumes where it stopped.

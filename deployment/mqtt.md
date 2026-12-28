# MQTT ingestion

MQTT is a second way for gateways to deliver the same Annexure B JSON that they
otherwise POST to `/webhook/*`. Both transports stay active; each message goes
through the same processing code as its HTTP equivalent (validation, dedup,
alerts, Redis, WebSocket).

The backend is a **subscriber** on the client's broker. It never publishes.

## Topics

The layout is set in `.env` (no code change, restart to apply):

```
MQTT_TOPIC_TEMPLATE=rdpms/{stngw_id}/{kind}        # default
MQTT_KIND_NAMES={"fixed":"parameters/fixed"}       # optional renames, JSON
```

`{stngw_id}` is the 8-character hex gateway ID. `{kind}` is replaced by the name
below. With the defaults the topics are `rdpms/<stngw_id>/<kind>`.

| kind (default name) | HTTP equivalent                  |
|---------------------|----------------------------------|
| `fixed`             | `POST /webhook/parameters/fixed` |
| `event`             | `POST /webhook/parameters/event` |
| `health`            | `POST /webhook/health`           |
| `discovery`         | `POST /webhook/discovery`        |
| `information`       | `POST /webhook/information`      |
| `image`             | `POST /webhook/image`            |
| `time_sync_confirm` | `POST /webhook/time_sync_confirm`|
| `config_confirm`    | `POST /webhook/config_confirm`   |

Rules (checked at startup; the app refuses to start with an invalid layout):
the template contains `{stngw_id}` and `{kind}` exactly once each; no `+`, `#`,
spaces, leading/trailing `/` or `//`; kind names may contain `/`; two kinds may
not end up with the same name.

The backend subscribes to one filter per kind (e.g. `rdpms/+/fixed`), not a
catch-all, so the broker policy only needs to allow those filters. Anything
that does not match is never delivered.

The message body is the exact JSON the HTTP endpoint accepts (a bare object or
a one-element array). Only the first object of an array is processed, so send one
gateway per message. Several readings go inside `parameters`. Example (default layout):

```
mosquitto_pub -h BROKER -p 8883 --cafile ca.pem -u gw01 -P '...' -q 1 \
  -t rdpms/01020300/fixed \
  -m '{"stngw_id":"01020300","parameters":[{"para_id":"00010101","prv":[230.5],"prt":["01-01-2026 10:00:00.000"]}]}'
```

Publish with **QoS 1**. The `stngw_id` inside the body must equal the one in the
topic, otherwise the message is dropped.

### Static topics

Gateways that publish to a fixed topic name are listed one by one, each mapped to
a kind. Wildcards are not supported here.

```
MQTT_STATIC_TOPICS={"JARS/RDPMS/JARS":"fixed","JARS/STM32":"fixed"}
```

This is also the default. A value in `.env` replaces the whole list. The gateway
is taken from `stngw_id` in the message body. Restart the backend and the ingest
worker after a change.

The SIP diagrams are fed by a separate service with its own topic list. A new
topic that should appear there has to be added to that service as well.

## Status (admin panel)

`GET /admin/mqtt/status` (admin role) returns: connected or not, since when, last
connection error, the effective topic filter per kind, per-kind message counts by
outcome (`ok`, `bad_json`, `invalid`, `id_mismatch`, `rejected`, `error`, ...) with
last-received times, and per-gateway message counts and last-seen. Counters are
in memory and reset when the backend restarts. It never returns passwords or
certificate paths. A kind with zero messages or an old `last_ok_at` while gateways
are online usually means a topic-name or broker-policy mismatch.

## Configuration (`.env`)

See `.env.example`. Minimum: `MQTT_ENABLED=true`, `MQTT_HOST`, plus credentials
and/or TLS client cert/key. With `MQTT_ENABLED=false` (default) nothing connects.

## Behaviour to be aware of

- **Auth is the broker's job.** `X-API-Key` and the proxy-mTLS check do not apply
  to MQTT. The broker should authenticate each gateway and restrict it to
  publishing to its own topics (those containing its `stngw_id`); only the backend
  needs to subscribe to and receive the per-kind filters above. The payload/topic gateway-ID match is defence in depth.
  Per-gateway certificate binding (`gateways.mtls_cn`) is not enforced over MQTT.
- **Persistent session.** The backend uses a fixed client ID
  (`MQTT_CLIENT_ID`) and QoS 1, so the broker queues messages while the backend
  is down and delivers them on reconnect. Keep the client ID unique per backend
  instance. Dedup makes QoS 1 redelivery safe.
- **Reconnects** automatically with backoff (1s up to 60s).
- **Bad messages are dropped and logged**, never retried: invalid JSON, schema
  failures, unknown topics, ID mismatch, unmapped gateway (same condition that
  returns HTTP 400 today), oversized payloads (`MQTT_MAX_PAYLOAD_BYTES`).
  Counts are in Prometheus as `mqtt_messages_total{kind,status}`.
- **With `QUEUE_ENABLED=true`, `ok` only means queued.** Saving happens in the
  ingest worker. Messages it cannot save (unmapped gateway, or a database error
  after the retries) go to the Redis stream `rdpms:ingest:dlq`.
- **The `telemetry` table needs the unique constraint**
  `uq_telemetry_gateway_para_prt_prv`. Without it every save fails. Check it with
  `\d telemetry` after restoring a database.
- **Single instance.** The app currently runs one uvicorn process, so there is
  one subscriber. If you ever run several, set `MQTT_SHARED_GROUP` (needs a
  broker with shared-subscription support) so each message is handled once, and
  give each instance its own `MQTT_CLIENT_ID`.
- **One direction.** Server-to-gateway commands (time sync, config, info/image
  requests) are not sent over MQTT; the discovery response still only reports
  them as "pending".

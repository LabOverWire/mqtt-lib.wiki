# Broker Bridging

Connect multiple MQTT brokers together to create distributed messaging networks.

---

## Overview

```
┌─────────────────┐                    ┌─────────────────┐
│   Edge Broker   │                    │  Cloud Broker   │
│   (Site A)      │                    │  (AWS IoT)      │
├─────────────────┤     Bridge         ├─────────────────┤
│ sensors/#  ─────┼───────OUT──────────┼> sensors/#      │
│ commands/# <────┼───────IN───────────┼─ commands/#     │
└─────────────────┘                    └─────────────────┘
```

---

## Bridge Directions

| Direction (JSON) | Description                             |
| ---------------- | --------------------------------------- |
| `out`            | Forward local messages to remote broker |
| `in`             | Receive remote messages on local broker |
| `both`           | Bidirectional forwarding                |

---

## Basic Configuration

### Rust

`BridgeConfig::add_topic` takes `(pattern, direction, qos)` directly. Bridges are
attached to a broker via the public `bridges` field on `BrokerConfig`:

```rust
use mqtt5::broker::bridge::{BridgeConfig, BridgeDirection};
use mqtt5::broker::BrokerConfig;
use mqtt5::QoS;

let bridge = BridgeConfig::new("cloud-bridge", "cloud.example.com:1883")
    .add_topic("sensors/#", BridgeDirection::Out, QoS::AtLeastOnce)
    .add_topic("commands/#", BridgeDirection::In, QoS::AtLeastOnce);

let mut config = BrokerConfig::default();
config.bridges.push(bridge);
```

Per-topic prefixes (`local_prefix`, `remote_prefix`) can be set by pushing a
`TopicMapping` onto `bridge.topics` directly or via JSON (see below). At runtime a
`BridgeManager::add_bridge(config)` drives each bridge connection.

### JSON Configuration

```json
{
  "bridges": [
    {
      "name": "cloud-bridge",
      "remote_address": "cloud.example.com:1883",
      "client_id": "edge-bridge-01",
      "topics": [
        {
          "pattern": "sensors/#",
          "direction": "out",
          "qos": "AtLeastOnce"
        },
        {
          "pattern": "commands/#",
          "direction": "in",
          "qos": "AtLeastOnce"
        }
      ]
    }
  ]
}
```

`client_id` defaults to `bridge-<name>` when omitted.

---

## TLS Bridge

Use the `protocol` field to select the transport (`tcp`, `tls`, `quic`, `quics`).
The legacy `use_tls` boolean is still accepted but deprecated in favor of `protocol`:

```json
{
  "bridges": [
    {
      "name": "secure-bridge",
      "remote_address": "broker.example.com:8883",
      "protocol": "tls",
      "ca_file": "/etc/mqtt/certs/ca.pem",
      "tls_server_name": "broker.example.com",
      "topics": []
    }
  ]
}
```

## Mutual TLS (mTLS) Bridge

```json
{
  "bridges": [
    {
      "name": "mtls-bridge",
      "remote_address": "broker.example.com:8883",
      "protocol": "tls",
      "ca_file": "/etc/mqtt/certs/ca.pem",
      "client_cert_file": "/etc/mqtt/certs/client.pem",
      "client_key_file": "/etc/mqtt/certs/client-key.pem",
      "topics": []
    }
  ]
}
```

Set `"insecure": true` to skip certificate verification (testing only).

---

## AWS IoT Bridge

```json
{
  "bridges": [
    {
      "name": "aws-iot-bridge",
      "remote_address": "abcdef123456.iot.us-east-1.amazonaws.com:8883",
      "client_id": "my-edge-device",
      "protocol": "tls",
      "ca_file": "/etc/mqtt/certs/AmazonRootCA1.pem",
      "client_cert_file": "/etc/mqtt/certs/device-cert.pem",
      "client_key_file": "/etc/mqtt/certs/device-key.pem",
      "alpn_protocols": ["x-amzn-mqtt-ca"],
      "topics": [
        { "pattern": "telemetry/#", "direction": "out", "qos": "AtLeastOnce" },
        { "pattern": "commands/#", "direction": "in", "qos": "AtLeastOnce" }
      ]
    }
  ]
}
```

Key settings for AWS IoT:

- `alpn_protocols`: `["x-amzn-mqtt-ca"]` for MQTT over TLS
- Use device certificates from the AWS IoT console
- Download `AmazonRootCA1.pem` from Amazon

---

## Topic Prefix Transformation

Add prefixes when forwarding messages via `remote_prefix` / `local_prefix` on a
topic mapping:

```json
{
  "topics": [
    {
      "pattern": "sensors/#",
      "direction": "out",
      "qos": "AtLeastOnce",
      "remote_prefix": "site-a/"
    }
  ]
}
```

Result: local `sensors/temp` → remote `site-a/sensors/temp`.

---

## Reconnection Settings

Automatic reconnection with exponential backoff:

```json
{
  "bridges": [
    {
      "name": "resilient-bridge",
      "remote_address": "broker.example.com:1883",
      "initial_reconnect_delay": "5s",
      "max_reconnect_delay": "5m",
      "backoff_multiplier": 2.0,
      "max_reconnect_attempts": null,
      "topics": []
    }
  ]
}
```

| Setting                   | Default | Description                   |
| ------------------------- | ------- | ----------------------------- |
| `initial_reconnect_delay` | 5s      | First retry delay             |
| `max_reconnect_delay`     | 5m      | Maximum delay cap             |
| `backoff_multiplier`      | 2.0     | Multiply delay each retry     |
| `max_reconnect_attempts`  | null    | Max retries (null = infinite) |

Backoff sequence: 5s → 10s → 20s → 40s → 80s → 160s → 300s (capped).

---

## Backup Brokers (Failover)

```json
{
  "bridges": [
    {
      "name": "ha-bridge",
      "remote_address": "broker-primary.example.com:1883",
      "backup_brokers": [
        "broker-secondary.example.com:1883",
        "broker-tertiary.example.com:1883"
      ],
      "enable_failback": true,
      "primary_health_check_interval": "30s",
      "connection_retries": 3,
      "first_retry_delay": "1s",
      "retry_jitter": true,
      "topics": []
    }
  ]
}
```

| Setting                         | Default | Description                                   |
| ------------------------------- | ------- | --------------------------------------------- |
| `backup_brokers`                | []      | List of backup broker addresses               |
| `enable_failback`               | true    | Automatically return to primary when healthy  |
| `primary_health_check_interval` | 30s     | How often to check primary when on backup     |
| `connection_retries`            | 3       | Retries per broker before trying next         |
| `first_retry_delay`             | 1s      | Quick first retry before exponential backoff  |
| `retry_jitter`                  | true    | Add ±25% jitter to prevent thundering herd    |

### Protocol Failover

Fall back to other transports when the primary protocol fails. `fallback_protocols`
values are `tcp`, `tls`, `quic`, `quics`; `fallback_tcp: true` is a convenience for
appending TCP:

```json
{
  "bridges": [
    {
      "name": "protocol-fallback-bridge",
      "remote_address": "broker.example.com:8883",
      "protocol": "quics",
      "fallback_protocols": ["tls", "tcp"],
      "topics": []
    }
  ]
}
```

Failover sequence: QUIC (secure) → TLS → TCP.

### QUIC Bridge Options

The stream strategy uses the `StreamStrategy` enum (JSON values are snake_case:
`control_only`, `data_per_topic`, `data_per_publish`):

```json
{
  "bridges": [
    {
      "name": "quic-bridge",
      "remote_address": "broker.example.com:14567",
      "protocol": "quics",
      "quic_stream_strategy": "data_per_topic",
      "quic_flow_headers": true,
      "quic_datagrams": true,
      "quic_max_streams": 100,
      "topics": []
    }
  ]
}
```

---

## Loop Prevention

The broker prevents message loops in bidirectional or multi-broker topologies using
**SHA-256 message fingerprints** (hash of topic + payload + QoS + retain):

- Each forwarded message's fingerprint is cached.
- Duplicate fingerprints seen within the TTL window are dropped.
- Defaults: `loop_prevention_ttl` 60s, `loop_prevention_cache_size` 10,000.

```json
{
  "name": "my-bridge",
  "remote_address": "remote-broker:1883",
  "loop_prevention_ttl": "5m",
  "loop_prevention_cache_size": 50000,
  "topics": []
}
```

> Legitimate duplicate messages (identical content within the TTL window) are also
> dropped — tune the TTL to your workload.

```
┌─────────┐     ┌─────────┐     ┌─────────┐
│ Broker A│────>│ Broker B│────>│ Broker C│
│         │<────│         │<────│         │
└─────────┘     └─────────┘     └─────────┘
      │                               │
      └───────────────────────────────┘
              (loop prevented)
```

---

## Bridge Authentication & Session

```json
{
  "bridges": [
    {
      "name": "auth-bridge",
      "remote_address": "broker.example.com:1883",
      "username": "bridge-user",
      "password": "bridge-password",
      "clean_start": false,
      "keepalive": 60,
      "protocol_version": "mqttv50",
      "try_private": true,
      "topics": []
    }
  ]
}
```

| Setting            | Default   | Notes                                          |
| ------------------ | --------- | ---------------------------------------------- |
| `clean_start`      | false     | Persistent bridge session                      |
| `keepalive`        | 60        | Keep-alive seconds                             |
| `protocol_version` | `mqttv50` | Also `mqttv311`, `mqttv31`                     |
| `try_private`      | true      | Mosquitto-compatible bridge flag               |

Password fields are redacted in `Debug` output.

---

## Load Balancer / Server Redirect

Distinct from bridging: instead of forwarding messages, the broker can redirect
connecting clients to backend brokers using the MQTT v5 `UseAnotherServer` (0x9C)
reason code, selecting a backend by consistent hashing on the client ID.

```json
{
  "bind_addresses": ["0.0.0.0:1883"],
  "load_balancer": {
    "backends": ["mqtt://127.0.0.1:1884", "mqtt://127.0.0.1:1885"]
  }
}
```

```rust
use mqtt5::broker::config::LoadBalancerConfig;
use mqtt5::broker::BrokerConfig;

let config = BrokerConfig::default()
    .with_load_balancer(LoadBalancerConfig::new(vec![
        "mqtt://backend1:1883".into(),
        "mqtt://backend2:1883".into(),
    ]));
```

Clients connecting to the front port receive a redirect and reconnect to their
assigned backend (up to 3 redirect hops).

---

## Multi-Site Topology Example

```
                    ┌─────────────────┐
                    │  Cloud Broker   │
                    │  (Central)      │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
    ┌─────────▼───┐  ┌───────▼─────┐  ┌─────▼───────┐
    │  Site A     │  │  Site B     │  │  Site C     │
    │  (Factory)  │  │  (Office)   │  │  (Retail)   │
    └─────────────┘  └─────────────┘  └─────────────┘
```

Each site bridges to central with a site-specific prefix:

```json
{
  "bridges": [
    {
      "name": "central-bridge",
      "remote_address": "central.example.com:8883",
      "protocol": "tls",
      "topics": [
        {
          "pattern": "sensors/#",
          "direction": "out",
          "qos": "AtLeastOnce",
          "remote_prefix": "site-a/"
        },
        {
          "pattern": "commands/site-a/#",
          "direction": "in",
          "qos": "AtLeastOnce",
          "local_prefix": "commands/"
        }
      ]
    }
  ]
}
```

# QUIC Transport

MQTT over QUIC provides modern, high-performance transport with built-in encryption, multistream support, and connection migration.

> **Feature flag:** QUIC support lives behind the `transport-quic` cargo feature, which is **enabled by default**. If you build `mqtt5` with `default-features = false`, re-enable it with `features = ["transport-quic"]`. (WebSocket is likewise behind `transport-websocket`, also default-on.) The client `migrate()` and `discard_flow()` methods are only compiled with `transport-quic` on non-wasm targets.

---

## Why QUIC?

| Feature               | TCP+TLS                | QUIC                         |
| --------------------- | ---------------------- | ---------------------------- |
| Encryption            | Separate TLS handshake | Built-in TLS 1.3             |
| Connection setup      | 2-3 RTT                | 1 RTT (0-RTT resumption)     |
| Head-of-line blocking | Yes                    | No (streams are independent) |
| Connection migration  | No                     | Yes (survives IP changes)    |
| Multiplexing          | Application layer      | Native streams               |

QUIC also offers **datagram support** (RFC 9221) for unreliable QoS 0 delivery, and **flow headers** for stream state recovery across resets.

---

## URL Schemes and Port

The client auto-detects QUIC from the URL scheme:

| Scheme    | Meaning                                              |
| --------- | --------------------------------------------------- |
| `quic://` | QUIC using the system root certificate store        |
| `quics://`| QUIC with explicit certificate verification         |

The default QUIC port is **14567** (UDP).

---

## Client Usage

### Basic Connection

```rust
use mqtt5::MqttClient;

let client = MqttClient::new("quic-client");
client.connect("quic://broker.example.com:14567").await?;
```

### Custom TLS Certificates

The client is configured through `set_*` methods and a URL — there is no separate
`QuicClientConfig` builder. TLS material is supplied as PEM bytes:

```rust
use mqtt5::MqttClient;

let client = MqttClient::new("quic-client");

// cert_pem, key_pem, ca_cert_pem are Option<Vec<u8>>
let ca_pem = std::fs::read("ca.crt")?;
client.set_tls_config(None, None, Some(ca_pem)).await;

// Mutual TLS (client certificate)
let cert_pem = std::fs::read("client.crt")?;
let key_pem = std::fs::read("client.key")?;
client.set_tls_config(Some(cert_pem), Some(key_pem), Some(std::fs::read("ca.crt")?)).await;

client.connect("quics://broker.example.com:14567").await?;
```

### Low-Level `QuicConfig`

For direct transport construction, `mqtt5::transport::quic::QuicConfig` is a builder taking a
socket address and server name:

```rust
use mqtt5::transport::quic::QuicConfig;
use mqtt5::transport::StreamStrategy;

let config = QuicConfig::new("203.0.113.10:14567".parse()?, "broker.example.com")
    .with_verify_server_cert(true)
    .with_stream_strategy(StreamStrategy::DataPerTopic)
    .with_max_concurrent_streams(100)
    .with_datagrams(true)
    .with_flow_headers(true)
    .with_flow_expire_interval(300)
    .with_connect_timeout(std::time::Duration::from_secs(30));
```

---

## Broker Configuration

### Enable QUIC (programmatic)

`QuicConfig` for the broker lives in `mqtt5::broker::config`:

```rust
use mqtt5::broker::BrokerConfig;
use mqtt5::broker::config::{QuicConfig, ServerDeliveryStrategy};

let config = BrokerConfig::default()
    .with_quic(
        QuicConfig::new("server.crt".into(), "server.key".into())
            .with_bind_address("0.0.0.0:14567".parse()?)
    )
    .with_server_delivery_strategy(ServerDeliveryStrategy::PerTopic);
```

`QuicConfig::new(cert_file, key_file)` defaults its bind addresses to `0.0.0.0:14567` and
`[::]:14567`. Additional builders: `with_ca_file`, `with_require_client_cert`,
`with_bind_addresses`, `with_early_data`.

### CLI

```bash
mqttv5 broker \
  --quic-host 0.0.0.0:14567 \
  --tls-cert server.pem \
  --tls-key server.key \
  --quic-delivery-strategy per-topic
```

Both `--tls-cert` and `--tls-key` are required whenever `--quic-host` is used. Add
`--quic-early-data` to allow 0-RTT resumption.

---

## Stream Strategies

QUIC supports multiple streams per connection. The **client** selects how outbound PUBLISH
packets are distributed across streams; the **broker** independently selects how it delivers
messages back to subscribers.

### Client strategy — `StreamStrategy`

| Variant           | Description                              | Use Case                          |
| ----------------- | ---------------------------------------- | --------------------------------- |
| `ControlOnly`     | All packets on the single control stream (default) | Simple deployments, compatibility |
| `DataPerPublish`  | New unidirectional stream per QoS 1/2 publish      | High-throughput publishing        |
| `DataPerTopic`    | Cached unidirectional stream per topic (LRU, max 100) | Topic isolation                |

> `DataPerSubscription` still exists as a `#[deprecated]` variant that is architecturally
> identical to `DataPerTopic`. Use `DataPerTopic` instead.

The control stream carries CONNECT, CONNACK, SUBSCRIBE, SUBACK, UNSUBSCRIBE, UNSUBACK,
PINGREQ, PINGRESP, DISCONNECT, and AUTH. Data streams carry PUBLISH packets.

### Broker strategy — `ServerDeliveryStrategy`

| Variant       | Description                                         |
| ------------- | --------------------------------------------------- |
| `ControlOnly` | All delivery on the control stream                  |
| `PerTopic`    | Cached bidirectional stream per topic (default)     |
| `PerPublish`  | QoS 0 unidirectional / QoS 1+ bidirectional per publish |

### Configure Strategy (client)

```rust
use mqtt5::transport::StreamStrategy;

client.set_quic_stream_strategy(StreamStrategy::DataPerPublish).await;
client.connect("quic://broker.example.com:14567").await?;
```

### CLI

```bash
# Publisher / subscriber stream strategy: control-only | per-publish | per-topic
mqttv5 pub \
  --url quic://broker.example.com:14567 \
  --topic sensors/data \
  --message '{"temp":25.5}' \
  --quic-stream-strategy per-publish \
  -q 1
```

---

## Datagrams

QoS 0 PUBLISH packets that fit within the maximum datagram size can be sent over unreliable
QUIC datagrams (RFC 9221), skipping retransmission:

```rust
client.set_quic_datagrams(true).await;
```

```bash
mqttv5 pub --url quic://broker.example.com:14567 --quic-datagrams --topic sensors/data --message '...'
```

---

## Flow Headers and MQTT-next

Flow headers are written at the start of each QUIC data stream to identify flow ownership,
persistence flags, and expiry. They follow the mqtt.ai Advanced Multistreams specification and
enable session state recovery across stream resets.

Flow headers require the peer to negotiate the **`MQTT-next`** ALPN protocol. When flow headers
are enabled the client offers ALPN `["MQTT-next", "mqtt"]`; if the server negotiates `mqtt`
instead, flow headers are disabled for that connection. Plain (non-flow-header) connections use
ALPN `mqtt`.

```rust
use mqtt5::time::Duration;

client.set_quic_flow_headers(true).await;
client.set_quic_flow_expire(Duration::from_secs(300)).await;
```

### CLI

```bash
mqttv5 sub \
  --url quic://broker.example.com:14567 \
  --topic 'sensors/#' \
  --quic-flow-headers \
  --quic-flow-expire 300
```

A client can also proactively discard a flow's remote state via
`client.discard_flow(flow_id).await?`.

---

## Connection Migration

QUIC connections survive network changes (e.g. WiFi to cellular). Migration is **client-driven**
on the sender side and automatically **detected** on the broker side.

```rust
let client = MqttClient::new("mobile-client");
client.connect("quic://broker.example.com:14567").await?;

// After the local network changes, rebind to a fresh UDP socket.
// Sessions, streams, and subscriptions all survive.
client.migrate().await?;

client.publish("sensors/temp", b"25.5").await?;
```

`MqttClient::migrate()` calls `Endpoint::rebind()` with a newly bound UDP socket. Calling it on a
non-QUIC transport (or when not connected) returns an error. The broker detects address changes by
comparing `Connection::remote_address()` after each packet and updates its per-IP tracking
atomically — no broker configuration is required.

---

## 0-RTT Resumption

When early data is enabled on both ends, a resumed connection can send application data in the
first flight (0-RTT):

```rust
client.set_quic_early_data(true).await;
client.connect("quic://broker.example.com:14567").await?;

// Query whether the last connect actually used 0-RTT:
if client.was_zero_rtt().await {
    println!("resumed with 0-RTT");
}
```

Broker: pass `--quic-early-data` (CLI) or `QuicConfig::with_early_data(true)`.

---

## Performance Tuning

### Max Concurrent Streams

```bash
mqttv5 pub --url quic://broker.example.com:14567 --quic-max-streams 100
```

### Connection Timeout

```bash
mqttv5 pub --url quic://broker.example.com:14567 --quic-connect-timeout 30
```

### Default Transport Parameters

| Parameter                 | Client              | Broker  |
| ------------------------- | ------------------- | ------- |
| Max idle timeout          | 120s                | 60s     |
| Stream receive window     | 256 KiB             | 256 KiB |
| Connection receive window | 1 MiB               | 1 MiB   |
| Send window               | 1 MiB               | 1 MiB   |
| Datagram buffers          | 64 KiB (configurable) | 64 KiB |

---

## Compatibility

- **EMQX 5.0+** — supports Single Stream mode only. The multistream and Advanced Multistream
  (flow header) modes here are ahead of EMQX; EMQX ignores client-initiated data streams, so
  multi-stream interop tests against it time out.
- Other MQTT-over-QUIC brokers following the draft specification.

---

## Troubleshooting

### Certificate Errors

```
Error: certificate verify failed
```

- Ensure the CA certificate matches the server certificate.
- Ensure the server name in the URL/config matches the certificate CN/SAN.

### Connection Refused

```
Error: connection refused
```

- Verify QUIC is enabled on the broker (`--quic-host`).
- Check the firewall allows **UDP** on port 14567.

### Stream Errors

```
Error: stream reset
```

- May indicate the broker doesn't support multistream.
- Try `StreamStrategy::ControlOnly` (`--quic-stream-strategy control-only`) for compatibility.

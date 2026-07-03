# AWS IoT Integration

Connect to AWS IoT Core with proper certificate authentication and topic validation.

---

## Overview

```
┌─────────────────┐                    ┌─────────────────────────┐
│  Your Device    │                    │      AWS IoT Core       │
│  (mqtt5 client) │                    │                         │
├─────────────────┤     TLS + mTLS     ├─────────────────────────┤
│ Device Cert     │═══════════════════>│ Thing Registry          │
│ Private Key     │                    │ Device Shadow           │
│ Root CA         │                    │ Rules Engine            │
└─────────────────┘                    └─────────────────────────┘
```

The client automatically detects AWS IoT endpoints (`*.iot.*.amazonaws.com`) and
adjusts connection behaviour (e.g. limiting to the first resolved address).

---

## Prerequisites

From AWS IoT Console:

1. **Create a Thing** - Register your device
2. **Create Certificate** - Download device certificate and private key
3. **Attach Policy** - Grant permissions to your device
4. **Download Root CA** - Get `AmazonRootCA1.pem`

You should have:

- `device-cert.pem` - Device certificate
- `device-key.pem` - Device private key
- `AmazonRootCA1.pem` - Amazon Root CA

---

## Basic Connection (port 8883, mTLS)

Store the certificates as PEM bytes with `set_tls_config`, then connect with an
`mqtts://` URL. `set_tls_config` takes `Option<Vec<u8>>` for the client cert, client
key, and CA cert respectively.

```rust
use mqtt5::MqttClient;

let client = MqttClient::new("my-iot-device");

let ca_cert     = std::fs::read("AmazonRootCA1.pem")?;
let device_cert = std::fs::read("device-cert.pem")?;
let device_key  = std::fs::read("device-key.pem")?;

client.set_tls_config(Some(device_cert), Some(device_key), Some(ca_cert)).await;

// Connect to your IoT endpoint
client.connect(
    "mqtts://abcdef123456.iot.us-east-1.amazonaws.com:8883"
).await?;
```

---

## ALPN Protocol (port 443)

When port 8883 is blocked, connect on port 443 using the `x-amzn-mqtt-ca` ALPN
protocol. ALPN requires a fully-built `TlsConfig`, so use
`connect_with_tls_and_options`. `TlsConfig::with_aws_iot_alpn()` is a convenience
that sets the AWS ALPN; the address and hostname come from the `TlsConfig` itself.

```rust
use mqtt5::{MqttClient, ConnectOptions};
use mqtt5::transport::tls::TlsConfig;
use std::net::ToSocketAddrs;

let client = MqttClient::new("my-iot-device");

let host = "abcdef123456.iot.us-east-1.amazonaws.com";
let addr = format!("{host}:443").to_socket_addrs()?.next().unwrap();

let mut tls = TlsConfig::new(addr, host);
tls.load_ca_cert_pem("AmazonRootCA1.pem")?;
tls.load_client_cert_pem("device-cert.pem")?;
tls.load_client_key_pem("device-key.pem")?;
let tls = tls.with_aws_iot_alpn(); // equivalent to with_alpn_protocols(&["x-amzn-mqtt-ca"])

let options = ConnectOptions::new("my-iot-device");
client.connect_with_tls_and_options(tls, options).await?;
```

---

## Subscribe Return Type (SDK compatibility)

For AWS IoT Device SDK compatibility, `subscribe` returns a `(packet_id, qos)`
tuple:

```rust
let (packet_id, granted_qos) = client
    .subscribe("$aws/things/my-device/shadow/update/accepted", |msg| {
        println!("Shadow update accepted: {}", String::from_utf8_lossy(&msg.payload));
    })
    .await?;
```

The callback receives a `Message`; use `msg.topic` and `msg.payload` (see the
[Client Guide](Client-Guide#subscribing) for all `Message` fields).

---

## Device Shadow

### Update Shadow

```rust
let shadow_update = r#"{"state":{"reported":{"temperature":25.5}}}"#;
client.publish_qos1(
    "$aws/things/my-device/shadow/update",
    shadow_update.as_bytes()
).await?;
```

### Subscribe to Shadow Updates

```rust
// Get accepted updates
client.subscribe("$aws/things/my-device/shadow/update/accepted", |msg| {
    println!("Shadow updated: {}", String::from_utf8_lossy(&msg.payload));
}).await?;

// Get rejected updates
client.subscribe("$aws/things/my-device/shadow/update/rejected", |msg| {
    println!("Shadow update rejected: {}", String::from_utf8_lossy(&msg.payload));
}).await?;

// Get delta (desired != reported)
client.subscribe("$aws/things/my-device/shadow/update/delta", |msg| {
    println!("Shadow delta: {}", String::from_utf8_lossy(&msg.payload));
}).await?;
```

### Get Current Shadow

```rust
// Request shadow
client.publish("$aws/things/my-device/shadow/get", b"").await?;

// Subscribe to response
client.subscribe("$aws/things/my-device/shadow/get/accepted", |msg| {
    println!("Current shadow: {}", String::from_utf8_lossy(&msg.payload));
}).await?;
```

---

## Topic Validation

AWS IoT has strict topic rules. `NamespaceValidator` (from
`mqtt5::validation::namespace`) implements the `TopicValidator` trait, whose methods
return `Result<()>` — `Ok(())` means allowed, `Err(MqttError::InvalidTopicName(..))`
means rejected. Bring `TopicValidator` into scope to call `validate_topic_name` /
`validate_topic_filter`.

```rust
use mqtt5::validation::namespace::NamespaceValidator;
use mqtt5::validation::TopicValidator;

let validator = NamespaceValidator::aws_iot()
    .with_device_id("my-device");

// Valid - device can update its own shadow
assert!(validator.validate_topic_name("$aws/things/my-device/shadow/update").is_ok());

// Invalid - device cannot publish to shadow response (read-only) topics
assert!(validator.validate_topic_name("$aws/things/my-device/shadow/update/accepted").is_err());

// Invalid - device cannot publish to another device's shadow
assert!(validator.validate_topic_name("$aws/things/other-device/shadow/update").is_err());
```

`aws_iot()` allows publishing to `shadow/update`, `shadow/delete`, and `jobs/*`
under the configured device id; other `$aws/things/<device>/...` topics and the
`$aws/certificates/` / `$aws/provisioning-templates/` prefixes are rejected for
publish. `is_reserved_topic(topic) -> bool` is also available.

### Reserved Topic Prefixes

| Prefix               | Description        |
| -------------------- | ------------------ |
| `$aws/things/`       | Device Shadow      |
| `$aws/rules/`        | Rules Engine       |
| `$aws/events/`       | Lifecycle events   |
| `$aws/certificates/` | Fleet provisioning |

---

## Fleet Provisioning

Provision devices at scale using claim certificates:

```rust
// 1. Connect with the claim certificate
let ca_cert    = std::fs::read("AmazonRootCA1.pem")?;
let claim_cert = std::fs::read("claim-cert.pem")?;
let claim_key  = std::fs::read("claim-key.pem")?;
client.set_tls_config(Some(claim_cert), Some(claim_key), Some(ca_cert)).await;
client.connect("mqtts://abcdef123456.iot.us-east-1.amazonaws.com:8883").await?;

// 2. Subscribe to the provisioning response
client.subscribe("$aws/certificates/create/json/accepted", |msg| {
    // Save the new certificate from msg.payload
}).await?;

// 3. Request a certificate
client.publish("$aws/certificates/create/json", b"{}").await?;

// 4. Register the thing
client.publish(
    "$aws/provisioning-templates/MyTemplate/provision/json",
    r#"{"SerialNumber": "ABC123"}"#.as_bytes()
).await?;
```

---

## Jobs

Receive and process AWS IoT Jobs:

```rust
// Subscribe to job notifications
client.subscribe("$aws/things/my-device/jobs/notify-next", |msg| {
    let job: serde_json::Value = serde_json::from_slice(&msg.payload).unwrap();
    println!("New job: {job:?}");
}).await?;

// Start job execution
client.publish_qos1(
    "$aws/things/my-device/jobs/start-next",
    r#"{"statusDetails":{}}"#.as_bytes()
).await?;

// Update job status
client.publish_qos1(
    "$aws/things/my-device/jobs/job-123/update",
    r#"{"status":"SUCCEEDED"}"#.as_bytes()
).await?;
```

---

## Broker Bridge to AWS IoT

Bridge your local broker to AWS IoT:

```json
{
  "bridges": [
    {
      "name": "aws-iot-bridge",
      "remote_address": "abcdef123456.iot.us-east-1.amazonaws.com:8883",
      "client_id": "edge-gateway",
      "use_tls": true,
      "ca_file": "AmazonRootCA1.pem",
      "client_cert_file": "device-cert.pem",
      "client_key_file": "device-key.pem",
      "alpn_protocols": ["x-amzn-mqtt-ca"],
      "topics": [
        {
          "pattern": "sensors/#",
          "direction": "out",
          "qos": "AtLeastOnce",
          "remote_prefix": "edge/"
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

---

## CLI Examples

### Publish to AWS IoT

```bash
mqttv5 pub \
  --url mqtts://abcdef123456.iot.us-east-1.amazonaws.com:8883 \
  --cert device-cert.pem \
  --key device-key.pem \
  --ca-cert AmazonRootCA1.pem \
  --topic sensors/temperature \
  --message '{"value": 25.5}' \
  -q 1
```

### Subscribe to Shadow Updates

```bash
mqttv5 sub \
  --url mqtts://abcdef123456.iot.us-east-1.amazonaws.com:8883 \
  --cert device-cert.pem \
  --key device-key.pem \
  --ca-cert AmazonRootCA1.pem \
  --topic '$aws/things/my-device/shadow/update/accepted' \
  -v
```

---

## Troubleshooting

### Connection Refused

```
Error: connection refused
```

- Verify endpoint URL (from AWS IoT Console → Settings)
- Check certificate is attached to a policy
- Ensure policy allows `iot:Connect`

### Not Authorized

```
Error: not authorized
```

- Check IoT policy allows the topic
- Verify client ID matches policy conditions
- Shadow topics require specific permissions

### Certificate Errors

```
Error: certificate verify failed
```

- Ensure using correct root CA (`AmazonRootCA1.pem`)
- Check certificate hasn't expired
- Verify certificate is activated in AWS IoT Console

---

## Example IoT Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "iot:Connect",
      "Resource": "arn:aws:iot:us-east-1:123456789012:client/${iot:Connection.Thing.ThingName}"
    },
    {
      "Effect": "Allow",
      "Action": "iot:Publish",
      "Resource": [
        "arn:aws:iot:us-east-1:123456789012:topic/sensors/*",
        "arn:aws:iot:us-east-1:123456789012:topic/$aws/things/${iot:Connection.Thing.ThingName}/shadow/*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": "iot:Subscribe",
      "Resource": [
        "arn:aws:iot:us-east-1:123456789012:topicfilter/commands/*",
        "arn:aws:iot:us-east-1:123456789012:topicfilter/$aws/things/${iot:Connection.Thing.ThingName}/shadow/*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": "iot:Receive",
      "Resource": "*"
    }
  ]
}
```

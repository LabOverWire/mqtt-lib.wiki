# MQTT Platform

**Complete MQTT v5.0 and v3.1.1 platform featuring client library and broker implementation.**

[![Crates.io](https://img.shields.io/crates/v/mqtt5.svg)](https://crates.io/crates/mqtt5)
[![Documentation](https://docs.rs/mqtt5/badge.svg)](https://docs.rs/mqtt5)
[![License](https://img.shields.io/crates/l/mqtt5.svg)](https://github.com/LabOverWire/mqtt-lib#license)

---

## Platform Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         mqtt5-protocol                                  │
│                    (no_std + alloc compatible)                          │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐    │
│  │   Packets    │ │  Properties  │ │   Session    │ │  Validation  │    │
│  └──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘    │
└─────────────────────────────────────────────────────────────────────────┘
          │                    │                    │
          ▼                    ▼                    ▼
┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│      mqtt5       │  │    mqtt5-wasm    │  │   mqttv5-cli     │
│  (std + Tokio)   │  │ (WASM + browser) │  │  (CLI binary)    │
│                  │  │                  │  │                  │
│ - Native broker  │  │ - Browser client │  │ - pub/sub cmds   │
│ - TCP/TLS/QUIC   │  │ - In-tab broker  │  │ - broker cmd     │
│ - Full features  │  │ - MessagePort    │  │ - acl/passwd     │
└──────────────────┘  └──────────────────┘  └──────────────────┘
```

---

## Crate Overview

| Crate              | Purpose                                                | Install                    |
| ------------------ | ------------------------------------------------------ | -------------------------- |
| **mqtt5**          | Native client + broker for Linux, macOS, Windows       | `mqtt5 = "0.18"`           |
| **mqtt5-protocol** | Protocol core (packets, encoding). `no_std` compatible | `mqtt5-protocol = "0.9"`   |
| **mqtt5-wasm**     | Browser client + in-tab broker                         | `npm install mqtt5-wasm`   |
| **mqttv5-cli**     | Command-line tool                                      | `cargo install mqttv5-cli` |

---

## Quick Links by Use Case

### I want to run an MQTT broker

1. [Installation](Installation) - Get the CLI or library
2. [Broker Guide](Broker-Guide) - Configure and run
3. [Authentication & ACL](Authentication-and-ACL) - Secure your broker

### I want to connect to an MQTT broker

1. [Quick Start](Quick-Start) - Connect in 5 lines of code
2. [Client Guide](Client-Guide) - Full client API
3. [AWS IoT Integration](AWS-IoT-Integration) - Cloud connectivity

### I'm building for embedded/IoT

1. [Embedded Guide](Embedded-Guide) - `no_std` usage
2. Protocol crate works on ARM Cortex-M, RISC-V, ESP32

### I'm building for the browser

1. [WASM Guide](WASM-Guide) - npm package and API
2. WebSocket, MessagePort, BroadcastChannel transports

### I want to use the CLI

1. [CLI Reference](CLI-Reference) - All commands and flags

---

## Key Features

### Broker

- **Multi-transport**: TCP, TLS, WebSocket, QUIC in a single binary
- **Authentication**: Password (argon2), JWT, SCRAM-SHA-256, mTLS
- **Authorization**: ACL with wildcard topic matching, RBAC
- **Bridging**: Broker-to-broker connections with AWS IoT support
- **Monitoring**: $SYS topics, OpenTelemetry integration

### Client

- **Cloud compatible**: AWS IoT, Azure IoT Hub, any MQTT broker
- **Auto-reconnect**: Exponential backoff with session resumption
- **QUIC multistream**: Parallel operations without head-of-line blocking
- **Testing**: Mock client for unit tests

### Protocol

- **Full MQTT v5.0**: All packet types, properties, reason codes
- **MQTT v3.1.1**: Cross-version interoperability
- **Embedded ready**: `no_std` with configurable time provider

---

## Message Flow

```
┌──────────┐         ┌──────────┐         ┌──────────┐
│ Publisher│         │  Broker  │         │Subscriber│
└────┬─────┘         └────┬─────┘         └────┬─────┘
     │                    │                    │
     │ CONNECT            │                    │
     │───────────────────>│                    │
     │ CONNACK            │                    │
     │<───────────────────│                    │
     │                    │                    │
     │                    │            CONNECT │
     │                    │<───────────────────│
     │                    │            CONNACK │
     │                    │───────────────────>│
     │                    │                    │
     │                    │          SUBSCRIBE │
     │                    │<───────────────────│
     │                    │             SUBACK │
     │                    │───────────────────>│
     │                    │                    │
     │ PUBLISH            │                    │
     │───────────────────>│                    │
     │                    │            PUBLISH │
     │                    │───────────────────>│
     │                    │                    │
```

---

## License

Licensed under either of [Apache License 2.0](https://github.com/LabOverWire/mqtt-lib/blob/main/LICENSE-APACHE) or [MIT](https://github.com/LabOverWire/mqtt-lib/blob/main/LICENSE-MIT) at your option.

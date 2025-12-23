# MeshSwarm Infrastructure

ESP32 mesh networking library and PoC for self-organizing, self-healing networks with distributed state synchronization. Foundation layer for AIoT device ecosystems.

**Category:** Infrastructure / Edge AI / Swarm Intelligence
**Status:** Active Development (PoC)
**Repositories:**
- Library: https://github.com/edlovesjava/MeshSwarm
- PoC: https://github.com/edlovesjava/iotmesh

---

## Overview

MeshSwarm enables multiple ESP32 devices to automatically discover each other, form a mesh network, and share state without central authority. Key primitive for building distributed sensor networks and swarm intelligence applications.

```
┌─────────────────────────────────────────────────────────────┐
│                     MESH NETWORK                            │
│                                                             │
│    ┌──────┐     ┌──────┐     ┌──────┐     ┌──────┐        │
│    │Node 1│◄───►│Node 2│◄───►│Node 3│◄───►│Node 4│        │
│    │(coord)     └──┬───┘     └──┬───┘     └──────┘        │
│    └──────┘        │            │                          │
│        ▲           ▼            ▼                          │
│        │       ┌──────┐     ┌──────┐                       │
│        └──────►│Node 5│◄───►│Node 6│                       │
│                └──────┘     └──────┘                       │
│                                                             │
│    All nodes share synchronized key-value state             │
└─────────────────────────────────────────────────────────────┘
```

---

## Core Capabilities

### Self-Organizing Topology
- Nodes automatically discover and connect via painlessMesh
- No manual configuration or central server required
- Network forms organically as devices power on

### Coordinator Election
- Lowest node ID automatically becomes network coordinator
- Deterministic election — all nodes agree without voting protocol
- Re-election on coordinator failure

### Distributed State
- Key-value store synchronized across all nodes
- Conflict resolution: version number + origin ID (lower ID wins ties)
- All nodes converge to identical state deterministically

### Self-Healing
- Network automatically recovers from node failures
- Routes recalculate around missing nodes
- Coordinator re-election when coordinator drops

---

## Architecture

### Library Components

| Component | Description | Optional |
|-----------|-------------|----------|
| Core mesh | Discovery, routing, coordinator election | No |
| Shared state | Distributed key-value store | No |
| State watchers | Callbacks for reactive programming | Yes |
| OTA updates | Firmware updates via mesh gateway | Yes |
| Telemetry | Data collection through gateway nodes | Yes |
| OLED display | SSD1306 128x64 support | Yes |
| Serial console | Debug commands and control | Yes |

### Flash Footprint

| Configuration | Size |
|---------------|------|
| Full features | 58-84KB |
| Core only | 15-20KB |

Feature flags allow disabling optional components for constrained devices.

### Dependencies

- painlessMesh (mesh networking)
- ArduinoJson (data handling)
- Adafruit SSD1306 & GFX (display, optional)
- DHT sensor library (for sensor node examples)

---

## PoC Node Types (iotmesh)

| Node Type | Role | Hardware |
|-----------|------|----------|
| Button controller | Input, triggers state changes | Button + ESP32 |
| LED output | Actuator, responds to state | LED + ESP32 |
| Observer | Display-only, shows network state | OLED + ESP32 |
| PIR sensor | Motion detection, publishes presence | PIR + ESP32 |
| DHT11 sensor | Environmental, publishes temp/humidity | DHT11 + ESP32 |

Multi-zone support allows multiple sensors of same type with unique identifiers.

---

## Integration with AIoT Projects

### Fingertop Devices

| Current Approach | MeshSwarm Alternative |
|------------------|----------------------|
| ESP-NOW peer-to-peer | Mesh with automatic routing |
| BLE to phone/hub | Mesh gateway to WiFi |
| Direct pairing | Auto-discovery, no pairing needed |

MeshSwarm could replace or complement ESP-NOW in [moodring](../fingertop/moodring/moodring-concept.md) ring-to-ring communication. Benefits:
- No explicit pairing — rings auto-discover
- Multi-hop routing — larger range
- Shared state — all rings see network mood

### Health Hub

[health-hub](../health-hub/health-hub-concept.md) could operate as mesh gateway:
- Aggregates sensor data from mesh nodes
- Bridges mesh to WiFi/cloud
- Coordinator role for reliability

### Smart Fabrics

[smart-fabrics](../../../ideas/concepts/smart-fabrics.md) sensors could be mesh nodes:
- Each garment zone as a node
- Distributed sensing with local consensus
- Gateway in pocket/belt module

---

## Edge AI Directions

MeshSwarm provides substrate for distributed intelligence:

| Direction | Application |
|-----------|-------------|
| **Distributed anomaly detection** | Each node detects local anomalies, shares alerts via state |
| **Consensus sensing** | Multiple nodes vote on environmental state |
| **Swarm coordination** | Emergent behavior from local rules + shared state |
| **Federated inference** | Split model across nodes, aggregate results |

Aligns with [exploration-directions](../../../ideas/aiot/exploration-directions.md) Edge AI section.

---

## Development Status

### Completed
- [x] Core mesh networking
- [x] Coordinator election
- [x] Distributed state with conflict resolution
- [x] State watchers/callbacks
- [x] Multiple sensor node examples
- [x] OLED display support
- [x] Serial console

### In Progress / Planned
- [ ] OTA firmware updates via gateway
- [ ] Telemetry aggregation
- [ ] Power optimization for battery nodes
- [ ] Integration examples with fingertop hardware

---

## Open Questions

- [ ] Power consumption in mesh mode vs deep sleep tradeoffs
- [ ] Maximum practical network size before state sync overhead dominates
- [ ] Security model — encryption, authentication in mesh
- [ ] Gateway redundancy — multiple gateways, failover
- [ ] How to integrate BLE peripherals (health sensors) with mesh nodes

---

## Related

- [fingertop-computing](../../../ideas/concepts/fingertop-computing.md) — Potential mesh node form factor
- [health-hub](../health-hub/health-hub-concept.md) — Potential mesh gateway role
- [smart-fabrics](../../../ideas/concepts/smart-fabrics.md) — Distributed sensing mesh application
- [exploration-directions](../../../ideas/aiot/exploration-directions.md) — Edge AI and swarm intelligence directions

---

*Status: Active PoC*
*Domain: AIoT Infrastructure*

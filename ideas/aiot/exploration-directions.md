# AIoT Exploration Directions

Jumping-off points for research and ideation. Not fully formed concepts — seeds to explore.

---

## Ambient/Passive Sensing

Sensing integrated into environment rather than worn.

| Direction | Description | Links |
|-----------|-------------|-------|
| Smart furniture | Fabric sensors in chairs, beds — posture, occupancy, sleep quality | [smart-fabrics](../concepts/smart-fabrics.md) |
| Structural health | Bridges, buildings — strain/vibration monitoring over time | — |
| Agricultural mesh | Soil sensor networks — moisture, nutrients, pest detection | — |
| Air quality grid | Distributed indoor/outdoor air quality sensing | — |

---

## Wearables Beyond Fitness

Expanding wearable sensing beyond health metrics.

| Direction | Description | Links |
|-----------|-------------|-------|
| Safety gear | PPE that detects falls, impacts, gas exposure | [smart-fabrics](../concepts/smart-fabrics.md) |
| Fatigue detection | Industrial worker alertness monitoring | — |
| Gesture input | Hands-free control via movement/position sensing | [fingertop-computing](../concepts/fingertop-computing.md) |
| Haptic navigation | Clothing-based directional/alert feedback | [smart-fabrics](../concepts/smart-fabrics.md) |

---

## Edge AI Angles

Intelligence at the device level, not cloud-dependent. [mesh-swarm](../../projects/aiot/infrastructure/mesh-swarm.md) provides infrastructure substrate.

| Direction | Description | Links |
|-----------|-------------|-------|
| Anomaly detection | On-device pattern recognition — send alerts, not streams | [mesh-swarm](../../projects/aiot/infrastructure/mesh-swarm.md) |
| Federated learning | Model training across device mesh without centralizing data | [mesh-swarm](../../projects/aiot/infrastructure/mesh-swarm.md) |
| TinyML maintenance | Predictive maintenance on constrained MCUs | — |
| Sound classification | Edge audio recognition (glass break, machine fault, voice) | — |
| Swarm consensus | Distributed voting/agreement on sensor readings | [mesh-swarm](../../projects/aiot/infrastructure/mesh-swarm.md) |

---

## Human-Environment Interface

Adaptive environments responding to human presence and state.

| Direction | Description | Links |
|-----------|-------------|-------|
| Adaptive HVAC/lighting | Presence + pattern-based environmental control | — |
| Context-aware notifications | Location + activity + time filtering | [health-hub](../../projects/aiot/health-hub/health-hub-concept.md) |
| Personal microclimate | Localized heating/cooling control | — |
| Accessibility aids | Vibration patterns, spatial audio for navigation | [smart-fabrics](../concepts/smart-fabrics.md) |

---

## Infrastructure/Industrial

Commercial and industrial IoT applications.

| Direction | Description | Links |
|-----------|-------------|-------|
| Asset tracking | Location + environmental context (temp, shock, humidity) | — |
| Predictive maintenance | Equipment monitoring for failure prediction | — |
| Cold chain | Temperature monitoring through supply chain | — |
| Utility metering | Smart meters with leak/fault detection | — |

---

## Catalog Shape

Questions for filtering and focus:

- **Feasibility** — What's buildable with current skills/resources?
- **Novelty** — What's underexplored vs crowded market?
- **Vertical** — Consumer, industrial, research, healthcare?
- **Synergy** — What builds on existing [fingertop-computing](../concepts/fingertop-computing.md), [smart-fabrics](../concepts/smart-fabrics.md), [health-hub](../../projects/aiot/health-hub/health-hub-concept.md) work?

Current focus leans **consumer/personal health** with **research-grade prototyping**. Industrial and infrastructure are interesting but different market dynamics.

---

## Next Steps

Directions worth promoting to full concept docs:

- [ ] Pick 1-2 ambient sensing directions to explore
- [ ] Define edge AI strategy for existing projects (moodring, pulseox anomaly detection?)
- [ ] Explore accessibility angle — underserved, meaningful impact

---

*Status: Brainstorm / Exploration Index*
*Domain: AIoT*

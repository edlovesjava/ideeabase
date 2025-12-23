# Fingertop Computing

Ultra-miniaturized wearable computing devices worn on the hand - rings, nail-mounted, or other finger-adjacent form factors.

## Position in the Lineage

Desktop → Laptop → Palmtop → Wrist → **Fingertop**

Distinct from smartwatches (screen-centric, active use) and fitness bands (passive tracking, wrist-mounted). Fingertop devices operate at the point of interaction with the world.

## Core Characteristics

| Aspect | Constraint |
|--------|------------|
| **Location** | Finger, nail, knuckle, palm-adjacent |
| **Power** | Microwatts to low milliwatts |
| **Compute** | Minimal local processing, offload-first |
| **Sensing** | Passive, continuous, low-duty-cycle |
| **Output** | LED, haptic, no screen |
| **Interaction** | Ambient, glanceable, social |

## Design Philosophy

**Sense passively, communicate upward.**

Fingertop devices are sensor nodes in a personal area network. They gather biometric or environmental data and relay to more capable devices:

```
[Fingertop] → BLE/NFC → [Phone/Watch/Hub] → Cloud
```

Local intelligence is limited to:
- Signal filtering and preprocessing
- Threshold detection for wake events
- Device-to-device proximity/pairing

Heavy computation happens elsewhere.

## Form Factors

| Form | Pros | Cons |
|------|------|------|
| **Ring** | Stable position, social acceptability | Sizing, bulk |
| **Nail-mounted** | Very small, replaceable | Adhesion, nail growth |
| **Clip/band** | Adjustable | Less secure |
| **Implant** | Always present | Invasive, regulatory |

Can be **ornamental** (jewelry, visible, statement piece) or **discreet** (skin-tone, minimal, hidden).

## Sensing Opportunities

Hand location provides unique sensing advantages:

| Signal | Why Finger |
|--------|------------|
| Pulse/SpO2 | Capillary density at fingertip |
| GSR/EDA | Eccrine glands on palm side |
| Skin temp | Peripheral circulation indicator |
| Gesture | Fingers are primary manipulators |
| Touch context | What are you interacting with |
| Proximity | Hand enters spaces before body |

## Power Strategy

Target: **Days to weeks** on tiny cells (30-100mAh) or energy harvesting.

Techniques:
- Deep sleep with wake-on-event (accelerometer interrupt, proximity)
- Duty-cycled sensing (sample every N seconds, not continuous)
- Burst transmission (collect, compress, send in batches)
- Offload all compute to paired device
- Energy harvesting where possible (NFC, thermal, motion)

## Communication

| Protocol | Use Case |
|----------|----------|
| BLE | Primary uplink to phone/watch |
| ESP-NOW | Fast peer-to-peer between fingertop devices |
| [mesh-swarm](../../projects/aiot/infrastructure/mesh-swarm.md) | Self-organizing mesh with shared state (alternative to ESP-NOW) |
| NFC | Tap interactions, energy harvesting |
| Capacitive | Touch detection between devices |

## Related Projects

- [moodring](../../projects/aiot/fingertop/moodring/moodring-concept.md) — GSR/temp sensing, LED feedback, ring-to-ring interaction
- [pulseox](../../projects/aiot/fingertop/pulseox/pulseox-concept.md) — SpO2 and pulse monitoring
- [health-hub](../../projects/aiot/health-hub/health-hub-concept.md) — Upstream aggregator hub for fingertop sensors

## Related Concepts

- [smart-fabrics](./smart-fabrics.md) — Complementary soft/textile sensing (distributed body coverage vs fingertip point sensing)

## Open Questions

- Optimal power/sense tradeoff for different use cases
- Standards for fingertop-to-hub communication
- Social acceptance thresholds for visible vs discreet
- Regulatory path for health-adjacent sensing (FDA considerations for SpO2)

---

*Concept: Fingertop Computing*
*Domain: AIoT / Wearables*

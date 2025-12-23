# Personal Health Hub

**Category:** Wearable / Health Monitoring / AIoT Gateway
**Status:** Concept

## Summary

A portable health monitoring hub that aggregates data from companion wearable sensors, including [fingertop-computing](../../../ideas/concepts/fingertop-computing.md) devices. Serves as gateway, display, and emergency alert system while maintaining an approachable, non-clinical aesthetic. Available in three form factors to suit different user preferences and use cases.

## System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    FINGERTOP SENSORS                        │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │ moodring │  │ pulseox  │  │ HR strap │  │ BP cuff  │    │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘    │
│       │             │             │             │           │
│       └─────────────┴──────┬──────┴─────────────┘           │
│                            │ BLE                            │
│                            ▼                                │
│                    ┌──────────────┐                         │
│                    │  HEALTH HUB  │                         │
│                    │  (central)   │                         │
│                    └──────┬───────┘                         │
│                           │ WiFi / LTE-M                    │
│                           ▼                                 │
│              ┌────────────────────────┐                     │
│              │  Cloud / Home Server   │                     │
│              │  Caregiver Dashboard   │                     │
│              └────────────────────────┘                     │
└─────────────────────────────────────────────────────────────┘
```

## Form Factors

### Pocket Watch
Classic pocket watch styling with round display (1.28" GC9A01 LCD or e-paper). Rotary encoder styled as winding knob for navigation. Side buttons for quick actions. Chain or clip attachment. The retro aesthetic makes health monitoring feel personal rather than medical.

### Pendant
Necklace form optimized for emergency alert functionality. Smaller or no display, relies on haptic feedback. Large accessible emergency button. Lightweight for all-day wear. Can be worn visibly or tucked under clothing.

### Fob
Compact clip-on device for belt, bag, or lanyard. Balances the watch's full display capability with the pendant's portability. Quick-glance display showing essential metrics.

## Hub Specifications

| Component | Specification |
|-----------|---------------|
| MCU | ESP32-S3 (BLE central + WiFi) |
| Display | 1.28" round GC9A01 LCD or e-paper |
| Input | Rotary encoder, side buttons |
| Connectivity | BLE 5.0 central, WiFi, optional LTE-M |
| Power | LiPo battery, USB-C charging |
| Feedback | Vibration motor, piezo buzzer |

## Companion Sensors

The hub acts as BLE central, aggregating data from low-power peripherals. Can integrate with custom [fingertop-computing](../../../ideas/concepts/fingertop-computing.md) sensors or existing devices using standard GATT profiles.

| Sensor | Description | Related Project |
|--------|-------------|-----------------|
| Pulse Oximeter | SpO2 and heart rate via MAX30102 | [pulseox](../fingertop/pulseox/pulseox-concept.md) |
| Mood Ring | GSR, temperature, social interaction | [moodring](../fingertop/moodring/moodring-concept.md) |
| Heart Rate Monitor | Continuous HR from chest strap or wrist band | Standard BLE HR Service |
| Step Counter | Accelerometer-based activity tracking | — |
| Blood Pressure | Cuff-based periodic readings | — |
| Emergency Pendant | Dedicated panic button, deep sleep | — |
| Smart Garment | Respiration, posture, distributed temp/GSR | [smart-fabrics](../../../ideas/concepts/smart-fabrics.md) |

## Core Features

### Health Monitoring
- Real-time vital signs from connected sensors
- Trend graphs and historical visualization
- Configurable alert thresholds (SpO2, HR, irregular rhythm)
- Daily/weekly health summaries

### Emergency Response
- One-touch alert via pendant or hub button
- Automatic alerts on anomalies (SpO2 drop, fall detection)
- Configurable contact list (family, caregivers, services)
- Location sharing when alert triggered (GPS/cellular variants)

### Gateway Functions
- WiFi sync to cloud or home server
- Optional cellular for independent connectivity
- Local data logging when offline
- Caregiver dashboard integration

## User Interface

LVGL-based circular UI with watch face metaphor. Apps accessible via rotary encoder navigation:
- Vitals (current readings)
- Trends (graphs)
- Alerts (history and settings)
- Sensors (connection status)
- Settings

## Target Users

- Elderly individuals wanting health monitoring without clinical aesthetics
- People with chronic conditions requiring vital sign tracking
- Caregivers wanting remote visibility into loved one's health
- Anyone wanting a personal health aggregation system

## Technical Considerations

- Battery life is primary challenge with always-on BLE central and display
- E-paper variant trades refresh rate for significant power savings
- Aggressive sleep states with wake-on-button for pendant/fob variants
- Standard BLE GATT profiles enable off-the-shelf device integration
- Blood pressure requires active cuff measurement (not continuous)

## Open Questions

- [ ] LTE-M module adds cost/size — worth it for independent alerting?
- [ ] E-paper vs LCD tradeoff for different form factors?
- [ ] Custom sensors vs integration with existing consumer devices?
- [ ] Cloud platform or self-hosted for privacy-conscious users?
- [ ] How does moodring data integrate — stress/wellness overlay on vitals?

---

## Related

- [fingertop-computing](../../../ideas/concepts/fingertop-computing.md) — Rigid sensor node concept
- [smart-fabrics](../../../ideas/concepts/smart-fabrics.md) — Soft/textile sensor concept
- [mesh-swarm](../infrastructure/mesh-swarm.md) — Mesh networking infrastructure (alternative to BLE-only)
- [pulseox](../fingertop/pulseox/pulseox-concept.md) — SpO2 sensor project
- [moodring](../fingertop/moodring/moodring-concept.md) — GSR/mood sensor project

---

*Concept originated: December 2024*
*Category: AIoT / Health / Wearables*

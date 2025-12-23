# Fingertop Pulse Oximeter

## Overview

A finger-worn SpO2 and pulse rate monitor in the [fingertop-computing](../../../../ideas/concepts/fingertop-computing.md) category. Blood oxygen sensing for wellness tracking with wireless connectivity.

**Category:** [fingertop-computing](../../../../ideas/concepts/fingertop-computing.md)
**Status:** Concept
**Form factors:** Clip (ClipOx) or Ring

---

## Design Goals

- **Quick spot checks** — power on, clip/wear, reading in seconds
- **BLE connectivity** — sync readings to phone or hub device
- **Long standby** — weeks to months on small cell with occasional use
- **Hackable** — exposed UART/I2C for tinkering, OTA firmware updates
- **Wellness positioning** — not medical device, avoids regulatory burden

---

## Form Factor Options

| Form | Pros | Cons | Use Case |
|------|------|------|----------|
| **Clip (ClipOx)** | Familiar, stable optical coupling, room for display | Bulkier, not continuous wear | Spot checks, sleep studies |
| **Ring** | Always-on, discreet, continuous | Sizing, tighter power budget, no display | Continuous monitoring |
| **Nail-mounted** | Very small, replaceable | Adhesion, limited space | Ultra-discreet |

Initial prototype: **Clip form factor** — easier to validate sensing, room for OLED feedback.

---

## Sensing

### Reflective Pulse Oximetry

Traditional clip oximeters use transmissive (light through finger). Compact form factors require **reflective** — LED and photodetector on same side, measuring backscattered light.

| Measurement | Method |
|-------------|--------|
| SpO2 | Red + IR absorption ratio |
| Pulse rate | PPG waveform analysis |
| Perfusion index | PPG signal strength |

Challenges:
- Lower signal amplitude than transmissive
- More sensitive to motion artifact
- Ambient light interference

Proven viable in Oura Ring, Garmin watches, and similar devices.

---

## Hardware Architecture

### Core Components

| Component | Part | Notes |
|-----------|------|-------|
| MCU | ESP32-C3 SuperMini or XIAO | Ultra-compact, BLE, low power modes |
| Sensor | MAX30102 | Red + IR LEDs, integrated photodetector |
| Display | 0.49" OLED (64x32) | I2C, fits on clip body (clip variant) |
| Power | 100-150mAh LiPo | USB-C charging via MCU board |
| Input | Momentary button | Wake from sleep, trigger reading |

### Block Diagram (Clip Variant)

```
                    ┌─────────────────────────────────────┐
                    │           CLIP BODY (TOP)           │
                    │  ┌───────┐  ┌──────┐  ┌─────────┐   │
                    │  │ OLED  │  │ MCU  │  │  LiPo   │   │
                    │  │ 0.49" │  │ESP32 │  │ 100mAh  │   │
                    │  └───────┘  └──────┘  └─────────┘   │
                    │              [BTN]                  │
                    └─────────────────────────────────────┘
                                    │
                              spring hinge
                                    │
                    ┌─────────────────────────────────────┐
                    │         CLIP PAD (BOTTOM)           │
                    │         ┌────────────┐              │
                    │         │  MAX30102  │              │
                    │         │  (sensor)  │              │
                    │         └────────────┘              │
                    │           ↓↑ light                  │
                    │        [fingertip]                  │
                    └─────────────────────────────────────┘
```

### I2C Bus

Both sensor and display share a single I2C bus:
- MAX30102 address: `0x57`
- SSD1306 OLED address: `0x3C`

### Power Budget

| State | Current | Duration | Notes |
|-------|---------|----------|-------|
| Deep sleep | ~5μA | Hours/days | RTC + button wake |
| Active reading | ~20mA | 10-30 sec | Sensor + MCU + display |
| BLE transmit | ~80mA peak | Bursts | Brief connection events |

With a 100mAh cell: months of standby, or ~200-300 readings per charge.

---

## Mechanical Design (Clip Variant)

### Clip Mechanism

- **Top shell**: Houses MCU, battery, display, button
- **Bottom pad**: Houses MAX30102 sensor module
- **Hinge**: Spring-loaded, opens ~30° for easy finger insertion
- **Materials**: 3D printed shell, silicone pad on sensor side

### Sensor Placement

- Sensor must be flush or slightly proud of the pad surface
- Dark/opaque housing around sensor to block ambient light
- Slight pressure needed for good optical coupling

### Dimensions Target

- Clip body: ~35mm x 20mm x 15mm
- Weight: <20g with battery
- Finger opening: 15-20mm (adjustable spring tension)

---

## Firmware Architecture

### State Machine

```
                    ┌──────────┐
          timeout   │          │  button press
        ┌──────────►│  SLEEP   ├──────────────┐
        │           │          │              │
        │           └──────────┘              ▼
        │                              ┌──────────┐
        │                              │   WAKE   │
        │                              └────┬─────┘
        │                                   │
        │                                   ▼
        │                              ┌──────────┐
        │           stable readings    │          │
        │          ┌───────────────────┤ READING  │
        │          │                   │          │
        │          ▼                   └────┬─────┘
        │   ┌──────────┐                    │
        │   │          │              finger removed
        │   │ DISPLAY  │                    │
        │   │          │◄───────────────────┘
        │   └────┬─────┘
        │        │ timeout / button
        └────────┘
```

### Core Logic

```cpp
void setup() {
    initI2C();
    initDisplay();
    initSensor();
    initBLE();
    enterSleep();
}

void loop() {
    if (wakeEvent()) {
        displayWaking();

        while (fingerPresent()) {
            reading = takeSample();
            updateDisplay(reading.spo2, reading.hr);

            if (reading.stable) {
                logReading(reading);
                bleSendIfConnected(reading);
            }
        }

        displaySummary();
        delay(DISPLAY_TIMEOUT);
        enterSleep();
    }
}
```

### Algorithm Notes

- Average readings over 4-5 seconds for stability
- Reject readings with poor signal quality (low amplitude, motion artifacts)
- Display confidence indicator (signal quality bar)
- SparkFun MAX3010x library provides baseline algorithm

---

## Connectivity

### BLE Services (Standard)

| Service | UUID | Characteristic |
|---------|------|----------------|
| Heart Rate | 0x180D | Heart Rate Measurement (0x2A37) |
| Pulse Oximeter | 0x1822 | PLX Spot-Check (0x2A5E) |

Standard services enable compatibility with existing health apps.

### Data Options

- Push to phone app via BLE
- Store in ESP32 flash (~100 readings)
- MQTT broker for home automation
- CSV over serial for debugging

---

## User Interface

### Display Layout (64x32 OLED)

```
┌────────────────────┐
│ ♥ 72    SpO2  98% │
│ ▁▃▅▇▅▃▁   ████░░░ │
└────────────────────┘
  HR bpm   pleth  signal
           wave   quality
```

### Interaction

- **Single press**: Wake and start reading
- **Long press**: Force BLE pairing mode
- **Auto-off**: Sleep after 30s of no finger detected

---

## Bill of Materials (Prototype)

| Qty | Part | Source | ~Cost |
|-----|------|--------|-------|
| 1 | ESP32-C3 SuperMini | AliExpress | $3 |
| 1 | MAX30102 breakout (GY-MAX30102) | AliExpress | $2 |
| 1 | 0.49" OLED 64x32 I2C | AliExpress | $3 |
| 1 | 100mAh LiPo 401230 | AliExpress | $2 |
| 1 | 6mm tactile button | — | $0.10 |
| — | Wire, 3D printed shell | — | — |

**Prototype total: ~$10-12**

---

## Development Phases

### Phase 1: Breadboard Proof of Concept
- Wire up components on breadboard
- Basic firmware: read sensor, display values
- Validate optical readings with finger pressed on sensor
- Test BLE connection to phone

### Phase 2: Mechanical Prototype
- Design and print clip shell
- Integrate components into clip form factor
- Test comfort, spring tension, sensor alignment
- Iterate on fit and optical coupling

### Phase 3: Firmware Polish
- Implement full state machine
- Add BLE services
- Low power optimization
- OTA update support

### Phase 4: Integration
- Phone app or web dashboard
- MQTT integration for smart home
- Multi-device data aggregation

---

## Use Cases

| Use | Description |
|-----|-------------|
| Sleep apnea screening | Overnight SpO2 logging |
| Altitude/aviation | Hypoxia awareness |
| Respiratory illness | Early warning during COVID/flu |
| Exercise | Training load, recovery |
| Chronic conditions | COPD, heart failure monitoring |

---

## Regulatory Considerations

SpO2 claims trigger FDA/medical device scrutiny. Options:

| Path | Effort | Claims |
|------|--------|--------|
| **Wellness** | None | "Not a medical device", trends only |
| **510(k)** | Significant | Medical SpO2 claims |
| **Research only** | Minimal | Academic/clinical use |

Initial path: wellness/informational, avoid medical claims.

---

## Open Questions

- [ ] Continuous monitoring mode? Strap for longer wear during sleep
- [ ] E-ink display variant for persistent display without power drain
- [ ] Ring form factor variant — smaller, no display, continuous wear
- [ ] Temperature sensor addition (MLX90614 IR thermometer)
- [ ] Integration with [moodring](../moodring/moodring-concept.md) or keep as separate device?

---

## References

- MAX30102 datasheet: https://www.analog.com/media/en/technical-documentation/data-sheets/MAX30102.pdf
- SparkFun MAX3010x library: https://github.com/sparkfun/SparkFun_MAX3010x_Sensor_Library
- ESP32-C3 low power modes: https://docs.espressif.com/projects/esp-idf/en/latest/esp32c3/api-reference/system/sleep_modes.html

---

## Related

- [fingertop-computing](../../../../ideas/concepts/fingertop-computing.md) — Parent concept
- [moodring](../moodring/moodring-concept.md) — Sibling project, potential sensor integration
- [health-hub](../../health-hub/health-hub-concept.md) — Upstream aggregator hub

---

*Concept originated: December 2024*
*Category: Fingertop Computing*

# Mood Ring: A Fingertop Computing Device

## Overview

A modern take on the mood ring - a finger-worn device that senses biometric signals and communicates state through LED patterns. Multiple rings can detect each other and react, enabling social interactions like "chemistry detection" between wearers.

**Category:** Fingertop Computing  
**Status:** Concept  
**Form factor:** Ring (finger-worn)

---

## Category

Part of [fingertop-computing](../../../../ideas/concepts/fingertop-computing.md) - ultra-miniaturized hand-worn devices that sense passively and communicate to more capable devices.

---

## Sensing

| Sensor | Purpose | Component Options |
|--------|---------|-------------------|
| Temperature | Skin temp correlates with stress/arousal | Thermistor, TMP117 (2x2mm) |
| GSR (Galvanic Skin Response) | Moisture/sweat indicates emotional arousal | Two electrodes + analog input |
| Motion | Gesture detection, fidgeting | LIS2DH12, BMA400 (2x2mm) |

GSR is the primary "mood" indicator. Electrode placement and signal filtering will require calibration during prototyping.

---

## Output

8x SMD LEDs (WS2812B-2020 or APA102 2x2mm) arranged around the ring band.

### LED Patterns

| Pattern | Behavior |
|---------|----------|
| Pulse | Synchronized breathing glow |
| Chase | Single LED chases around ring |
| Breathe | Slow intensity fade with size modulation |
| Spark | Random twinkle effect |
| Rainbow | Hue rotation around the ring |

User cycles patterns via capacitive touch on the ring surface.

---

## Ring-to-Ring Interaction

Rings detect nearby paired rings and exchange sensor data wirelessly.

### Detection Methods

| Method | Pros | Cons |
|--------|------|------|
| BLE scan + RSSI | Phone-compatible, standard | Power hungry for continuous scan |
| ESP-NOW | Fast, low latency, peer-to-peer | ESP32 ecosystem only |
| Capacitive coupling | Detects actual touch | Very short range |

### Interaction Modes

| Mode | Trigger | Display |
|------|---------|---------|
| Sync | Heart rate or pattern match | LEDs pulse in unison |
| Spark | Both GSR spike on proximity/touch | Color burst animation |
| Calm | Both show low stress readings | Slow warm glow |
| Proximity | Nearness detected via RSSI | Brightness increases with closeness |
| Pattern sync | Both rings on same LED mode | Visual confirmation indicator |

### "Chemistry Detection"

When two rings detect:
- Elevated GSR on both wearers
- Close proximity (high RSSI or touch)
- Temperature elevation

Result: Synchronized animation indicating mutual arousal/nervousness. Dramatized biofeedback - not medical, but not entirely fake science either.

---

## Hardware Architecture

### Prototype Phase (ESP32)

```
┌─────────────────────────────────────┐
│           ESP32-C3 Mini             │
│  ┌─────┐  ┌─────┐  ┌─────┐         │
│  │ BLE │  │ GPIO│  │ ADC │         │
│  └──┬──┘  └──┬──┘  └──┬──┘         │
└─────┼────────┼───────┼─────────────┘
      │        │       │
      │        │       ├── GSR electrodes
      │        │       └── Thermistor
      │        │
      │        ├── WS2812 data line (8 LEDs)
      │        └── Capacitive touch input
      │
      └── Ring-to-ring comms (ESP-NOW or BLE)
```

**Prototype BOM:**
- ESP32-C3 Super Mini (~13x12mm)
- 8x WS2812B-2020 LEDs
- Thermistor (NTC 10K)
- GSR electrode pads (copper tape or flex PCB traces)
- LiPo cell (30-50mAh) or supercapacitor
- LIS2DH12 accelerometer (optional for v1)

### Production Phase

| Component | Prototype | Production |
|-----------|-----------|------------|
| MCU | ESP32-C3 | nRF52810 or DA14531 |
| Package | Dev module | QFN/WLCSP direct |
| PCB | Rigid breakout | Flex PCB, ring-shaped |
| Power | LiPo + USB charge | Tiny LiPo or supercap + wireless charge |
| Sleep current | ~5μA | ~2μA |

**Production MCU candidates:**
- **nRF52810** - Nordic's smallest BLE, QFN32 (4x4mm), ~2μA sleep
- **DA14531** - Dialog SmartBond TINY, 2.2x1.4mm WLCSP
- **STM32WB15** - if STM32 ecosystem preferred

**Alternative: Passive/semi-passive operation**
- **ams AS39513** - passive RFID with integrated temp sensor
- **ST25DV** + ATtiny - NFC energy harvesting powers brief MCU wake for sensor read

---

## Development Phases

### Phase 1: Breadboard Prototype
- ESP32-C3 devkit
- Sensors on breakouts
- LEDs on strip or breakout
- Prove sensing + LED feedback logic
- Nail GSR calibration and filtering
- Test ring-to-ring protocol

### Phase 2: Miniaturized Prototype
- Custom PCB, still ESP32-C3
- SMD components
- Flex PCB experiments for ring form
- Wearable battery solution

### Phase 3: Production Design
- Port firmware to nRF52 or DA14531
- Power optimization (sleep modes, duty cycling)
- Final mechanical design
- Charging solution (wireless or pogo pins)

---

## Product Angles

| Market | Positioning |
|--------|-------------|
| Couples | "Connection rings" - wedding/anniversary gift |
| Party/social | Icebreaker game, conversation starter |
| Kids | Friendship bracelets evolved |
| Corporate | Team building (eye-roll, but they buy it) |
| Wellness | Stress awareness (less gimmicky angle) |

The cheese factor is a feature for the social/gift markets.

---

## Open Questions

- [ ] Optimal electrode placement for reliable GSR on finger
- [ ] Ring sizing strategy (S/M/L or adjustable band?)
- [ ] Waterproofing requirements and approach
- [ ] Charging UX - wireless pad? case with contacts?
- [ ] Pairing UX - how do two rings "bond"?
- [ ] Mobile app scope - required or optional?
- [ ] Regulatory considerations (FCC/CE for BLE)

---

## Related

- [fingertop-computing](../../../../ideas/concepts/fingertop-computing.md) — Parent concept
- [pulseox](../pulseox/pulseox-concept.md) — Sibling project, potential sensor integration
- [health-hub](../../health-hub/health-hub-concept.md) — Upstream aggregator hub

---

## References

- GSR/EDA sensing: Shimmer GSR+ design, literature on electrodermal activity
- Small BLE implementations: Nordic reference designs
- Flex PCB ring form factors: Oura Ring teardowns
- LED ring projects: Adafruit NeoPixel Ring patterns

---

*Concept originated: December 2024*
*Category: Fingertop Computing*
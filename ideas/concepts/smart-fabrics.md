# Smart Fabrics & E-Textiles

Textiles with embedded sensing, actuation, and communication capabilities. Extends the wearable IoT ecosystem beyond rigid devices into soft, conformable, clothing-integrated form factors.

## Relationship to Ecosystem

```
┌─────────────────────────────────────────────────────────────┐
│                    WEARABLE SENSORS                         │
│                                                             │
│  ┌────────────┐  ┌────────────┐  ┌────────────────────┐    │
│  │ Fingertop  │  │ Smart      │  │ Traditional        │    │
│  │ Devices    │  │ Fabrics    │  │ Wearables          │    │
│  │ (rigid)    │  │ (soft)     │  │ (watch, strap)     │    │
│  └─────┬──────┘  └─────┬──────┘  └─────────┬──────────┘    │
│        │               │                   │                │
│        └───────────────┼───────────────────┘                │
│                        │ BLE                                │
│                        ▼                                    │
│                 ┌──────────────┐                            │
│                 │  Health Hub  │                            │
│                 └──────────────┘                            │
└─────────────────────────────────────────────────────────────┘
```

Smart fabrics complement [fingertop-computing](./fingertop-computing.md) devices — distributed sensing across the body rather than concentrated at fingertips.

---

## Sensing Capabilities

### Textile-Integrated Sensors

| Sensor Type | Method | Applications |
|-------------|--------|--------------|
| **Strain/stretch** | Conductive yarn resistance change | Respiration, posture, joint angle |
| **Pressure** | Piezoresistive fabric layers | Gait analysis, touch input |
| **Temperature** | Thermistor thread, RTD fabric | Skin temp distribution |
| **Moisture** | Impedance between conductive traces | Sweat detection, hydration |
| **ECG** | Conductive fabric electrodes | Heart rate, HRV (chest band) |
| **EMG** | Surface electrodes in garment | Muscle activity, gesture |

### Advantages Over Rigid Sensors

- Larger sensing area (whole torso vs single point)
- More comfortable for extended wear
- Less obtrusive / socially acceptable
- Can capture distributed phenomena (posture, breathing pattern)

### Challenges

- Washability and durability
- Consistent electrical contact with skin
- Motion artifact in biosignals
- Manufacturing complexity
- Power and data routing through fabric

---

## Output/Indicators

### Light

| Technology | Pros | Cons |
|------------|------|------|
| **Fiber optic weave** | Flexible, distributed glow | Requires edge-lit LED source |
| **LED strips sewn in** | Bright, addressable | Rigid segments, visible wiring |
| **Electroluminescent wire** | Thin, flexible | Limited brightness, AC driver needed |
| **Flexible LED matrix** | Full graphics capability | Cost, complexity |
| **Phosphorescent thread** | No power required | Charges slowly, dims over time |

### Haptic

- Vibration motors at key points (shoulder tap, wrist buzz)
- Shape-memory alloy (SMA) for squeeze/pressure
- Pneumatic bladders for larger-area feedback

### Thermal

- Peltier elements for localized heating/cooling
- Resistive heating wire (simpler, heating only)

---

## Materials & Components

### Conductive Materials

| Material | Form | Resistance | Notes |
|----------|------|------------|-------|
| Silver-coated nylon | Thread, yarn | ~1-10 Ω/cm | Solderable, sewable |
| Stainless steel thread | Thread | ~5-50 Ω/cm | Durable, less conductive |
| Conductive fabric (Shieldex) | Woven sheet | ~1 Ω/sq | For electrodes, shielding |
| Carbon-loaded rubber | Sheet, cord | Variable | Stretch sensor |
| Conductive ink | Printed traces | Variable | For flex PCB integration |

### Electronics Integration

| Approach | Description |
|----------|-------------|
| **Sewn modules** | Small rigid PCBs with snap connectors |
| **Flex PCB strips** | Thin flexible circuits along seams |
| **Conductive thread routing** | Power/data through embroidered traces |
| **Removable pod** | Clip-on electronics module, fabric is passive |

---

## Research Areas

### Near-Term Exploration

- [ ] Evaluate conductive thread options (Adafruit, Sparkfun offerings)
- [ ] Prototype stretch sensor using carbon-loaded elastic
- [ ] Test washability of sewn LED strips
- [ ] ECG electrode placement in compression shirt
- [ ] Power routing — battery placement, wire concealment

### Medium-Term Projects

- [ ] Respiration monitoring band (stretch sensor around chest)
- [ ] Posture feedback shirt (strain sensors + haptic feedback)
- [ ] LED-integrated jacket for visibility/signaling
- [ ] Gesture-sensing sleeve (EMG or strain-based)

### Integration Questions

- How do smart fabric sensors feed into [[health-hub]]?
- Can fabric sensors complement [[fingertop-computing]] data?
- Garment as hub vs garment as peripheral?
- Standardized connector for detachable electronics?

---

## Existing Products & References

### Commercial

- **Hexoskin** — Biometric smart shirt (HR, breathing, activity)
- **Athos** — EMG training apparel
- **Owlet** — Smart sock for infant monitoring
- **Levi's Commuter Trucker** — Jacquard touch-sensitive sleeve
- **Nadi X** — Yoga pants with haptic feedback

### Research/Academic

- MIT Media Lab e-textile projects
- Georgia Tech Wearable Motherboard
- ETH Zurich smart textiles research

### Supplier/Components

- Adafruit FLORA ecosystem (sewable Arduino)
- SparkFun LilyPad line
- Shieldex conductive fabrics
- Bekaert conductive fibers
- DuPont Intexar stretchable inks

---

## Potential Projects

| Project | Sensors | Output | Hub Integration |
|---------|---------|--------|-----------------|
| **Breathing band** | Stretch sensor | None (data only) | Respiration rate to hub |
| **Posture shirt** | Multiple strain | Haptic nudge | Posture score, alerts |
| **Safety vest** | Accelerometer | LED strips | Fall detection, visibility |
| **Sleep shirt** | HR, temp, movement | None | Overnight monitoring |
| **Stress sleeve** | GSR, skin temp | LED mood indicator | Complement [[moodring]] |

---

## Open Questions

- [ ] Best approach for prototyping — sewable modules vs custom flex PCB?
- [ ] Minimum viable smart garment to validate sensing quality?
- [ ] Washability testing protocol
- [ ] Power budget for garment-scale sensing
- [ ] Social acceptance — visible tech vs hidden integration?

---

## Related

- [fingertop-computing](./fingertop-computing.md) — Complementary rigid wearable sensing
- [health-hub](../../projects/aiot/health-hub/health-hub-concept.md) — Data aggregation destination
- [moodring](../../projects/aiot/fingertop/moodring/moodring-concept.md) — Potential data fusion (GSR from ring + fabric sensors)
- [pulseox](../../projects/aiot/fingertop/pulseox/pulseox-concept.md) — Complementary vital signs

---

*Concept: Smart Fabrics / E-Textiles*
*Domain: AIoT / Wearables*
*Status: Research*

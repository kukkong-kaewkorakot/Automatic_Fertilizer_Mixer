# Automatic Fertilizer Mixer

> An embedded system that automatically measures, doses, and mixes fertilizer nutrients to a target ratio / EC / pH, replacing error-prone manual mixing.

![Status](https://img.shields.io/badge/status-working%20prototype-yellow)
![Platform](https://img.shields.io/badge/platform-ESP32%20%7C%20Arduino-blue)
![License](https://img.shields.io/badge/license-MIT-green)

<!-- `[Add photo of the assembled prototype here]` -->

---

## Quick Summary for Recruiters

| | |
|---|---|
| **What it is** | A closed-loop nutrient mixing and dosing machine for crops / hydroponics |
| **Problem solved** | Manual mixing is slow, inconsistent, and hard to repeat; wrong concentrations hurt yield or burn plants |
| **My role** | Hardware design / firmware / dashboard |
| **Skills shown** | Embedded C/C++, sensor interfacing, control logic, pump actuation, safety design, IoT communication |
| **Status** | Working prototype |
<!-- | **Key result** | `[Insert metric, e.g. dosing error ±X%, mixing time reduced from A to B]` | -->

---

## Problem & Impact

- Hand-mixing nutrient solutions varies between batches and operators.
- Over- or under-dosing causes nutrient burn, deficiency, and wasted fertilizer.
- Monitoring EC/pH by hand is repetitive and is not logged.

**This project** automates dosing from sensor feedback, keeps a record of every batch, and shuts down safely on faults.

---

## Key Features

- **Automated mixing** to a configurable ratio / target EC / target pH
- **Precise dosing** with peristaltic pumps (calibrated by mL/s)
- **Real-time sensing** of pH, EC, tank level, and flow `
- **Safety cutoffs**: overflow, dry-run, sensor-out-of-range, and timeout protection
- **UI**: LCD + buttons and web dashboard`
- **Logging**: batch recipes and sensor readings cloud`

---

## Tech Stack & Hardware

| Layer | Technology |
|---|---|
| Microcontroller | `ESP8266 / Arduino ` |
| Actuators | Peristaltic pumps, relays / MOSFET drivers, solenoid valves |
| Sensors | pH probe, EC/TDS probe, water-level sensor |
| Firmware | `Arduino framework ` |
| Communication | MQTT / REST API / Wi-Fi |
| Software / UI | LCD menu |
<!-- | Data storage | `[SQLite / InfluxDB / Firebase / SD card]` | -->

---

## How It Works

```
 Sensors (pH, EC, level, flow)
            │
            ▼
   Microcontroller (control logic)
   ├─ read target recipe
   ├─ compute dose per nutrient
   └─ check safety limits
            │
            ▼
   Pumps / valves dose nutrients into mixing tank
            │
            ▼
   Re-measure → adjust (closed loop) until in tolerance
            │
            ▼
   Log batch  +  show status on UI / dashboard
```

`[Add system block diagram / wiring schematic here]`

**Control strategy:** `[e.g. dose in small increments, wait for mixing, re-read EC/pH, repeat. State machine / PID / bang-bang. Edit to match.]`

---

## Current Status & Results

- **Status:** `[Working prototype]`
- **Dosing accuracy:** `[Insert metric]`
- **Time saved per batch:** `[Insert metric]`
- **Testing:** `[Bench-tested with water / tested on N crops or cycles]`

`[Add demo GIF or video link here]`

---

## Getting Started

### 1. Hardware

<!-- - Wire components per `docs/wiring.md` `[or add schematic image]` -->
- Power pumps from a separate supply from the MCU, with a common ground.

| Component |
|---|
| pH sensor | `[GPIO ?]` |
| EC sensor | `[GPIO ?]` |
| Pump A / B / C | `[GPIO ?]` |
| Level sensor | `[GPIO ?]` |

### 2. Firmware

```bash
git clone https://github.com/<your-username>/Automatic_Fertilizer_Mixer.git
cd Automatic_Fertilizer_Mixer

# Example (PlatformIO). Replace with your actual toolchain:
pio run --target upload
```

### 3. Configuration

| Setting | Description |
|---|---|
| `WIFI_SSID` / `WIFI_PASS` | Network credentials |
| `MQTT_BROKER` | Broker address |
| `TARGET_EC`, `TARGET_PH` | Default targets |

> Never commit real credentials.

### 4. Calibration (required before first use)

1. **pH:** calibrate with pH 4.0 / 7.0 buffer solutions.
2. **EC:** calibrate with a known-conductivity solution.
3. **Pumps:** run each pump for a fixed time, measure the volume, and store the mL/s value.

### 5. Usage

1. Fill the water tank and nutrient reservoirs.
2. Select a recipe LCD / dashboard.
3. Start a batch and monitor progress.
4. Review the logged batch data.

---
<!-- 
## Repository Structure

```
Automatic_Fertilizer_Mixer/
├── firmware/      # Microcontroller code
├── software/      # Dashboard / backend  [if any]
├── hardware/      # Schematics, BOM, CAD
├── docs/          # Wiring, calibration, diagrams
└── README.md
``` -->

`[Adjust to your actual layout]`

---

## Future Improvements

- Add automatic temperature compensation for pH/EC readings
<!-- - Remote scheduling and alerts (push / email) for faults and low reservoirs -->
- Data-driven recipe tuning per crop and growth stage

---

## Contact

**`Kukkong Kaewkorakot`** `kukkong102544@gmail.conm`

## License

Released under the MIT License. See `LICENSE`.

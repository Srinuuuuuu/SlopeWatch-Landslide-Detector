# SlopeWatch: Landslide Detector Probe and Lab Dashboard

A soil-inserted **tilt / vibration / moisture probe** built around an **STM32F411CE Black Pill**, two
**MPU6050** IMUs and a **capacitive soil-moisture sensor**, plus a **Python/Tkinter desktop dashboard** that
streams the data live over USB, explains each alert as it happens, and exports CSV.

> ⚠️ **Laboratory / educational prototype only.** The thresholds are not field-calibrated and SlopeWatch must
> not be used to predict real landslides or to make emergency decisions.

<p align="center">
  <img src="images/probe_enclosed_stlink.jpg" height="420" alt="Assembled SlopeWatch probe with ST-Link">
  <img src="images/probe_with_moisture_sensor.jpg" height="420" alt="Probe with moisture sensor mounted on the PVC rod">
  <img src="images/probe_electronics_bay.jpg" height="420" alt="Open electronics bay with Black Pill and MPU6050 wiring">
</p>
<p align="center"><em>Left: the closed probe (3D-printed head on a 32 mm PVC rod) with the ST-Link programmer. Middle: the capacitive moisture sensor on the rod. Right: the open electronics bay.</em></p>

---

## How it works

The probe is pushed into a soil slope (or a lab soil tray). Two MPU6050s are fixed rigidly to the rod.
When the soil creeps, the rod tilts. The firmware measures how far each IMU has rotated from its starting
orientation, watches the accelerometers for sudden knocks or vibration, and reads soil wetness. It combines
the three signals into one alert level and streams everything to the PC as one JSON line every 500 ms.

### System architecture

```mermaid
flowchart LR
    subgraph Probe["🪵 Probe (PVC rod + 3D-printed head)"]
        A["MPU6050 A<br/>I²C 0x68 (AD0 = PA9 LOW)"]
        B["MPU6050 B<br/>I²C 0x69 (AD0 = PA10 HIGH)"]
        S["Capacitive soil<br/>moisture sensor v1.2"]
    end

    subgraph MCU["STM32F411CE Black Pill: firmware/src/main.cpp"]
        I2C["I²C bus<br/>SDA PB7 · SCL PB6 · 50 kHz"]
        ADC["12-bit ADC on PA4<br/>16-sample average"]
        PROC["Tilt · vibration · wetness<br/>+ 60-min history buffer"]
        LOGIC["T / M / V decision logic"]
        TX["JSON telemetry<br/>every 500 ms"]
    end

    subgraph PC["🖥️ Desktop: desktop/dashboard.py"]
        RX["Serial reader thread<br/>(pyserial)"]
        UI["Tkinter dashboard<br/>metrics · charts · Venn · thresholds"]
        CSV[("CSV export")]
    end

    A --> I2C
    B --> I2C
    S -- AOUT --> ADC
    I2C --> PROC
    ADC --> PROC
    PROC --> LOGIC --> TX
    TX -- "USB-C CDC serial · 115200" --> RX --> UI --> CSV
    UI -- "MODE DEMO / MODE RESEARCH<br/>CAL_DRY / CAL_WET / RESET_SOIL" --> MCU
```

### Firmware processing loop

```mermaid
flowchart TD
    BOOT([Power on]) --> INIT["Set AD0 pins → init I²C → scan bus"]
    INIT --> CAL["Calibrate both IMUs<br/>(keep rod still), store reference gravity vector"]
    CAL --> LOOP{{"Main loop"}}

    LOOP -->|every 25 ms| IMU["Read both MPU6050s<br/>tilt = acos(g · g_ref)<br/>low-pass filtered"]
    IMU --> VIB["Vibration = |a − gravity estimate|<br/>(high-pass residual, g)"]
    VIB --> IND["Update T / V indicators"]

    LOOP -->|every 1 s| SOIL["Average 16 ADC reads<br/>map dry→wet to 0–100 %"]
    LOOP -->|every 60 s| HIST["Push filtered tilt into a 61-slot ring buffer<br/>hourly change = |newest − oldest|"]
    LOOP -->|every 500 ms| OUT["Print JSON line, toggle LED"]
    LOOP --> CMD["Handle serial commands<br/>(mode, calibration)"]

    IMU -. "3 failed reads" .-> LOST["MPU LOST → retry every 2 s,<br/>recalibrate, reset history"]
```

### Alert decision logic

The three indicators are **T** (tilt), **M** (wet soil) and **V** (recent vibration). They are checked in priority order:

```mermaid
flowchart TD
    START([Every update]) --> F{"Both IMUs connected<br/>and calibrated?"}
    F -- No --> SF["🔴 SENSOR FAULT"]
    F -- Yes --> R{"Research mode and<br/>under 60 min of history?"}
    R -- Yes --> BL["⚪ COLLECTING BASELINE"]
    R -- No --> H{"High tilt flag?"}
    H -- Yes --> HA["🔴 HIGH ALERT"]
    H -- No --> W{"T and (M or V)?"}
    W -- Yes --> WA["🟠 WARNING"]
    W -- No --> C{"T alone, or M and V?"}
    C -- Yes --> CA["🟡 CAUTION"]
    C -- No --> V{"V only?"}
    V -- Yes --> DI["🔵 DISTURBANCE"]
    V -- No --> M{"M only?"}
    M -- Yes --> WC["🔵 WET CONDITION"]
    M -- No --> SC{"Soil calibrated?"}
    SC -- No --> PD["⚪ PARTIAL DATA"]
    SC -- Yes --> OK["🟢 NORMAL"]
```

---

## Dashboard

<p align="center">
  <img src="images/dashboard_overview.png" width="800" alt="SlopeWatch dashboard: live metrics and charts"><br>
  <em>Live metrics: tilt of each MPU, geometric rod-tip estimate, vibration peak, relative soil wetness, hourly tilt rate, and tilt/vibration history charts.</em>
</p>

<p align="center">
  <img src="images/dashboard_logic.png" width="800" alt="SlopeWatch dashboard: decision diagram, thresholds and calibration"><br>
  <em>A three-signal Venn diagram that highlights the active indicators, the alert rule table, the threshold reference, and sensor detail with soil calibration controls.</em>
</p>

Features:
- Choose the COM port, then connect or disconnect. The serial reader runs on a background thread, so the UI never blocks.
- Switch between **Demo** and **Research** mode while running. The mode is sent to the STM32.
- Capture **DRY** and **WET** reference points for soil calibration with one click each.
- Tilt and vibration charts, with the vibration threshold drawn as a line.
- Read-success and failure counters for each IMU, plus progress of the hourly baseline.
- **Export captured CSV** saves every recorded telemetry row.

---

## Detection modes and thresholds

| Input | Demo mode (lab) | Research mode (long horizon) |
|---|---|---|
| Tilt caution (T) | Tilt ≥ **1.0°**, held for 3 s | Hourly tilt change ≥ **0.03°/h** |
| High tilt | Tilt ≥ **3.0°**, held for 3 s | Hourly tilt change ≥ **0.10°/h** |
| Vibration (V) | Peak ≥ **0.09 g**, remembered for 3 s | Same |
| Soil moisture (M) | Calibrated relative wetness ≥ **70 %** | Same |
| Data needed | Right after startup calibration | 61 one-minute samples (60 min) |
| Purpose | Fast classroom demonstration | Research-inspired, long-term monitoring |

The Research-mode rates (0.03 °/h caution, 0.10 °/h critical) come from a tilt-monitoring field study in the
Darjeeling Himalayas ([Water, 2020](https://www.mdpi.com/2073-4441/12/12/3453)). They are site-specific, not
universal. Research mode compares the filtered tilt at the start and end of a moving 60-minute window. It
does not check that the rate stayed above the threshold for the whole hour. Until the first full hour it
shows **COLLECTING BASELINE**, never "safe".

📄 More detail: [`docs/SlopeWatch_Threshold_Report.pdf`](docs/SlopeWatch_Threshold_Report.pdf)

**Rod-tip displacement** is a geometric estimate, `d = 250 mm × sin(tilt)`, which assumes a fixed pivot.
It is not a measurement of true ground displacement.

---

## Hardware

| Part | Notes |
|---|---|
| STM32F411CE "Black Pill" | Arduino framework via PlatformIO, USB CDC serial |
| 2 × MPU6050 | Same I²C bus, addresses set by the AD0 pins |
| Capacitive soil moisture sensor v1.2 | 3-wire analog (VCC / GND / AOUT) |
| ST-Link V2 | Used for flashing; can be removed afterwards |
| 32 mm PVC pipe + 3D-printed head | The rod is about 250 mm long; the head encloses the electronics |

### Wiring

| Signal | STM32F411CE pin |
|---|---|
| MPU6050 SDA (both) | **PB7** |
| MPU6050 SCL (both) | **PB6** |
| MPU A AD0 | **PA9**, driven LOW → address `0x68` |
| MPU B AD0 | **PA10**, driven HIGH → address `0x69` |
| Moisture sensor AOUT | **PA4** (ADC input) |
| Moisture sensor VCC / GND | 3.3 V / GND |
| Status LED | PC13 (on-board) |
| USB-C | Power + serial to the PC |

> Power the moisture sensor from **3.3 V**, so that AOUT can never exceed the ADC range. Check the pin labels
> on the actual module; never go by wire colour. Before connecting the sensors, check that the 3.3 V rail
> really measures about 3.3 V.

---

## Getting started

### 1. Flash the firmware (PlatformIO)

```bash
cd firmware
pio run -t upload        # uploads via ST-Link (upload_protocol = stlink)
pio device monitor       # optional: view the raw JSON stream (close it before starting the dashboard)
```

Keep the rod **still** during the startup calibration. The board prints `# MONITORING STARTED` when it is ready.

### 2. Run the dashboard (Windows, Python 3.10+)

```bat
cd desktop
py -m pip install -r requirements.txt
py dashboard.py
```

Pick the Black Pill's COM port (check Device Manager), then click **Connect**.

### 3. Calibrate soil moisture

1. Put the probe in a **dry** sample, wait for the reading to settle, then click **Capture DRY**.
2. Put the sensing area (not the electronics) in a **wet** reference, wait, then click **Capture WET**.
3. Once the two readings are at least 100 ADC counts apart, wetness is shown as 0–100 %.
   Calibration is kept in RAM and must be repeated after a reset.

---

## Serial protocol

The firmware sends **one JSON object per line** every 500 ms. Lines that start with `#` are debug messages.

```json
{"t":123.5,"mode":"DEMO","a_ok":true,"b_ok":true,"a_tilt":2.451,"b_tilt":1.950,
 "a_disp":10.68,"b_disp":8.51,"vib_peak":0.0820,"vib_recent":false,
 "soil_raw":1800,"soil_pct":76,"soil_cal":true,"soil_wet":true,
 "rate_a":-1,"rate_b":-1,"rate_ready":false,"baseline_min":2,
 "tilt_flag":true,"high_flag":false,"moist_flag":true,"vib_flag":false,
 "status":"WARNING", ...}
```

Commands the board accepts from the PC (each ends with a newline):

| Command | Effect |
|---|---|
| `MODE DEMO` / `MODE RESEARCH` | Switch the detection mode |
| `CAL_DRY` / `CAL_WET` | Store the current soil reading as the dry or wet end point |
| `RESET_SOIL` | Clear the soil calibration |

---

## Repository structure

```
.
├── firmware/
│   ├── platformio.ini          Black Pill F411CE, Arduino framework, ST-Link upload, USB CDC
│   └── src/main.cpp            Sensor fusion, decision logic, JSON telemetry
├── desktop/
│   ├── dashboard.py            Tkinter live dashboard (pyserial)
│   └── requirements.txt
├── docs/
│   └── SlopeWatch_Threshold_Report.pdf   Demo vs Research thresholds, checked against the code
└── images/                     Prototype photos and dashboard screenshots
```

## Troubleshooting

| Symptom | Check |
|---|---|
| `SENSOR FAULT` | 3.3 V supply, common ground, SDA PB7 / SCL PB6, AD0 on PA9 / PA10 |
| `NOT CALIBRATED` / `PARTIAL DATA` | Capture both DRY and WET; they must be at least 100 counts apart |
| COM port will not open | Close the PlatformIO serial monitor; Bluetooth COM ports are not the board |
| Too many vibration detections | Look at the noise while stationary, then raise `VIB_THRESHOLD_G` in `main.cpp` |
| Research baseline never completes | The link and IMUs must stay up for 60 min; a power loss or IMU reconnect resets the history |

## References

- USGS, [Real-Time Monitoring for Potential Landslides](https://www.usgs.gov/programs/landslide-hazards/science/real-time-monitoring-potential-landslides)
- USGS, [How do we monitor landslides? (FS 2012-3008)](https://pubs.usgs.gov/fs/2012/3008/contents/FS12-3008.pdf)
- Tilt-sensor monitoring in the Darjeeling Himalayas, [*Water* 12(12), 3453 (2020)](https://www.mdpi.com/2073-4441/12/12/3453)
- Inform@Risk Medellín, [*Land* 12(7), 1451 (2023)](https://www.mdpi.com/2073-445X/12/7/1451)

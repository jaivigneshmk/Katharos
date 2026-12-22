# AI-Based Electronic Nose for Gas Leakage Detection and Risk Assessment using ESP32S

An industrial-grade IoT safety dashboard and Edge AI monitoring system for the final-year engineering project: **“AI-Based Electronic Nose for Gas Leakage Detection and Risk Assessment using ESP32S”**.

The system integrates multi-sensor telemetry, on-device TinyML inference (**1D CNN + XGBoost**), ThingSpeak cloud sync, and a complete **Disaster Lifecycle Management Suite** (Before, During, and After Disaster).

---

## 🌟 Key Features

### 1. Live Telemetry & Risk Assessment
- **Centerpiece Circular Risk Gauge**: 0–100 dynamic risk score calculated on the ESP32S with automatic color transitions:
  - `0 – 30`: **Normal** (Safe Ambient Air — Green)
  - `31 – 60`: **Warning** (Moderate Gas Accumulation / Smoke — Yellow)
  - `61 – 100`: **Critical** (Imminent Explosion Hazard — Red)
- **Edge AI Model Attribution**: Real-time breakdown of **1D CNN temporal gradient weight** vs **XGBoost classification weight** with AI confidence score (~12 ms inference latency).
- **Multi-Sensor Cards**: Real-time calibrated PPM & 12-bit ADC raw from **MQ-2**, ambient temperature and relative humidity from **DHT11** with delta trends ($\uparrow \downarrow \rightarrow$) and min/max/avg session stats.
- **Physical Hardware Mirror**: Live visual indicators corresponding to physical ESP32S GPIO pinouts:
  - `GPIO 18`: Green LED (Normal)
  - `GPIO 19`: Yellow LED (Warning)
  - `GPIO 21`: Red LED (Alarm)
  - `GPIO 22`: Industrial PWM Buzzer with Web Audio API sound synthesizer
- **Interactive Charts & Log**: High-precision time-series graphs (1h, 6h, 24h, 7d filters) and safety audit trail with one-click **CSV export**.

---

### 2. Disaster Lifecycle Management Suite

The dashboard incorporates 4 dedicated operational phases:

#### 🛡️ Phase 1: Before Disaster (Mitigation & Inspection)
- **Interactive Preventative Checklist**: Toggleable inspection items (sensor burn-in, gas cylinder soap-bubble leak check, UPS battery backup, ventilation louvers).
- **Compliance Score Gauge**: Visual compliance progress meter.
- **ESP32S Diagnostics Self-Test**: Automated sequential diagnostic tool that cycles through all GPIO pins (LEDs, Buzzer, ADC) to confirm hardware health prior to operation.
- **Sensor Calibration Matrix**: Clean air baseline ($R_0$), transient resistance ratio ($R_s/R_0$), and temperature compensation factor.

#### 🚨 Phase 2: During Disaster (Emergency Response & Actuators)
- **Active Hazard Status Banner**: Real-time Code Red / Code Amber severity indicator.
- **Exposure Duration Stopwatch**: Tracks elapsed seconds of gas presence to assess LEL (Lower Explosive Limit) saturation.
- **Interactive Actuator Overrides**:
  - **Emergency Gas Solenoid Cutoff Valve (GPIO 23)**: Toggle relay to isolate main gas supply.
  - **Industrial Exhaust Extraction Fan (GPIO 25)**: Mechanical draft purge toggle with variable speed control slider.
  - **Facility Emergency Broadcast**: Triggers audio sirens and simulated strobe alarms.
- **Evacuation Protocol Guide**: Standard safety instructions during combustible gas leaks.

#### 📋 Phase 3: After Disaster (Clearance & Forensic Audit)
- **Atmospheric Re-entry Clearance Meter**: Assesses whether residual gas is safely below the human occupancy limit (< 250 PPM).
- **Root-Cause Forensic Studio**: Select identified failure modes (flexible hose degradation, regulator rupture, burner flameout) and input inspector credentials.
- **Official Incident Investigation Report**: One-click generation of printable/downloadable certified clearance reports with unique audit IDs.

#### 🔬 Phase 4: TinyML Model Lab (Interactive AI Simulator)
- Interactive sliders for **MQ-2 Gas PPM**, **Temperature**, and **Humidity**.
- Real-time simulation of 1D CNN waveform feature extraction and XGBoost decision tree branch weights.
- Load realistic presets (Clean Lab Air, Cooking Burner Leak, LPG Cylinder Rupture, High Humidity False Alarm).
- **"Push to Live Dashboard"** button to project simulated inputs directly into the active telemetry stream!

---

## 🎨 Design System & Palette Compliance

Strictly engineered to adhere to the designated color specification:
- **Emerald Ink (`#064E3B`)**: Primary structural borders, headers, and accents.
- **Champagne (`#F8E7C9`)**: Primary contrasting text and light canvas surfaces.
- **Component Geometry**: Clean rectangular edges (`rounded-sm` / `rounded-md`, 4px–6px radius). No pill buttons or excessive rounded corners.
- **Visual Restraint**: Solid backgrounds, 1px structural borders, and restrained shadows without glowing neon or multi-color gradients.
- **Theme Support**: Seamless Dark Mode and Light Mode toggle.

---

## 🔌 Hardware Pinout & Architecture

```
                       +-------------------+
                       |      ESP32S       |
                       |    Dual Core      |
                       +---------+---------+
                                 |
         +-----------------------+-----------------------+
         |                       |                       |
[MQ-2 Gas Sensor]       [DHT11 Temp & Hum]       [Cloud / IoT]
   GPIO 34 (ADC1)           GPIO 4 (Data)         ThingSpeak API
         |                       |                       |
         +-----------------------+-----------------------+
                                 |
                     [Actuators & Indicators]
                     - GPIO 18: Green LED (Normal)
                     - GPIO 19: Yellow LED (Warning)
                     - GPIO 21: Red LED (Alarm)
                     - GPIO 22: Buzzer (PWM)
                     - GPIO 23: Gas Solenoid Relay
                     - GPIO 25: Exhaust Fan (PWM)
```

---

## 🚀 Running the Project

### Prerequisites
- Node.js (v18 or higher recommended; v24 verified)
- npm

### 1. Start the Dashboard (Node.js)
```bash
# Clone or navigate to the project directory
cd "c:\Users\Jai Vignesh\OneDrive\Desktop\Lab"

# Start the Vite development server
npm run dev
```
Open **`http://localhost:5173/`** in your browser.

### 2. Connect Your ThingSpeak Channel
1. In the top-right header of the dashboard, click **"Configure Cloud"**.
2. Enter your numeric **Channel ID** and **Read API Key**.
3. Toggle mode to **LIVE THINGSPEAK** and click **"Test Connection"**.
4. Click **"Save Configuration"**.

### 3. Build for Production
```bash
npm run build
npm run preview
```

---

## 🛠️ Tech Stack
- **Frontend**: React 19, TypeScript, Vite
- **Styling**: Tailwind CSS v4 (Emerald Ink & Champagne palette)
- **Icons**: Lucide React
- **Data Visualization**: Recharts + Precision Custom SVG Gauges
- **Audio Synthesis**: Web Audio API (zero external audio asset dependencies)
- **Cloud Backend**: ThingSpeak REST API
- **Edge AI Architecture**: 1D CNN (Temporal Feature Extractor) + XGBoost (Classifier) on ESP32S

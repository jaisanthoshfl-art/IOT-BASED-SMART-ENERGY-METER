# ⚡ IoT-Based Smart Energy Monitoring, Theft Detection & Overload System

An ESP32-powered IoT smart energy monitoring solution designed to detect electricity theft, prevent overload hazards, and log real-time power metrics to the cloud.

---

## 📌 Features

* **Real-Time Energy Monitoring:** Measures instantaneous RMS voltage ($V_{rms}$), RMS current ($I_{rms}$), real power ($P = V_{rms} \times I_{rms}$), and cumulative energy consumption with `<2%` measurement error.
* **Electricity Theft Detection:** Detects supply-vs-load energy discrepancies exceeding a **5% threshold** or anomalies such as active load drawing current when the meter is bypass-flagged.
* **Automated Overload Protection:** Automatically triggers a relay cutoff when load current exceeds **8A** or active power exceeds **1.5 kW** sustained for **>5 seconds**.
* **Instant Safety Alerts:** Activates a local buzzer/LED alarm, displays system status on an OLED display, and transmits wireless alerts to a cloud dashboard.
* **Fast Response & High Accuracy:** Delivers `<1s` response time with a **95% theft detection rate**.

---

## 🛠️ System Architecture & Hardware Components

| Component | Model / Spec | Function / Pin Connection |
| :--- | :--- | :--- |
| **Microcontroller** | ESP32 DevKit (240MHz, Dual-Core) | Central processing & IoT connectivity |
| **Current Sensor** | SCT-013 (Non-invasive CT) | Connected to **GPIO34** via analog front-end |
| **Voltage Sensor** | ZMPT101B Module | Connected to **GPIO35 / GPIO39** |
| **Display** | 0.96" OLED Display ($I^2C$) | **SDA (GPIO21)**, **SCL (GPIO22)** |
| **Load Disconnect** | 5V Relay Module | Connected to digital output pin for auto-cutoff |
| **Alerts** | Active Buzzer / LED | Local audio/visual alarms |
| **Environment** | DHT11 Sensor *(Optional)* | **GPIO4** for ambient temperature/humidity monitoring |

---

## 🔌 Hardware Circuit & Analog Front-End

The analog front-end converts raw AC signals to safe `0–3.3V` DC ranges for the ESP32 ADC:

* **Current Sensing Circuit:** Uses a `62Ω` burden resistor, coupling capacitors, and low-pass RC filters.
* **Isolation:** Opto-isolation for board safety and transient protection.

---

## ⚙️ Circuit Pinout Reference

```text
               ┌─────────────────────────┐
               │       ESP32 DevKit      │
               ├─────────────────────────┤
SCT-013 (Current) ─┤ GPIO34                  │
ZMPT101B (Voltage)─┤ GPIO35 / GPIO39         │
OLED Display (SDA)─┤ GPIO21                  │
OLED Display (SCL)─┤ GPIO22                  │
DHT11 Sensor      ─┤ GPIO4                   │
Relay Module Control┤ Configured GPIO         │
Buzzer Control     ─┤ Configured GPIO         │
               └─────────────────────────┘
```

---

## 🚀 Software Workflow & Detection Logic

1. **Sampling & Calibration:** High-frequency ADC sampling reads sensor values to compute RMS voltage and current.
2. **Theft Anomaly Evaluation:**

   $$\Delta E = E_{\text{supply}} - E_{\text{load}} > 5\%$$

   *Flags tamper logs if discrepancy exceeds 5% or if current `>0A` with a zero meter reading.*

3. **Overload Trip Rule:**

   $$\text{Trigger Relay IF } (I > 8A \lor P > 1.5kW) \text{ for } t > 5s$$

4. **Cloud Telemetry:** Transmits system metrics and log data to an IoT cloud dashboard over **MQTT / HTTP**.

---

## 📜 Patent Details

* **Patent Application No:** `202641015966 A` (India)
* **Publication Date:** February 20, 2026
* **International Classification:** `G01R 22/06`, `G06Q 50/06`, `G01R 11/24`, `G08B 13/14`, `G01R 22/10`

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

![Smart Home Sense project banner](assets/project-banner.svg)

<div align="center">
  <h1>🏡 Smart Home Sense</h1>
  <p><strong>A NodeMCU ESP8266 smart home automation and environmental monitoring system.</strong></p>
  <p>
    <img src="https://img.shields.io/badge/Platform-ESP8266-222222?style=for-the-badge&logo=espressif&logoColor=white" alt="ESP8266" />
    <img src="https://img.shields.io/badge/Language-Arduino%20C%2B%2B-00979D?style=for-the-badge&logo=arduino&logoColor=white" alt="Arduino C++" />
    <img src="https://img.shields.io/badge/Sensor-DHT11-3B82F6?style=for-the-badge" alt="DHT11" />
  </p>
</div>

---

## About the project

**Smart Home Sense** brings appliance control and room-condition monitoring together in one phone-friendly web dashboard. Powered by a NodeMCU ESP8266, a DHT11 sensor, and a 4-channel relay module, it enables manual appliance control and automatic temperature-based fan control using a threshold configured in the firmware.

## Features and modules

| Module | Purpose |
|---|---|
| Web dashboard | Operate supported appliances from a phone or desktop browser |
| 4-channel relay control | Switch connected appliances such as lamps, fans, or TVs |
| Temperature monitoring | Read live room temperature via a DHT11 sensor |
| Humidity monitoring | Display live ambient humidity on the dashboard |
| Automatic fan mode | Apply temperature-based fan control using a configurable threshold |
| Manual control mode | Direct on/off operation for connected loads |
| Live dashboard updates | Sync sensor readings and relay states in real time |

## Technology stack and hardware

| Component / Technology | Role |
|---|---|
| NodeMCU ESP8266 | Wi-Fi connectivity and main controller |
| DHT11 Sensor | Temperature and humidity readings |
| 4-Channel Relay Module | Switching connected appliances |
| Arduino IDE & Arduino C++ | Firmware development (`ESP8266`, `DHT`, and web server libraries) |
| Web Dashboard (HTML/CSS/JS) | Browser interface for monitoring and control |

## Architecture

```text
Phone / Desktop Browser (Web Dashboard)
                │
                ▼  Wi-Fi (Local Network)
        NodeMCU ESP8266
          ├── DHT11 Sensor ──► Live Temperature & Humidity
          └── 4-Channel Relay Module ──► Connected Appliances (Manual / Auto Fan Mode)
```

## Run locally

### 1. Prepare the hardware

1. Connect the DHT11 sensor and 4-channel relay module inputs to the GPIO pins defined in your sketch.
2. Verify relay-channel mappings and power requirements before powering the circuit.

### 2. Configure Wi-Fi and upload firmware

1. Open the Arduino sketch in **Arduino IDE**, select your ESP8266 board (such as **NodeMCU 1.0**), and install the required DHT and network libraries via **Library Manager**.
2. Enter your Wi-Fi credentials in the configuration section (never commit personal Wi-Fi passwords to a public repository).
3. Upload the sketch and open **Serial Monitor** to read the device's local IP address.

### 3. Access the dashboard

Connect your phone or computer to the same Wi-Fi network, open the reported IP address in a browser, and test sensor readings and each relay channel individually.

## Safety and security

- **Mains electricity can cause serious injury or fire.** Disconnect power before changing wiring.
- Never handle exposed mains wiring while powered; use properly rated relays, enclosures, and fusing.
- Do not connect a load directly to an ESP8266 GPIO pin.
- Keep the control interface on a trusted network and do not expose it publicly without authentication.
- Test relay switching with a low-risk load before connecting real appliances.

## Developer and license

**Developer:** [Yogesh Kumar](https://github.com/1461yogesh)  
**Repository:** [1461yogesh/Smart_Home_Sense](https://github.com/1461yogesh/Smart_Home_Sense)  
**License:** Add a `LICENSE` file if you want to define permissions for reuse and redistribution.

---

<div align="center">
  <strong>Smart Home Sense — Smarter Control, Live Comfort.</strong>
  <p><sub>Built with NodeMCU ESP8266, DHT11, and IoT.</sub></p>
</div>

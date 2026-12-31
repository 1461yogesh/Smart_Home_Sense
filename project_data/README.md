# 🏡 Smart Home Sense

**A smart home automation and environmental monitoring project powered by NodeMCU ESP8266.** Control connected appliances from a phone-friendly web dashboard, monitor temperature and humidity with a DHT11 sensor, and use temperature-based automation for supported devices such as a fan.

<p align="left">
  <img src="https://img.shields.io/badge/Platform-ESP8266-222222?logo=espressif&logoColor=white" alt="Platform: ESP8266" />
  <img src="https://img.shields.io/badge/Language-Arduino%20C%2B%2B-00979D?logo=arduino&logoColor=white" alt="Language: Arduino C++" />
  <img src="https://img.shields.io/badge/Interface-Web%20Dashboard-0A66C2" alt="Interface: Web Dashboard" />
  <img src="https://img.shields.io/badge/Sensor-DHT11-blue" alt="Sensor: DHT11" />
</p>

## ✨ Overview

Smart Home Sense brings appliance control and room-condition monitoring together in one web-based interface. The ESP8266 connects to Wi-Fi and serves the dashboard, while a DHT11 sensor provides temperature and humidity readings. A 4-channel relay module switches the connected loads, and an automatic mode can apply temperature-based fan control according to the threshold configured in the firmware.

> **Note:** The devices and automation available in a particular build depend on its wiring and firmware configuration.

## 🚀 Features

- 📱 **Phone-friendly dashboard** to operate supported appliances from a browser.
- 🔌 **Appliance control** through a 4-channel relay module.
- 🌡️ **Temperature monitoring** using a DHT11 sensor.
- 💧 **Humidity monitoring** displayed on the dashboard.
- 🌬️ **Automatic fan mode** based on a configurable temperature threshold.
- 🖐️ **Manual control mode** for direct appliance operation, where enabled.
- 🔄 **Live dashboard updates** using the real-time communication method configured in the firmware.
- 🧩 **Expandable design** for adding more sensors, schedules, or automation rules.

## 🧰 Hardware

| Component | Purpose |
|---|---|
| NodeMCU ESP8266 | Wi-Fi connectivity and main controller |
| DHT11 sensor | Temperature and humidity readings |
| 4-channel relay module | Switching connected appliances |
| Jumper wires and suitable power supply | Circuit connections and power |
| Supported appliances (for example, a lamp/LED, TV, or fan) | Devices controlled by the system |

Use components with suitable electrical ratings for your specific loads. The table describes the typical project setup; check your actual prototype before wiring.

## 💻 Software and Libraries

- Arduino IDE
- ESP8266 board support package
- DHT sensor library
- Adafruit Unified Sensor library, if required by the installed DHT library version
- Web server / WebSocket libraries used by your firmware, if enabled
- A modern web browser on a phone or computer

Install libraries through **Arduino IDE → Library Manager** and use the versions compatible with your sketch.

## ⚙️ Getting Started

### 1. Prepare the hardware

1. Connect the DHT11 sensor to the ESP8266 using the GPIO pin configured in your sketch.
2. Connect the relay module's control inputs to the GPIO pins defined in the firmware.
3. Connect only compatible loads and verify relay-channel mapping before powering the circuit.
4. Check the sensor, relay, and board power requirements.

**Important:** GPIO assignments can vary by build. Use the pin definitions in your actual firmware rather than assuming a pin mapping from this README.

### 2. Configure Wi-Fi and pins

Open the Arduino sketch and set the Wi-Fi credentials and hardware pin definitions in the appropriate configuration section. Do not commit personal Wi-Fi passwords or other secrets to a public repository. If credentials were committed previously, remove them from the code and rotate them.

### 3. Install dependencies

In Arduino IDE, select the correct ESP8266 board (for example, NodeMCU 1.0, if that matches your board), install the required sensor and network libraries, and select the correct serial port.

### 4. Upload and connect

1. Upload the sketch to the ESP8266.
2. Open Serial Monitor using the baud rate configured in the sketch.
3. Read the local IP address reported by the device, if your firmware prints it.
4. Connect your phone or computer to the same Wi-Fi network and open that IP address in a browser.
5. Test the sensor readings and each relay channel individually before using automation.

The exact sketch filename, library list, serial speed, and dashboard URL depend on the files in your repository.

## 🧠 How It Works

1. The ESP8266 joins the configured Wi-Fi network.
2. The web server provides the control dashboard to a browser.
3. The DHT11 measures temperature and humidity, which the firmware sends to the dashboard.
4. Dashboard commands request appliance state changes through the ESP8266.
5. The relay module switches the connected loads.
6. When automatic mode is enabled, the firmware compares the temperature with its configured threshold and applies the fan-control rule.

## 🛡️ Safety and Security

- **Mains electricity can cause serious injury or fire.** Disconnect power before changing wiring.
- Never handle exposed mains wiring while the circuit is powered. Use properly rated relays, insulation, enclosures, strain relief, and appropriate fusing; seek qualified help for mains-voltage installation.
- Do not connect a load directly to an ESP8266 GPIO pin.
- Keep the control interface on a trusted network. A local web dashboard should not be exposed directly to the public internet without appropriate authentication and security controls.
- Store Wi-Fi credentials outside public source code and never publish private keys or tokens.
- Test relay behavior with a low-risk load before connecting real appliances.

## 🧪 Testing Checklist

- [ ] ESP8266 connects to the intended Wi-Fi network.
- [ ] Dashboard loads from a phone and desktop browser.
- [ ] Temperature and humidity readings update correctly.
- [ ] Every relay channel controls the intended output.
- [ ] Manual mode behaves as expected.
- [ ] Automatic fan mode follows the configured threshold.
- [ ] Wi-Fi loss and sensor-read errors are handled safely.
- [ ] No private credentials are present in the public repository.

## 🔮 Possible Improvements

- Add authentication for dashboard access.
- Add appliance schedules and timers.
- Save energy-use or sensor history for later analysis.
- Add alerts when temperature crosses a chosen limit.
- Improve error reporting and reconnect behavior.
- Add a circuit diagram, dashboard screenshots, and a short demo video to the repository.

## 📸 Project Media

Add your own project photos or screenshots here after uploading them to the repository. For example:

```markdown
![Smart Home Sense dashboard](docs/dashboard.png)
![Hardware setup](docs/hardware-setup.jpg)
```

## 👨‍💻 Author

**Yogesh Kumar**  
GitHub: [@1461yogesh](https://github.com/1461yogesh)

## 📄 License

Choose and add a `LICENSE` file if you want others to reuse, modify, or distribute this project. Until a license is added, don't assume that reuse is automatically permitted.

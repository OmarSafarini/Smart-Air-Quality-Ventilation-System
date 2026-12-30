# Smart Air Quality & Ventilation System (IoT)

An end-to-end simulated IoT indoor environmental monitoring and remote-control system built using two separate ESP32 boards in **Wokwi**, **Wi-Fi**, **MQTT (EMQX Public Broker)**, **Node-RED**, and **MySQL**.

The system collects real-time temperature, humidity, motion, gas-level, and light-level readings, displays them on a live Node-RED dashboard with timeout-based failure detection, logs historical data into MySQL, and enables remote ON/OFF control of five simulated outputs (LEDs).

---

## 👥 Team Members

* **Omar Safarini** (ID: `12323406`) — *System Architecture, Node-RED Flows & Dashboard, Actuator ESP32 Firmware, Hardware Connections, Documentation*
* **Mohammad Idreekh** (ID: `12326324`) — *Sensor ESP32 Firmware, EMQX Broker & MQTT Integration, MySQL Database Setup & Integration, Presentation*

---

## 🔗 Live Wokwi Simulations

* **Sensor ESP32 Simulation:** [Open in Wokwi](https://wokwi.com/projects/482587167681206273)
* **Actuator ESP32 Simulation:** [Open in Wokwi](https://wokwi.com/projects/484217736085174273)

---

## ✨ Key Features

* **Dual-ESP32 Architecture:** Separates sensing (`Sensor ESP32`) from remote output control (`Actuator ESP32`).
* **Real-Time Environmental Monitoring:** Publishes temperature, humidity, motion, raw gas level, and light level every ~2 seconds.
* **Remote Output Control:** ON/OFF toggles on the Node-RED Dashboard control five LEDs representing room actuators.
* **Retained State Synchronization:** The Actuator ESP32 publishes its initial LED states as retained MQTT messages upon connecting so the dashboard stays in sync.
* **Failure Detection:** A 10-second timeout trigger in Node-RED marks a sensor stream as `OFFLINE` (red indicator) if messages stop arriving, and automatically returns to `ONLINE` (green indicator) upon recovery.
* **Persistent Storage:** Sensor readings are validated and stored in five dedicated tables inside a MySQL database (`iot_db`).

> **Scope Note:** The gas sensor provides raw analog ADC readings (`0–4095`) and LEDs act as simulated output indicators. This project is a simulation and does not represent calibrated safety equipment or physical HVAC hardware.

---

## 🏗️ System Architecture

The system follows a 5-layer horizontal IoT architecture:

1. **Perception / Physical Layer:** DHT22, PIR motion sensor, gas sensor, LDR, and five simulated LED outputs.
2. **Transport Layer:** Wi-Fi (`Wokwi-GUEST`) and MQTT over TCP (port `1883`).
3. **Device / Processing Layer:** Sensor ESP32 acquires and publishes telemetry; Actuator ESP32 subscribes to commands and drives GPIO outputs.
4. **Processing / Application Layer:** EMQX Public Broker routes messages; Node-RED validates data, updates the dashboard, monitors timeouts, and writes to MySQL.
5. **Business / Evaluation Layer:** Historical review and future analysis based on stored MySQL records.

### Data Flows
* **Sensor Telemetry:** `Sensors → Sensor ESP32 → Wi-Fi → EMQX → Node-RED → Dashboard & MySQL`
* **Remote Control:** `Dashboard → Node-RED → EMQX → Actuator ESP32 → LED Outputs`
* **State Feedback:** `Actuator ESP32 → EMQX → Node-RED → Dashboard`

---

## 🔌 Hardware & Pinout

### Sensor ESP32
| Component | ESP32 GPIO | Purpose |
| :--- | :---: | :--- |
| **DHT22** | `GPIO 15` | Measures temperature (°C) and relative humidity (%) |
| **PIR Motion Sensor** | `GPIO 13` | Detects motion (`0` = no motion, `1` = motion detected) |
| **Gas Sensor** | `GPIO 34` | Raw analog gas-level reading (`0–4095` ADC) |
| **LDR (Light Sensor)** | `GPIO 35` | Ambient light-level reading (`0–4095` ADC) |

### Actuator ESP32 (`ESP32-ACTUATORS-01`)
| Output LED | ESP32 GPIO | Simulated Function |
| :--- | :---: | :--- |
| **Light LED** | `GPIO 25` | Controllable lighting output |
| **Humidity LED** | `GPIO 26` | Humidity-related ventilation output |
| **Motion LED** | `GPIO 27` | Motion-related output |
| **Temperature LED** | `GPIO 32` | Temperature-related cooling/heating output |
| **Gas LED** | `GPIO 33` | Gas-related exhaust/ventilation output |

---

## 📡 MQTT Configuration & Topics

* **Broker:** `broker.emqx.io`
* **Port:** `1883` (TCP, no TLS/auth in simulation)
* **Protocol:** MQTT 3.1.1
* **Wi-Fi Network:** `Wokwi-GUEST` (no password)
* **Base Topic:** `university/iot-team-07/esp32-room-1`

| Stream / Output | Sensor Publish Topic | Command Topic (Sub) | State Topic (Pub, Retained) |
| :--- | :--- | :--- | :--- |
| **Temperature** | `.../temperature` | `.../temperature/command` | `.../temperature/state` |
| **Humidity** | `.../humidity` | `.../humidity/command` | `.../humidity/state` |
| **Motion** | `.../motion` | `.../motion/command` | `.../motion/state` |
| **Gas Level** | `.../gas_level` | `.../gas/command` | `.../gas/state` |
| **Light Level** | `.../light_level` | `.../light/command` | `.../light/state` |

---

## 🗄️ Database Setup (MySQL)

1. Ensure **MySQL Server 8.0** is running locally (`127.0.0.1:3306`).
2. Run the SQL script from `database.txt` (shown below) in MySQL Workbench or the MySQL CLI to create the `iot_db` database and its five tables:

```sql
CREATE DATABASE IF NOT EXISTS iot_db;
USE iot_db;

CREATE TABLE temperature_readings (
    id INT AUTO_INCREMENT PRIMARY KEY,
    device_id VARCHAR(100) NOT NULL,
    temperature FLOAT NOT NULL,
    recorded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE humidity_readings (
    id INT AUTO_INCREMENT PRIMARY KEY,
    device_id VARCHAR(100) NOT NULL,
    humidity FLOAT NOT NULL,
    recorded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE motion_readings (
    id INT AUTO_INCREMENT PRIMARY KEY,
    device_id VARCHAR(100) NOT NULL,
    motion INT NOT NULL,
    recorded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE gas_readings (
    id INT AUTO_INCREMENT PRIMARY KEY,
    device_id VARCHAR(100) NOT NULL,
    gas_level INT NOT NULL,
    recorded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE light_readings (
    id INT AUTO_INCREMENT PRIMARY KEY,
    device_id VARCHAR(100) NOT NULL,
    light_level INT NOT NULL,
    recorded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## 🚀 Getting Started

### 1. Set Up Node-RED
1. Install Node-RED and the required palettes:
   * `node-red-node-mysql` (v3.0.3)
   * `@flowfuse/node-red-dashboard` (v1.39.0)
2. Open Node-RED, go to **Menu → Import**, and import `node_red_flow.json`.
3. Update the MySQL database config nodes in Node-RED with your local MySQL credentials if needed.
4. Click **Deploy**.
5. Open the dashboard at: `http://localhost:1880/dashboard/admin_dashborad`

### 2. Run the Wokwi Simulations
1. Open both Wokwi project links listed at the top of this README (or paste `sensor_esp32.txt` and `actuator_esp32.txt` into your own Wokwi ESP32 projects with the libraries `WiFi.h`, `PubSubClient.h`, and `DHT.h`).
2. Start both simulations simultaneously.
3. Monitor the Serial Monitors to confirm Wi-Fi connection, MQTT publishing, and command reception.

---

## 📂 Project Files

| File | Description |
| :--- | :--- |
| `sensor_esp32.txt` | Arduino/C++ firmware for the Sensor ESP32 |
| `actuator_esp32.txt` | Arduino/C++ firmware for the Actuator ESP32 |
| `database.txt` | MySQL schema creation script for `iot_db` |
| `node_red_flow.json` | Exported Node-RED flow and FlowFuse Dashboard configuration |
| `project_links.txt` | Direct URLs to both Wokwi simulations |
| `Smart Air Quality & Ventilation System - Final Report.pdf` | Full implementation, verification, and testing report |

---

## 🔮 Future Improvements

* Replace simulated LEDs with physical relays, fans, and safe driver circuits.
* Migrate from the public EMQX broker to a private, authenticated MQTT broker with TLS encryption.
* Calibrate the gas sensor against reference instruments for accurate air quality metrics.
* Add historical trend charts, threshold alerts, and scheduled reports to the dashboard.
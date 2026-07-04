# 📡 Ultrasonic Sensor Cloud Monitoring using ESP32

An ESP32-based Cloud-Connected Security Node that measures distance using the HC-SR04 Ultrasonic Sensor and publishes real-time data to Adafruit IO via MQTT. This project demonstrates IoT communication, cloud telemetry, and distance-based monitoring for security and automation applications.

---

## 📌 Project Overview

This project uses an **ESP32** microcontroller to interface with an **HC-SR04 Ultrasonic Sensor** for continuous distance measurement. The measured distance is transmitted to **Adafruit IO Cloud** using the **MQTT protocol**, enabling real-time monitoring from anywhere.

### Applications
- Smart Door Monitoring
- Security Systems
- Parking Assistance
- Object Detection
- Industrial Automation
- Smart Home Applications

---

## 🚀 Features

- Real-time Distance Measurement
- Cloud Data Upload using MQTT
- Live Monitoring on Adafruit IO Dashboard
- Fast and Reliable ESP32 Processing
- Wi-Fi Connectivity
- Continuous Data Transmission
- Low Power IoT Solution

---

## 🛠️ Hardware Requirements

| Component | Quantity |
|-----------|----------|
| ESP32 Development Board | 1 |
| HC-SR04 Ultrasonic Sensor | 1 |
| Breadboard | 1 |
| Jumper Wires | As Required |
| USB Cable | 1 |

---

## 💻 Software Requirements

- Arduino IDE
- ESP32 Board Package
- PubSubClient Library
- WiFi Library
- Adafruit IO Account

---

## 🔌 Circuit Connections

| HC-SR04 Pin | ESP32 Pin |
|--------------|-----------|
| VCC | 5V |
| GND | GND |
| TRIG | GPIO 5 |
| ECHO | GPIO 18 *(Use a Voltage Divider)* |

> **Note:** The HC-SR04 Echo pin outputs **5V**, while ESP32 GPIO pins are **3.3V tolerant**. Use a voltage divider or logic level converter to protect the ESP32.

---

## 📡 Working Principle

1. ESP32 sends a trigger pulse to the HC-SR04.
2. The sensor emits ultrasonic waves.
3. Waves reflect from the nearest object.
4. The echo pulse duration is measured.
5. ESP32 calculates the distance.
6. Distance data is sent to Adafruit IO using MQTT.
7. The cloud dashboard displays live readings.

---

## 📊 MQTT Data Flow

```text
HC-SR04
    │
    ▼
ESP32
    │
 Wi-Fi
    │
 MQTT
    │
    ▼
Adafruit IO Cloud
    │
    ▼
Dashboard / Mobile / PC
```

---

## 📸 Project Images

### Circuit Diagram

<img width="907" height="585" alt="Circuit Diagram" src="https://github.com/user-attachments/assets/3eeb868c-88c2-4de0-ac2a-9c7fdd54144e" />

### Adafruit IO Dashboard

<img width="942" height="862" alt="Dashboard" src="https://github.com/user-attachments/assets/a081afdb-6ebf-44b9-9f0d-c4d74b17490e" />

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/ultrasonic_sensor.git
```

### 2. Open the project in Arduino IDE.

### 3. Install the required libraries

- PubSubClient
- WiFi
- Adafruit MQTT Library (if used)

### 4. Update your credentials

```cpp
const char* WIFI_SSID = "Your_WiFi_Name";
const char* WIFI_PASS = "Your_WiFi_Password";

#define AIO_USERNAME "Your_Username"
#define AIO_KEY "Your_Adafruit_IO_Key"
```

### 5. Select the ESP32 board.

### 6. Upload the code.

### 7. Open the Serial Monitor.

### 8. Monitor live distance data on the Adafruit IO Dashboard.

---

## 📈 Applications

- Smart Parking Systems
- Intruder Detection
- Automatic Gate Control
- Smart Dustbin Monitoring
- Water Level Monitoring
- Warehouse Automation
- Object Detection Systems

---

## 🔮 Future Improvements

- Buzzer Alarm
- Telegram Notifications
- Email Alerts
- OLED Display
- Mobile App Integration
- Multiple Ultrasonic Sensors
- Firebase Integration
- Data Logging
- AI-Based Object Detection

---

## 🧑‍💻 Author

**Harshini Muppidi**

Electronics and Communication Engineering (ECE)

**Interests:** Embedded Systems • IoT • ESP32 • MQTT • Cloud Computing

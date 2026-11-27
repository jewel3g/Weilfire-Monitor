# Weilfire-Monitor 🔥

**Real-Time Wildfire Detection and Emergency Notification System**  

Weilfire-Monitor is an IoT-based project designed to detect, track, and notify about wildfires in real-time. By leveraging IoT sensors, cloud technologies, and citizen contributions, the system enables early detection, timely response, and forest protection.

---

## 🌟 Features

- **Real-Time Wildfire Detection**: IoT sensors detect fire, smoke, and temperature anomalies.  
- **Crowdsourced Reporting**: Citizens can report wildfires using mobile or web interfaces.  
- **Verification System**: Combines sensor data, human verification, and satellite confirmation.  
- **Emergency Notifications**: Alerts communities at risk instantly.  
- **Data Visualization**: Web dashboard for real-time tracking and maps.  
- **Multi-Communication Channels**: SMS, push notifications, and emails.  
- **Low-Cost and Scalable**: Easily deployable over large areas.  
- **Educational Features**: Engages users to learn and contribute.

---

## 🛠️ Technologies Used

- **Microcontrollers**: Arduino Uno, ESP8266, ESP32  
- **Sensors**: Flame, smoke, temperature, and humidity sensors  
- **Connectivity**: Wi-Fi (ESP8266/ESP32)  
- **Cloud**: Firebase for real-time database and notifications  
- **Programming Language**: C++ (Arduino IDE)  
- **Web Interface**: HTML, CSS, JavaScript for visualization

---

## 📦 Required Components

- Arduino Uno / ESP8266 / ESP32  
- Flame sensor module  
- Smoke sensor module  
- Temperature & humidity sensor (e.g., DHT11)  
- Wi-Fi module (if not integrated)  
- Power supply (Battery or USB)  
- Jumper wires, breadboard, and resistors  

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/jewel3g/Weilfire-Monitor.git


 Weilfire-Monitor 🔥

**Real-Time Wildfire Detection and Emergency Notification System**

Weilfire-Monitor is an IoT-based project designed to detect, track, and notify about wildfires in real-time. By leveraging IoT sensors, cloud technologies, and citizen contributions, the system enables early detection, timely response, and forest protection.

---

## 🚀 Getting Started

### 2. Install Dependencies

- **Arduino IDE**  
- **Firebase Arduino library**  
- **ESP8266/ESP32 board support**

### 3. Configure Firebase

1. Go to [Firebase Console](https://console.firebase.google.com/).  
2. Create a new project.  
3. Add a web app and enable **Realtime Database**.  
4. Copy your `FIREBASE_HOST` and `FIREBASE_AUTH` credentials.  

### 4. Upload Code to Microcontroller

- Open the main `.ino` file in Arduino IDE.  
- Replace Wi-Fi and Firebase credentials.  
- Upload to your board.  

### 5. Monitor Data

- Open **Serial Monitor** to check sensor readings.  
- Use **Firebase Console** to visualize real-time data.

---

## 📈 Data Visualization

- Firebase Realtime Database dashboard  
- Custom web interface for maps and tracking  
- Optional: Google Data Studio for advanced analytics  

---

## 🎥 Project Demonstration

Watch the Weilfire-Monitor in action:  

[![Weilfire-Monitor Demonstration](https://img.youtube.com/vi/QebuqNf0v9s/0.jpg)](https://www.youtube.com/watch?v=QebuqNf0v9s)  

Or click [here](https://www.youtube.com/watch?v=QebuqNf0v9s) to view the full video.

---

## 🤝 Contributing

We welcome contributions to enhance Weilfire-Monitor!  

1. Fork the repository  
2. Clone it locally  
3. Create a new branch:  
   ```bash
   git checkout -b feature/your-feature

## Engineering context and validation

IoT sensing and notification research. Validate sensor calibration, false alarms and network outages; this prototype is not a certified emergency warning system.

This repository is part of the [electronics and embedded systems portfolio](https://jewel3g.github.io). Review source files and hardware documentation for implementation details. Production readiness and compliance are not independently verified.

## Proposed monitoring-system verification

Define sensor calibration, acquisition interval, timestamp quality and threshold configuration. Evaluate false alarms and missed detections with controlled reference data, sensor disconnection and communication failure. This research prototype must not be relied on as a certified fire detection or life-safety system.

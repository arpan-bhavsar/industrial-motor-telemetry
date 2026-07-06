# Industrial Motor Vibration Monitoring System 🚀 [In Progress]

A real-time IoT and full-stack solution designed to monitor industrial motor health, track multi-axis vibration metrics, and predict potential equipment failures before they occur. 

> ⚠️ **Project Status:** Active Development. Core data pipelines and backend architecture are fully functional; frontend visualization and predictive analytics modules are currently being integrated.

---

## 🛠️ Tech Stack & Architecture
- **IoT & Hardware:** NodeMCU ESP8266, MPU6050 Accelerometer/Gyroscope
- **Backend:** Node.js, Express.js
- **Database:** MongoDB (Time-Series collections optimized for high-frequency sensor logs)
- **Real-Time Data:** WebSockets (Socket.io) for live telemetry streaming

---

## ✨ Features Implemented So Far
- [x] **Firmware & Data Ingestion:** Configured NodeMCU to sample 3-axis accelerometer data from the MPU6050 sensor via I2C protocol.
- [x] **Real-Time Pipeline:** Established a low-latency WebSockets connection to stream raw vibration arrays ($A_x, A_y, A_z$) to the Node.js backend.
- [x] **Database Optimization:** Structured MongoDB schemas specifically for time-series data to efficiently index and store rapid sensor payloads without performance degradation.
- [x] **RESTful API Endpoints:** Developed robust backend routes for system health status, historical log retrieval, and threshold alerts.

---

## 🚧 Current Phase & Next Steps
- [ ] **MERN Dashboard Integration:** Building the React.js dashboard to display live line graphs of vibration frequencies using Chart.js/Recharts.
- [ ] **Anomaly Detection Thresholds:** Implementing backend logic to calculate Root Mean Square (RMS) acceleration values and trigger immediate alerts if vibration crosses safe operating limits.
- [ ] **Analytics Overview:** Creating an administrative panel to track historical degradation trends across multiple registered motors.

---

## 🚀 How to Run the Backend Local Environment
*(Provide 2-3 quick lines on cloning the repo, running npm install, and spinning up the server).*

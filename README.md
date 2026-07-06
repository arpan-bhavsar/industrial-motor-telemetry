# IoT Industrial Motor Vibration Monitor 🚀

A real-time industrial telemetry dashboard built to monitor motor health, track multi-axis vibration metrics, and forecast equipment degradation. 

🔗 **Live Demo:** [[View Deployed Frontend on Vercel](YOUR_VERCEL_LINK_HERE)](https://frontend-orcin-beta-75.vercel.app/)

> 💡 **Project Architecture Strategy:** Developed using a **Frontend-First approach**. The UI dashboard, authentication flows, and state management are fully completed and deployed. The system currently utilizes optimized mock data models to simulate live sensor telemetry while the Node.js backend and ESP8266 hardware integration are in active development.

---

## 🛠️ Tech Stack & Architecture
- **Frontend:** React.js, Context API / Redux, [Mention your CSS framework, e.g., Tailwind or Bootstrap]
- **Deployment:** Vercel (CI/CD pipeline integrated)
- **Planned Backend:** Node.js, Express.js, WebSockets (Socket.io)
- **Planned Database & Hardware:** MongoDB (Time-Series collections), NodeMCU ESP8266, MPU6050 Accelerometer

---

## ✨ Features Implemented (Live on Vercel)
- [x] **Interactive Telemetry Dashboard:** Designed comprehensive UI grids showcasing real-time line charts for 3-axis velocity data ($A_x, A_y, A_z$) and motor temperature logs.
- [x] **Authentication Gateway:** Fully built and validated Login/Signup routes with protected dashboard access.
- [x] **Responsive Landing Page:** Created a clean, industrial-focused product landing page highlighting system capabilities.
- [x] **Production Deployment:** Configured automated build pipelines for seamless hosting on Vercel.

---

## 🚧 Upcoming Integration Pipeline
- [ ] **Node.js Rest API & WebSockets:** Replacing the temporary frontend mock states with active Socket.io listeners hooked to an Express backend.
- [ ] **Hardware Ingestion Layer:** Flashing the ESP8266 microcontroller to broadcast MPU6050 sensor arrays over WebSockets to the server.
- [ ] **Automated Alert System:** Integrating thresholds to instantly flag abnormal root-mean-square (RMS) vibration values.

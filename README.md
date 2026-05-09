# 🌌 Neural Attendance: Biometric Oversight System

![Version](https://img.shields.io/badge/version-2.1.0-blueviolet?style=for-the-badge)
![License](https://img.shields.io/badge/license-ISC-green?style=for-the-badge)
![Stability](https://img.shields.io/badge/stability-production--ready-blue?style=for-the-badge)

A high-performance, cinematic attendance ecosystem leveraging **Deep Neural Networks** for real-time biometric verification. This system integrates a MERN-stack administrative core with a Python-powered AI inference engine to deliver a seamless, high-fidelity oversight experience.

---

## ✨ Features at a Glance

### 🖥️ Admin Prime Terminal
- **Analytical Core**: Real-time aggregate visualization of attendance trends using high-fidelity Recharts.
- **Neural Node Management**: Link and monitor multiple remote camera nodes (DroidCam/IP) for wide-area oversight.
- **Biometric Audit Suite**: Deep-dive into individual student records with neural confidence metrics and temporal maps.
- **System Intelligence**: Bulk import student directories and export multi-sheet Excel audit reports.

### 👤 Student Command Center
- **Temporal Ledger**: A cinematic, glassmorphic calendar visualizing personal attendance signatures.
- **Biometric Registration**: High-speed identity enrollment in the neural database.
- **Neural Diagnostic Terminal**: Detailed breakdown of verification stability and temporal stamps for every record.

---

## 🛠️ Technological Architecture

### The Neural Stack
| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, Vite, Recharts, TailwindCSS, Glassmorphism UI |
| **Administrative API** | Node.js, Express, Mongoose, JWT, Node-Cron |
| **AI Inference Engine** | Python 3.10+, Flask, YOLOv8n-face, FaceNet (InceptionResnetV1) |
| **Data Persistence** | MongoDB (Atlas / Local) |
| **Biometric Ops** | OpenCV, PyTorch, PIL, Cosine Similarity |

---

## 📐 System Workflow

```mermaid
graph TD
    subgraph "Hardware Layer"
        WC[Local Webcam]
        RN[Remote Neural Nodes]
    end

    subgraph "AI Inference Engine (Flask)"
        DET[YOLOv8 Face Detection]
        EXT[FaceNet Embedding Extraction]
        DET --> EXT
    end

    subgraph "Administrative Backend (Node.js)"
        AUTH[JWT Authentication]
        LOGS[Attendance Ledger]
        SCH[Auto-Mark Scheduler]
    end

    subgraph "Frontend Dashboard (React)"
        ADM[Admin Terminal]
        STU[Student Portal]
    end

    WC & RN --> DET
    EXT --> LOGS
    LOGS --> ADM & STU
    AUTH --> ADM & STU
```

---

## 📸 Interface Preview

> [!NOTE]
> The system utilizes a **Stealth Black** aesthetic with high-end glassmorphism and deep-space gradients.

### 🧬 Cinematic Temporal Ledger
The student history view features a glowing temporal map with neural stability diagnostics.

### 🛰️ Attendance Terminal
Administrators can toggle between the **Master Webcam** and distributed **Neural Nodes** for multi-angle attendance capturing.

---

## 🚀 Rapid Deployment

### 1. Clone the Neural Core
```bash
git clone https://github.com/yourusername/neural-attendance.git
cd neural-attendance
```

### 2. Configure Environment
Create `.env` files in `attendance_backend/`, `attendance_frontend/`, and `AI_Engine/` as specified in the [Deployment Guide](DEPLOYMENT.md).

### 3. Initialize Services
```bash
# Install root dependencies
npm install

# Start all systems concurrently
npm start
```

---

## 🏥 Health & Monitoring
The system exposes specialized endpoints for real-time health audits:
- `GET /health` (Backend)
- `GET /health` (AI Engine)

---

## 🛡️ Security & Integrity
- **Neural Signatures**: Identity is stored as 512-dimensional vector embeddings, not raw images.
- **JWT Guard**: All administrative protocols are protected by high-entropy JSON Web Tokens.
- **Immutable Ledger**: Attendance records are synchronized with temporal stamps to prevent audit tampering.

---

## 👨‍💻 Developer
Developed with ❤️ by the **Neural Attendance Team**.

*"Securing the future of institutional oversight through neural intelligence."*

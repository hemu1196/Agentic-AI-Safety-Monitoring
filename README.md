# 🛡️ Agentic AI Safety Monitoring with Construction Risk Analytics

> **An Autonomous 4-Tier Construction Intelligence Hub bridging Computer Vision, Agentic Decision Engines, Unreal Engine 5.3+ 3D Digital Twins, React 19 Command Center, and FastAPI Microservices.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Infosys Springboard 7.0](https://img.shields.io/badge/Infosys_Springboard-Internship_7.0-blue?style=flat&logo=infosys)](https://springboard.infosys.com/)
[![React 19](https://img.shields.io/badge/React-19.2-61dafb?style=flat&logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-3178c6?style=flat&logo=typescript)](https://www.typescriptlang.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.110+-009688?style=flat&logo=fastapi)](https://fastapi.tiangolo.com/)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776ab?style=flat&logo=python)](https://www.python.org/)
[![Unreal Engine 5.3+](https://img.shields.io/badge/Unreal_Engine-5.3+-0e1128?style=flat&logo=unrealengine)](https://www.unrealengine.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-38b2ac?style=flat&logo=tailwind-css)](https://tailwindcss.com/)
[![Vite](https://img.shields.io/badge/Vite-8.2-646cff?style=flat&logo=vite)](https://vitejs.dev/)

---

## 📌 Executive Summary

Modern construction sites are high-velocity, high-risk environments where manual safety inspections are intermittent, error-prone, and reactive. **Agentic AI Safety Monitoring** is an enterprise-grade cyber-physical safety platform designed to eliminate occupational hazards, automate OSHA/regulatory compliance, and provide real-time situational awareness.

Developed during the **Infosys Springboard Virtual Internship 7.0 (AI & Software Engineering Track)** by **Pinjala Hema Chandra** (Team Lead & Full-Stack AI Engineer), this system unifies:
1. **Automated Entry Gate Clearance**: Physical barrier arm integration enforcing hardhat and high-visibility vest compliance before granting site access.
2. **60 FPS 3D Digital Twin**: Unreal Engine 5.3+ virtual twin with live telemetry sync, CCTV camera surveillance, and autonomous inspection drone feeds.
3. **Multi-Factor Risk Analytics**: Dynamic risk indexing (0–100 scale) for proactive hazard mitigation and insurance liability underwriting.
4. **Closed-Loop Action Workflows**: Agentic safety routing automating the lifecycle: `OPEN` $\rightarrow$ `IN PROGRESS` $\rightarrow$ `RESOLVED` $\rightarrow$ `VERIFIED`.

---

## 🏛️ System Architecture

The platform operates on a decoupled, microservices-driven 4-tier architecture designed for edge deployment and cloud scalability:

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                        UNREAL ENGINE 5.3+ C++ 3D DIGITAL TWIN                          │
│   (7 Hazard Zones, 43 Simulated Workers, Autonomous Drone [DRONE-01], 5 CCTV Feeds)   │
└───────────────────────────────────────────┬────────────────────────────────────────────┘
                                            │ REST / WebSocket Telemetry (Port 8000)
┌───────────────────────────────────────────▼────────────────────────────────────────────┐
│                       FASTAPI PYTHON BACKEND & AGENTIC AI                              │
│   (SQLAlchemy 2.0 ORM, JWT Auth, Pydantic v2, PostgreSQL/SQLite, OpenCV Decision Core) │
└─────────────────────┬──────────────────────────────────────────┬───────────────────────┘
                      │                                          │
┌─────────────────────▼────────────────────┐      ┌──────────────▼───────────────────────┐
│     REACT 19 + TYPESCRIPT COMMAND PORTAL │      │     STREAMLIT EXECUTIVE ANALYTICS    │
│  (Vite, Tailwind CSS, 26 Role Modules)   │      │  (3D WebGL, 14 ML Modules, EDA Hub)  │
└──────────────────────────────────────────┘      └──────────────────────────────────────┘
```

### 1. Unreal Engine 5.3+ 3D Digital Twin (`Unreal/ConstructionIntelligenceTwin/`)
* **Dual Data Provider Pattern (`IDataProviderInterface`)**:
  * `USimulatedDataProvider`: Offline autonomous procedural worker behavior and hazard simulation.
  * `UPythonRestProvider`: Asynchronous HTTP polling engine continuously synchronizing live site telemetry from the FastAPI backend at 60 FPS without frame lag.
* **Spatial Real-Time Mapping**:
  * 7 designated hazard zones (`ZONE_A_ENTRANCE` through `ZONE_G_RESTRICTED`).
  * Dynamic 3D Risk Heatmaps: **Green** (Low: 0–39), **Yellow** (Medium: 40–69), **Orange** (High: 70–84), **Glowing Red** (Critical: 85–100).
  * 4 Dynamic Camera Modes: `[1]` Global Site Overview, `[2]` Drone FPV Patrol, `[3]` Perimeter CCTV, `[4]` Worker Inspector.

### 2. FastAPI Microservices Backend (`backend/app/` & `api_server.py`)
* **Enterprise ORM & Schema**: Built with **SQLAlchemy 2.0**, **Pydantic v2**, and **Alembic** migrations supporting PostgreSQL and SQLite.
* **81 Modular Python Files & 16+ REST Endpoints**:
  * `/api/v1/auth/login`: Bcrypt-hashed password verification and HS256 JWT role minting.
  * `/api/v1/workers`: Profile tracking, shift allocation, and real-time clearance status.
  * `/api/v1/safety/issues`: Incident dispatch, near-miss logging, and severity assessment.
  * `/api/v1/unreal/site-state`: Fast serialization bridge feeding live coordinate and status data to the Unreal Engine digital twin.
  * `/predict`: Machine learning endpoint computing multi-factor site risk scores.

### 3. Agentic AI & Computer Vision Engine (`agentic_engine/`)
* **Zero-Download Real-Time PPE Detection**:
  * Uses real-time frame analysis with skin-hue and background exclusion masks alongside hue-saturation-value (HSV) thresholding to audit hardhats (yellow, white, orange) and high-visibility vests (neon yellow, green, orange).
* **Automated Security Gate Barrier Control**:
  * Instant barrier arm lock (`LOCKED / BARRIER CLOSED`) and auditory alarm triggers when non-compliant personnel approach the entry threshold.
* **Autonomous Incident Dispatch**:
  * Automatic violation dispatching, hazard escalation, and supervisor notification routing.

### 4. React 19 + TypeScript Command Center (`src/`)
* **Modern Stack**: React 19, TypeScript 5, Vite 8, Tailwind CSS, Recharts, and Lucide React.
* **26 Role-Based Pages**:
  * **Executive & Safety Officers**: Dashboard, Risk Analytics, Safety Monitoring, Quality Control, Resource Management, Weather, Site Maps, Alerts.
  * **Field Workers**: Personalized Worker Dashboard, Entry Safety Clearance, Shift Attendance Check-In, Leave Requests, Hazard Reporting, Personal PPE Status.

### 5. Streamlit Executive Risk Analytics (`app.py` & `app_modules/`)
* **14 Interactive Decision Modules**: Overview, 3D Digital Twin WebGL, Agentic Entry Gate, Drone CV Safety, Hazard Detection, Insurance Compliance, ML Training Pipeline, Predictor, Batch Predictor, and Exploratory Data Analysis (EDA).
* **ML Model Bundle (`best_model.pkl`)**: Trained on `construction_project_dataset.csv` for predictive risk factor regression.

---

## ⚡ Key Features

| Feature | Description | Impact |
|---|---|---|
| **Gate Safety Barrier Control** | Automated PPE verification before entering active construction zones | Prevents non-compliant personnel from entering hazard zones |
| **Closed-Loop Corrective Pipeline** | Workflow: `OPEN` $\rightarrow$ `IN PROGRESS` $\rightarrow$ `RESOLVED` $\rightarrow$ `VERIFIED` | Ensures no hazard or near-miss goes unaddressed |
| **Autonomous Drone Telemetry** | Drone `DRONE-01` waypoint aerial inspection for high-altitude hazards | Inspects tower cranes, deep trenches, and hard-to-reach areas |
| **Dynamic Insurance Underwriting** | Multi-factor risk scoring (Worker, Equipment, Zone, Compliance, Incident) | Verifiable safety logs reduce liability and insurance premiums |
| **Role-Based Access Control (RBAC)** | Strict privilege separation between Administrators, Supervisors, and Workers | Protects sensitive worker records and emergency control actions |

---

## 📂 Repository Directory Layout

```
Agentic-AI-Safety-Monitoring/
├── agentic_engine/                    # Computer Vision & Agentic decision engine
│   ├── agent/                         # Autonomous action routing & escalation
│   ├── config.py                      # HSV PPE color threshold configurations
│   ├── dashboard/                     # Local OpenCV visual inspection feeds
│   ├── database/                      # Violation logs & alert database
│   ├── safety/                        # Rules and OSHA threshold validators
│   └── vision/                        # Frame grabbers, detectors, and trackers
├── app_modules/                       # 14 Streamlit risk analytics modules
│   ├── agentic_entry_gate.py          # Real-time barrier clearance visualizer
│   ├── digital_twin_3d.py             # 3D site hazard visualizer
│   ├── drone_cv_safety.py             # Aerial surveillance feeds
│   ├── insurance_compliance.py        # Underwriting risk models
│   └── ml_pipeline.py                 # Scikit-learn model evaluation
├── backend/                           # Enterprise FastAPI microservice
│   ├── alembic/                       # Database schema migrations
│   ├── app/
│   │   ├── api/endpoints/             # REST endpoints (auth, workers, safety, unreal)
│   │   ├── core/                      # Security, JWT, Bcrypt, config
│   │   ├── database/                  # SQLAlchemy 2.0 session & engine
│   │   ├── models/                    # 15 Database ORM models
│   │   └── schemas/                   # Pydantic v2 validation models
│   └── requirements.txt               # Backend dependencies
├── Documentation/                     # Technical specs, internship reports & guides
│   ├── INFOSYS_SPRINGBOARD_INTERNSHIP_7.0_REPORT.md
│   └── PROJECT_PRESENTATION_AND_WORKER_LOGIN_GUIDE.md
├── src/                               # React 19 + TypeScript Command Portal
│   ├── components/                    # Reusable UI widgets, cards, charts & badges
│   ├── features/                      # Domain-specific feature controllers
│   ├── hooks/                         # useAuth, useProject, telemetry hooks
│   ├── pages/                         # 26 Role-based web interface views
│   └── routes/                        # Protected RBAC route configuration
├── Unreal/                            # Unreal Engine 5.3+ Digital Twin
│   └── ConstructionIntelligenceTwin/  # C++ classes, UProject, Shaders & Maps
├── api_server.py                      # Lightweight REST bridge for Unreal Engine
├── app.py                             # Streamlit Executive Dashboard entrypoint
├── best_model.pkl                     # Pre-trained Scikit-learn risk model bundle
├── construction_project_dataset.csv   # Historical construction telemetry dataset
├── package.json                       # Frontend dependencies & scripts
├── requirements.txt                   # Root Python dependencies
└── vite.config.ts                     # Vite build configuration
```

---

## 🚀 Quick Start Guide

### Prerequisites
* **Node.js**: v18.0.0 or higher
* **Python**: v3.10 or higher
* **Git**: Installed with Git LFS (recommended for 3D assets)
* *(Optional)* **Unreal Engine**: Version 5.3 or 5.4

---

### Step 1: Clone the Repository
```bash
git clone https://github.com/hemu1196/Agentic-AI-Safety-Monitoring.git
cd Agentic-AI-Safety-Monitoring
```

---

### Step 2: Launch the React + TypeScript Command Portal
```bash
# Install frontend dependencies
npm install

# Start Vite development server
npm run dev
```
👉 Open your browser at: **`http://localhost:5173`**

---

### Step 3: Run the FastAPI Microservices Backend
```bash
# Navigate to the backend directory
cd backend

# Create and activate a virtual environment
python -m venv venv
source venv/bin/activate    # On Windows: venv\Scripts\activate

# Install backend dependencies
pip install -r requirements.txt

# Run the FastAPI server
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```
👉 Interactive Swagger API docs: **`http://localhost:8000/docs`**  
👉 ReDoc schema documentation: **`http://localhost:8000/redoc`**

---

### Step 4: Run the Streamlit Risk Analytics Hub
```bash
# From the project root with your virtual environment active
pip install -r requirements.txt

# Launch the Streamlit executive application
streamlit run app.py
```
👉 Open your browser at: **`http://localhost:8501`**

---

### Step 5: (Optional) Launch the Unreal Engine 5 3D Digital Twin
1. Open the project file: `Unreal/ConstructionIntelligenceTwin/ConstructionIntelligenceTwin.uproject` inside **Unreal Engine 5.3+**.
2. Click **Build / Compile** in Visual Studio or Rider for the C++ classes.
3. In `Project Settings` or GameMode blueprint:
   * Set `DataProvider` to `UPythonRestProvider` for live sync with `http://localhost:8000/api/v1/unreal/site-state`.
   * Or select `USimulatedDataProvider` for offline autonomous simulation.
4. Press **Play In Editor (PIE)**. Use keyboard numbers:
   * `[1]`: Global Site Overview
   * `[2]`: Autonomous Drone Patrol FPV
   * `[3]`: CCTV Perimeter Cameras
   * `[4]`: Worker Detail Inspector

---

## 🧪 Interactive API Endpoints Preview

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/v1/auth/login` | Authenticate user (Admin/Worker) and receive JWT access token |
| `GET` | `/api/v1/workers` | Retrieve all active site workers, assigned zones, and PPE status |
| `GET` | `/api/v1/workers/{id}/clearance` | Verify gate clearance and PPE compliance for worker |
| `POST` | `/api/v1/safety/issues` | Log a new safety hazard or near-miss observation |
| `GET` | `/api/v1/unreal/site-state` | Fetch full 3D site telemetry for Unreal Engine synchronization |
| `POST` | `/api/v1/unreal/simulate-event` | Inject simulated PPE violations or emergency drills into the 3D twin |
| `POST` | `/predict` | Predict multi-factor construction site risk using trained ML pipeline |

---

## 🏆 Project Recognition & Credits

* **Program**: Infosys Springboard Virtual Internship 7.0 (Batch 6.0 / 7.0)
* **Domain Track**: Artificial Intelligence & Software Engineering
* **Role**: **Pinjala Hema Chandra** — *Team Lead & Full-Stack AI Engineer*
* **Special Thanks**: Mentors, Technical Reviewers, and Evaluators at **Infosys Springboard**.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for complete details.

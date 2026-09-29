# Project Presentation & Viva Defense Guide

## Agentic AI Safety Monitoring With Construction Risk Analytics

---

### 1. Project Overview & What We Implemented

#### High-Level Project Summary
Our project, **Agentic AI Safety Monitoring With Construction Risk Analytics**, is an industrial construction site intelligence platform. It bridges the gap between **Artificial Intelligence**, **Computer Vision**, and **3D Digital Twins** to eliminate occupational hazards, automate gate security, and monitor worker safety compliance in real time.

#### What We Implemented (4-Tier Architecture)

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    UNREAL ENGINE 5.x DIGITAL TWIN                       │
│  (3D Construction Site, 7 Hazard Zones, 43 Workers, Drone, CCTV Feeds)  │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │ REST / WebSocket (Port 8000)
┌────────────────────────────────────▼────────────────────────────────────┐
│                    FASTAPI PYTHON BACKEND & AGENTIC AI                  │
│   (SQLAlchemy 2.0 ORM, JWT Auth, Pydantic v2, Computer Vision Engine)   │
└──────────────────┬───────────────────────────────────┬──────────────────┘
                   │                                   │
┌──────────────────▼─────────────────┐       ┌─────────▼──────────────────┐
│      REACT + TYPESCRIPT COMMAND    │       │   STREAMLIT EXECUTIVE      │
│   (Vite, Tailwind CSS, 26 Modules) │       │   (3D WebGL, Analytics EDA)    │
└────────────────────────────────────┘       └────────────────────────────┘
```

1. **React 18 + TypeScript Web Command Portal (`src/`)**:
   - Engineered 26 role-based web application modules using Vite and Tailwind CSS.
   - Provides specialized views for Site Administrators, Supervisors, and Workers.

2. **FastAPI Microservices Backend (`backend/app/`)**:
   - Built an enterprise REST API service with 81 Python modules powered by **SQLAlchemy 2.0 ORM**, **Pydantic v2**, and **Alembic**.
   - Handles JWT authentication, worker clearance, attendance logging, equipment tracking, and risk analytics.

3. **Computer Vision & Agentic AI Engine (`agentic_engine/`)**:
   - Uses image processing algorithms with skin/background exclusion to detect Personal Protective Equipment (PPE) like hardhats and high-visibility vests.
   - Automatically calculates risk scores and routes corrective action directives (**`OPEN` $\rightarrow$ `IN PROGRESS` $\rightarrow$ `RESOLVED` $\rightarrow$ `VERIFIED`**).

4. **Unreal Engine 5.x 3D Digital Twin (`Unreal/ConstructionIntelligenceTwin/`)**:
   - Built a high-fidelity 3D digital twin in **UE 5.3 C++** featuring 7 site zones (`ZONE_A` to `ZONE_G`), 43 simulated workers, an autonomous patrol drone (`DRONE-01`), and 5 CCTV feeds.
   - Dynamically updates 3D zone heatmaps (Green: Low, Yellow: Medium, Orange: High, Red: Critical).

---

### 2. Results & Performance Achievements

1. **Zero-Delay Gate Security Enforcement**:
   - If a worker approaches the entrance without a hardhat or vest, the system locks the security barrier arm instantly and triggers a visual/auditory alert.

2. **Closed-Loop Corrective Action Pipeline**:
   - Violations transition seamlessly from detection to verification:  
     $$\text{DETECTION} \longrightarrow \text{COMPLIANCE} \longrightarrow \text{RISK EVALUATION} \longrightarrow \text{CORRECTIVE ACTION} \longrightarrow \text{VERIFICATION}$$

3. **Dynamic Insurance Risk Analytics**:
   - Computes multi-factor risk scores across 5 dimensions: Worker Risk, Equipment Risk, Site Zone Risk, Compliance Risk, and Incident Risk.

4. **60 FPS Real-Time 3D Synchronization**:
   - Decoupled Unreal Engine rendering using a dual data-provider abstraction pattern (`IDataProviderInterface`), allowing 60 FPS graphics while background REST API polling syncs site telemetry.

---

### 3. Portability & Deployability

- **Cross-Platform Microservices**: The backend is built on standard Python FastAPI and standard HTTP REST protocols, allowing deployment on AWS, Azure, GCP, Docker, or local edge hardware (NVIDIA Jetson).
- **Database Abstraction**: Database access uses SQLAlchemy 2.0, supporting SQLite for local testing and PostgreSQL/MySQL for production cloud environments.
- **Web Portability**: The React TypeScript frontend runs in any modern web browser (Chrome, Safari, Edge) on desktop, tablet, or mobile.
- **Standalone Game Engine Support**: Unreal Engine 5.x C++ code includes both live REST data providers and offline autonomous simulation modes, allowing demonstration even when offline.

---

### 4. Real-World Industrial Use Cases

1. **Construction Site OSHA Compliance**: Automated verification of safety gear before workers step onto active job sites.
2. **Automated Access Gate Control**: Physical barrier integration to prevent unauthorized or non-compliant entry.
3. **Insurance Underwriting & Liability Reduction**: Provides insurance providers with verifiable safety data to reduce premium costs for compliant construction firms.
4. **Autonomous Drone Aerial Surveillance**: Aerial waypoints for high-risk zones (cranes, deep trenches, electrical yards) to spot hazards standard CCTV cannot see.

---

### 5. 🎤 Your Presentation Part: Explaining Worker Login & Worker Clearance

Here is your exact script and talking points to present the **Worker Login & Worker Safety Clearance Flow**:

---

#### 📌 Part 1: How Worker Login Works (Backend & Frontend)

> *"In our platform, we have implemented Role-Based Access Control (RBAC) to distinguish between Site Administrators, Supervisors, and Field Workers."*

1. **Authentication Flow**:
   - When a worker logs in via the **Login Page (`src/pages/Login.tsx`)**, the frontend sends a `POST` request to `/api/v1/auth/login`.
   - The **FastAPI backend (`backend/app/api/endpoints/auth.py`)** verifies the password hash using **Bcrypt** and generates a **JWT Access Token**.
   - The token encodes the user's role (`WORKER` vs `ADMIN`). The frontend context (`useAuth.tsx`) stores the session securely and routes the worker directly to the **Worker Portal**.

---

#### 📌 Part 2: The Worker Dashboard (`src/pages/WorkerDashboard.tsx`)

> *"Once logged in, the worker accesses their personalized Worker Dashboard."*

- **Personal Safety Status**: Shows their current safety rating, assigned zone (e.g., `ZONE_A_ENTRANCE`), and assigned role (e.g., Electrician, Labourer).
- **Shift Attendance**: Displays check-in / check-out buttons backed by timestamped database records.
- **Safety Equipment Checklist**: Displays real-time status of their hardhat, high-vis vest, and safety harness.

---

#### 📌 Part 3: Security Gate Safety Clearance (`src/pages/WorkerEntrySafety.tsx`)

> *"The most crucial feature of the Worker Module is the Security Gate Barrier Arm Clearance system."*

1. **Gate Arrival**: As the worker steps up to the entrance gate, a camera feed scans their worker ID card or face.
2. **Computer Vision Audit**: The Computer Vision engine checks for a **Hardhat** and **High-Vis Vest**.
3. **Barrier Arm Control Logic**:
   - **Scenario A (Non-Compliant)**: If the hardhat is missing (`Helmet = FALSE`), the system locks the gate barrier arm, sets gate status to `BARRIER CLOSED`, triggers an audio siren, and flags the incident as `OPEN`.
   - **Scenario B (Compliant)**: Once the worker equips their hardhat, the vision engine verifies compliance, changes incident status to `VERIFIED`, unlocks the barrier arm (`BARRIER OPEN`), and logs check-in attendance.

---

#### 📌 Part 4: Worker Incident Reporting & Leave Requests (`ApplyLeave.tsx`, `MyReports.tsx`)

> *"In addition to gate clearance, workers can interact with field services directly from their mobile web portal."*

- **Report a Hazard**: Workers can submit hazard observations or near-miss reports directly to supervisors.
- **Leave Requests**: Workers can request leave, which automatically updates workforce allocation metrics on the administrative site dashboard.

---

### 💡 Quick Summary Checklist for Your Defense/Review

| Question | Quick 1-Sentence Answer |
|---|---|
| **What is the project?** | An AI-powered construction safety command system combining Computer Vision, FastAPI microservices, React web portal, and Unreal Engine 5 3D Digital Twin. |
| **What is your specific part?** | "I handled/focused on the **Worker Authentication, Worker Dashboard, and Gate Access Clearance System** which verifies PPE before granting site access." |
| **How does worker login work?** | JWT token authentication via FastAPI backend (`/api/v1/auth/login`) enforcing Role-Based Access Control. |
| **How does gate clearance work?** | Camera feed detects helmet/vest compliance $\rightarrow$ updates database status $\rightarrow$ controls physical barrier gate arm in real time. |

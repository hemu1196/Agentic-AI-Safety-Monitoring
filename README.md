# Agentic AI Safety Monitoring with Construction Risk Analytics

A multi-tier construction safety monitoring prototype developed during **Infosys Springboard Virtual Internship 7.0**, combining OpenCV-based PPE checks, a Streamlit ML analytics dashboard, a React 19/TypeScript portal, a FastAPI backend, and an Unreal Engine 5.3+ digital twin.

**Links:** [Live Frontend](https://agentic-ai-safety-monitoring.vercel.app) · [Source Code](https://github.com/hemu1196/Agentic-AI-Safety-Monitoring) · [Internship Report](Documentation/INFOSYS_SPRINGBOARD_INTERNSHIP_7.0_REPORT.md) · [Backend README](backend/README.md) · [Agentic Engine README](agentic_engine/README.md)

---

## Overview

Manual construction-site safety inspections happen intermittently and are difficult to track across multiple hazard zones. This project explores unifying visual PPE compliance checks, rule-based safety escalation (`OPEN` → `IN PROGRESS` → `RESOLVED` → `VERIFIED`), predictive risk modeling, and a 3D site visualization in one repository.

> **Repository Integration Note:** This repository integrates both Hemachandra Pinjala's work (`agentic_engine/`, `app.py`, `app_modules/`, `api_server.py`, `Unreal/`, documentation, and deployment) and the React/TypeScript frontend (`src/`) plus FastAPI backend (`backend/`) merged from `KAMALARISHIK/construction-site` (commit `50daa99`). See [Contributors & Attribution](#contributors--attribution).

## Core Components

**Implemented**
- **Agentic CV & Safety Engine (`agentic_engine/`):** OpenCV frame analysis using HSV thresholding with skin-hue exclusion masks to check hardhats and high-visibility vests, rule checks, violation logging, and gate barrier simulation.
- **Streamlit Risk Analytics (`app.py`, `app_modules/`):** 14 interactive modules covering overview, 3D WebGL view, entry gate simulation, drone CV feed, hazard detection, compliance scoring, ML training pipeline, predictor, batch predictor, and EDA.
- **FastAPI Microservice Backend (`backend/`):** SQLAlchemy 2.0 ORM, Pydantic v2 schemas, Alembic migrations, JWT authentication, and REST routes for auth, workers, safety issues, gate access, and Unreal telemetry.
- **React 19 + TypeScript Portal (`src/`):** Role-based dashboards for admins/safety officers and field workers using Vite 8, Tailwind CSS 3.4, Recharts, and Lucide icons.
- **Unreal Engine 5.3+ Digital Twin (`Unreal/`):** C++ digital twin project using `IDataProviderInterface` with both `USimulatedDataProvider` (offline) and `UPythonRestProvider` (REST polling).

**Planned**
- Replace client-side `localStorage` mock authentication in `src/features/auth/services/authService.ts` with live FastAPI JWT login by default.
- Add automated pytest / frontend build tests via GitHub Actions.
- Remove accidentally tracked `__pycache__/*.pyc` artifacts from Git.

## Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Web Portal | React 19.2, TypeScript ~6.0.2, Vite 8.2, Tailwind CSS 3.4, Recharts | Role-based safety monitoring UI |
| Analytics UI | Streamlit, scikit-learn | ML training, prediction, EDA, 3D WebGL view |
| Backend API | FastAPI, SQLAlchemy 2.0, Alembic, Pydantic v2, PostgreSQL / SQLite | REST API and schema migrations |
| CV Engine | Python, OpenCV | HSV PPE compliance detection & alert routing |
| Digital Twin | Unreal Engine 5.3+ (C++) | 3D site hazard visualization & drone patrol |

## System Architecture

```mermaid
flowchart TD
    UE["Unreal Engine 5.3+ Digital Twin (C++)"] <-->|"REST Telemetry"| API["FastAPI Backend (backend/ & api_server.py)"]
    CV["OpenCV PPE Engine (agentic_engine/)"] --> API
    API --> DB[("PostgreSQL / SQLite")]
    API --> Web["React 19 + TypeScript Portal (src/)"]
    API --> ST["Streamlit Analytics (app.py / app_modules/)"]
```

## Screenshot

![Agentic AI Safety Monitoring live web portal](docs/screenshots/agentic-ai-live.png)
*Live frontend deployed on Vercel (`agentic-ai-safety-monitoring.vercel.app`). Additional recommended captures: Streamlit ML/3D hub, OpenCV PPE gate detection frame, and Unreal Engine digital twin view.*

## Getting Started

### 1. React Web Portal
```bash
git clone https://github.com/hemu1196/Agentic-AI-Safety-Monitoring.git
cd Agentic-AI-Safety-Monitoring
npm install
npm run dev
```
Build / lint checks:
```bash
npm run build
npm run lint
```

### 2. Streamlit Analytics Dashboard
```bash
pip install -r requirements.txt
streamlit run app.py
```

### 3. FastAPI Backend (`backend/`)
See [`backend/README.md`](backend/README.md) for full database and Alembic instructions:
```bash
cd backend
cp .env.example .env
# Edit .env with your own database URL and SECRET_KEY
pip install -r requirements.txt
alembic upgrade head
uvicorn app.main:app --reload --port 8000
```

## Security & Known Limitations

- **Mock frontend authentication:** `src/features/auth/services/authService.ts` currently stores seeded demo accounts in `localStorage` with hardcoded demo passwords (`Admin@123`, `Worker@123`, `GoogleUser@123`) so the standalone Vercel preview works without a backend. Do not treat this frontend auth layer as production authentication.
- **Default dev DB config:** `backend/alembic.ini` contains a default local PostgreSQL URI (`postgresql://postgres:postgres@localhost:5432/construction_safety_db`); configure environment variables for any non-local setup.
- **No automated unit tests or CI workflow** are currently configured.
- **CV detection scope:** The HSV thresholding pipeline is a lightweight demonstration detector sensitive to lighting conditions and camera angles, not a certified workplace safety system.

## Contributors & Attribution

- **Hemachandra Pinjala** ([@hemu1196](https://github.com/hemu1196)) — Team Lead & Full-Stack AI Engineer (Infosys Springboard Virtual Internship 7.0). Integrated the platform and maintained `agentic_engine/`, Streamlit analytics (`app.py`, `app_modules/`), `api_server.py`, Unreal Engine project (`Unreal/`), internship documentation, and Vercel deployment.
- **Merged Upstream Contribution (`KAMALARISHIK/construction-site`):** Commit `50daa99` merged the React/TypeScript portal (`src/`) and FastAPI backend (`backend/`) into this repository.

## License

Licensed under the MIT License. See [LICENSE](LICENSE).

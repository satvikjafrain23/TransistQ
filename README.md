# TransitIQ – Intelligent Transit Demand & Congestion Analytics

**Smart India Hackathon (SIH26016)**  
**Project Title:** *K-Means Clustering of Transit Stops by Ridership and Delay Patterns for Demand-Based Resource Allocation*

---

## Overview
TransitIQ is an end-to-end, smart-city transit analytics command center combining **CSV/Excel data ingestion**, **stop-level feature engineering**, **Scikit-learn K-Means clustering**, **independent commuter complaint validation**, **explainable rule-based resource allocation**, **interactive React Leaflet mapping**, and **ReportLab PDF / CSV reporting**.

### Key Architectural Safeguards
- **Zero Data Leakage:** Commuter complaints (`complaint_count`, `complaint_density`) are strictly blocked from `StandardScaler` and `KMeans` training features and reserved solely for independent Objective 3 validation and service quality investigations.
- **Dynamic Cluster Interpretation:** Clusters are never mapped from fixed cluster IDs (`0`, `1`, `2`). Demand tiers (`High Demand`, `Moderate Demand`, `Low Demand`) and descriptive cluster labels are derived dynamically from actual cluster centroid averages.
- **Coordinate Integrity:** Synthetic demonstration stops use clearly labeled `DEMONSTRATION DATA` names and synthetic grid coordinates. Uploaded real-world datasets never receive fabricated coordinates when latitude/longitude values are missing or invalid.
- **Transparent Resource Allocation:** Rule-based recommendations cite exact stop metrics and network benchmarks and never claim unsupported bus fleet unit counts without a fleet-capacity optimization model.

---

## Technology Stack
- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS, Shadcn-style UI components, Lucide React, Recharts, Plotly (`plotly.js-dist-min`), React Leaflet
- **Backend:** Python 3.14, FastAPI, Uvicorn, Pandas, NumPy, Scikit-learn, SciPy, OpenPyXL, Joblib, Plotly, ReportLab
- **Database:** SQLite (`backend/data/transitiq.db`)
- **Testing:** Pytest + FastAPI `TestClient`

---

## Folder Structure
```text
PROJECT/
├── backend/
│   ├── app/
│   │   ├── main.py             # FastAPI app + startup demo seeding
│   │   ├── config.py           # Paths, ML leakage rules, palette constants
│   │   ├── database.py         # SQLite schema & session management
│   │   ├── schemas.py          # Pydantic request/response schemas
│   │   ├── routers/            # Modular API routes (dashboard, data, stops, clustering, validation, allocation, reports, settings)
│   │   └── services/           # Data cleaning, K-Means pipeline, statistical validation, allocation rules, PDF/CSV reports
│   ├── data/                   # SQLite DB & uploaded raw datasets
│   ├── models/                 # Saved Joblib KMeans + StandardScaler artifacts
│   └── tests/                  # Automated unit & integration tests
├── frontend/
│   └── src/
│       ├── components/         # Layout shell, UI primitives, Plotly & state feedback components
│       ├── context/            # Theme, metadata, and toast notification state
│       ├── lib/                # Typed FastAPI client & formatting utilities
│       ├── pages/              # All 10 analytical command-center pages
│       └── types/              # Shared TypeScript interfaces
├── sample_data/                # Pre-generated sample CSV & Excel datasets
└── docs/                       # Architecture & Data Dictionary
```

---

## Installation & Execution

### 1. Backend Setup
```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```
On first startup, TransitIQ automatically initializes SQLite (`backend/data/transitiq.db`), generates the 120-stop × 14-day synthetic `DEMONSTRATION DATA` plus independent complaint records, trains the Scikit-learn K-Means model, computes validation statistics, and saves the Joblib artifact.

### 2. Frontend Setup
```powershell
cd frontend
npm install
npm run dev
```
Open **`http://localhost:5173`** in your browser. Vite proxies `/api/*` requests directly to FastAPI on `http://127.0.0.1:8000`.

### 3. One-Command Windows Launch
From the project root:
```powershell
.\start.ps1
```

---

## Running Automated Tests & Builds
```powershell
# Backend unit & API integration tests
cd backend
.\.venv\Scripts\python.exe -m pytest -v

# Frontend TypeScript check & production build
cd frontend
npm run build
```

---

## Sample Dataset Formats
Ready-to-use files are located in `sample_data/`:
- `demo_operational_data.csv` / `.xlsx` — 1,680 multi-period observations across 120 synthetic transit stops (`stop_id`, `stop_name`, `observation_date`, `total_ridership`, `avg_daily_ridership`, `peak_hour_ridership`, `avg_waiting_time`, `avg_delay`, `delay_frequency`, `latitude`, `longitude`).
- `demo_complaints_data.csv` / `.xlsx` — Independent commuter complaint records (`complaint_id`, `stop_id`, `complaint_date`, `complaint_category`, `severity`, `complaint_count`).

See [docs/DATA_DICTIONARY.md](docs/DATA_DICTIONARY.md) and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for full details.

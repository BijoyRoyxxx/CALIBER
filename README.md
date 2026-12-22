# CALIBER

<p align="center">
  <img src="docs/assets/caliber-banner.svg" alt="Caliber industrial sourcing network: find the right part and move procurement forward" width="100%" />
</p>

<p align="center">
  <a href="https://caliber-com.onrender.com/"><img alt="Live app" src="https://img.shields.io/badge/Live%20App-Open%20Caliber-2f5d4a?style=for-the-badge" /></a>
  <a href="https://caliber-api-3ngj.onrender.com/api/health"><img alt="API health endpoint" src="https://img.shields.io/badge/API-Health%20Check-805a39?style=for-the-badge" /></a>
  <img alt="React 19" src="https://img.shields.io/badge/React-19-20232a?style=for-the-badge&logo=react" />
  <img alt="FastAPI" src="https://img.shields.io/badge/API-FastAPI-009688?style=for-the-badge&logo=fastapi" />
</p>

**Industrial sourcing, spare-parts discovery, and procurement operations.**

[Open the live app](https://caliber-com.onrender.com/) · [Backend health](https://caliber-api-3ngj.onrender.com/api/health) · [Deployment guide](docs/DEPLOYMENT.md)

Caliber helps industrial buyers identify parts, discover suppliers, compare quotations, and coordinate procurement and maintenance workflows. Its discovery tools support natural-language, MPN, image, and OCR-assisted input. Matching combines normalized specifications with deterministic compatibility checks and explainable ranking; AI assists discovery but does not approve engineering compatibility.

<p align="center">
  <img src="docs/assets/caliber-workflow.svg" alt="Caliber workflow: discover parts, compare supplier quotes, procure, and operate" width="100%" />
</p>

## Product areas

- **Part discovery:** search, image-assisted recognition, OCR, and a browsable industrial parts catalog.
- **Supplier network:** inventory listings, freshness signals, verification, and buyer-supplier requests.
- **Procurement:** RFQs, normalized quotation comparison, purchase orders, and supplier certifications.
- **Operations:** task boards, maintenance assets and work orders, inventory analytics, spend insights, and ERP adapters.
- **Governance:** role-aware workspaces, Google SSO, audit events, and administrative tools.
- **3D catalog:** interactive CAD-style part and assembly previews.

The demo workspace uses synthetic records. Do not treat demo inventory, supplier details, or AI output as verified commercial or engineering data.

## Technology

| Area | Stack |
| --- | --- |
| Frontend | React 19, Vite, Tailwind CSS, Three.js, Recharts |
| Backend | Python, FastAPI, Pydantic |
| Data | SQLite for local development; PostgreSQL schema and deployment configuration included |
| AI | Gemini integration with deterministic fallback paths |
| Deployment | Render configuration in `render.yaml`; CI workflow under `.github/workflows/` |

## Run locally

Requirements: Python 3.12 or later, Node.js, and npm.

### Backend

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python seed.py
python seed_enterprise.py
uvicorn main:app --reload --port 8000
```

### Frontend

In a second terminal:

```powershell
cd frontend
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173). The Vite development proxy is configured for the local API. Copy `.env.example` to `.env` only when you need provider credentials; never commit secrets.

## Checks

```powershell
cd frontend
npm run typecheck
npm test
npm run build
```

```powershell
cd backend
python -m pytest -q
```

## Deployment and configuration

See the [deployment guide](docs/DEPLOYMENT.md), [production plan](docs/PRODUCTION_PLAN.md), and [demo and AI guide](docs/DEMO_AND_AI.md). Configure secrets in the hosting provider’s environment settings. The frontend uses `VITE_API_BASE_URL` when set; the backend reads provider and database configuration from environment variables.

## Repository layout

```text
backend/       FastAPI app, domain modules, schema, and backend tests
frontend/      React app, UI components, and frontend tests
docs/          Deployment, production, demo, and AI guides
ml/            Optional model-training experiments
render.yaml    Render service configuration
```

## Safety

Part discovery is decision support. Verify specifications against authoritative documentation and obtain qualified engineering approval before using a part in a safety-critical application. Confirm supplier identity, certification, stock, price, and lead time directly before purchase.

## License

See [`LICENSE`](LICENSE).

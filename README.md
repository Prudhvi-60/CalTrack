# CalTrack

CalTrack is a full-stack calorie and nutrition tracker for recording meals, setting daily targets, reviewing progress, and analyzing food with Gemini-assisted tools.

[![Live app](https://img.shields.io/badge/Live%20app-Vercel-000000?logo=vercel&logoColor=white)](https://cal-track-cz85.vercel.app/)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.162.0-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)

![CalTrack application](docs/images/hero.png)

- [Open CalTrack](https://cal-track-cz85.vercel.app/)
- [Watch the demo](https://youtu.be/mG2mS4CW_TU)
- [Download a repository copy of the demo](docs/demo/Demo_Video.mp4)

> CalTrack provides food and nutrition estimates for personal tracking. It is not a medical, diagnostic, or dietary-replacement service.

## Features

- User registration and login with JWT access tokens and HttpOnly refresh cookies
- Account-scoped meals, goals, nutrition history, and settings
- Manual meal entry with calories and protein, carbohydrate, fat, fiber, and sugar values
- Meal filtering by date range, meal type, food name, and pagination
- Dashboard summaries, remaining daily targets, and meal-type breakdowns
- 7-, 30-, and 90-day nutrition trends and goal-comparison reports
- Gemini-assisted food-photo analysis with a review-and-confirm workflow
- Nutrition-chat assistant backed by validated meal and nutrition tools
- PDF meal-plan and food-diary import with preview and confirmation
- PostgreSQL persistence with SQLAlchemy and Alembic migrations
- Request tracing, security headers, CORS controls, validation, and rate limiting

## Tech Stack

| Area | Technology |
| --- | --- |
| Frontend | React 19, React Router, TypeScript, Vite, Tailwind CSS |
| Frontend state and data | TanStack Query, Axios, React Hook Form, Zod |
| UI and charts | Radix UI primitives, Lucide icons, Recharts |
| Backend | Python 3.12, FastAPI, Uvicorn, Pydantic |
| Authentication | PyJWT, bcrypt, HttpOnly refresh cookies |
| Database | PostgreSQL 16, SQLAlchemy 2, psycopg 3, Alembic |
| AI | Google Gemini through `google-genai` |
| Document parsing | pdfplumber, pdfminer-six, Pillow |
| Testing | pytest, Vitest, Testing Library |
| Local infrastructure | Docker and Docker Compose |
| Hosting | Vercel, Railway, and PostgreSQL |

## Architecture

```mermaid
flowchart LR
    User[Browser user] --> Frontend[React, TypeScript, Vite]
    Frontend -->|Axios and /api/v1| API[FastAPI]
    API --> Auth[JWT and refresh-cookie auth]
    API --> Domain[Meals, goals, and nutrition services]
    API --> Imports[Photo and PDF imports]
    Domain --> PostgreSQL[(PostgreSQL)]
    Auth --> PostgreSQL
    Imports --> PostgreSQL
    Imports -->|Server-side API| Gemini[Google Gemini]
```

The browser does not access PostgreSQL or Gemini credentials. FastAPI owns authentication, validation, database operations, AI requests, and user-isolation rules. Photo and PDF analysis creates drafts that are persisted only after confirmation.

See [docs/architecture.md](docs/architecture.md) for the system design and [docs/requirements-checklist.md](docs/requirements-checklist.md) for the project requirements.

## Project Structure

```text
CalTrack/
├── backend/
│   ├── app/
│   │   ├── api/routes/       REST route modules
│   │   ├── core/             Settings, auth, middleware, rate limits
│   │   ├── db/               SQLAlchemy engine and sessions
│   │   ├── models/           Database models
│   │   ├── schemas/          Pydantic request and response schemas
│   │   ├── services/         Domain and Gemini integrations
│   │   ├── utils/            Shared nutrition calculations
│   │   └── tests/            pytest suite
│   ├── alembic/              Database migrations
│   └── scripts/seed.py       Optional demo-data seed
├── frontend/
│   └── src/
│       ├── api/              Axios modules
│       ├── components/       Shared UI components
│       ├── contexts/         Client application state
│       ├── hooks/            Reusable React hooks
│       ├── pages/            Application routes
│       ├── schemas/          Frontend validation
│       └── test/             Vitest setup
├── training/                 Dataset, training, and promotion tooling
├── docs/                     Architecture and deployment documentation
├── tests/data/               Shared test fixtures
├── docker-compose.yml        Local database, backend, and frontend
├── render.yaml               Optional Render Blueprint
└── backend/railway.toml      Railway deployment configuration
```

## Prerequisites

- Git
- Python 3.12
- Node.js 22 and npm
- Docker Desktop or a local PostgreSQL 16 server

## Local Setup

### 1. Clone the repository

```bash
git clone https://github.com/Prudhvi-60/CalTrack.git
cd CalTrack
```

### 2. Configure environment variables

Copy the example files:

**Windows PowerShell**

```powershell
Copy-Item .env.example .env
Copy-Item frontend\.env.example frontend\.env
```

**macOS/Linux**

```bash
cp .env.example .env
cp frontend/.env.example frontend/.env
```

For local Vite development, leave `VITE_API_URL` empty. The existing Vite proxy sends `/api` to `http://127.0.0.1:8001`.

| Variable | Required | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | Yes | PostgreSQL SQLAlchemy/Alembic connection string |
| `JWT_SECRET_KEY` | Production | Secret used to sign access and refresh JWTs |
| `GEMINI_API_KEY` | AI features | Enables photo analysis and chat |
| `AI_MODEL` | No | Gemini model name |
| `FRONTEND_URL` | Production | Exact browser origin allowed by CORS |
| `CORS_ORIGINS` | Production | Additional comma-separated browser origins |
| `VITE_API_URL` | Production | Public API origin, without `/api/v1` |
| `CALTRACK_DEMO_PASSWORD` | Seed only | Password for the optional local demo account |

Do not commit real `.env` files or credentials. Keep server secrets out of `VITE_*` variables.

The repository includes [.env.example](.env.example), [backend/.env.example](backend/.env.example), and [frontend/.env.example](frontend/.env.example).

### 3. Start PostgreSQL

```bash
docker compose up postgres -d
```

The local database is exposed at `localhost:5432` with the development values declared in [docker-compose.yml](docker-compose.yml).

### 4. Start the backend

**Windows PowerShell**

```powershell
py -3.12 -m venv backend\.venv
Set-Location backend
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m alembic upgrade head
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8001
```

**macOS/Linux**

```bash
python3.12 -m venv backend/.venv
source backend/.venv/bin/activate
cd backend
pip install -r requirements.txt
alembic upgrade head
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8001
```

The API docs are available at:

- Swagger UI: `http://127.0.0.1:8001/docs`
- ReDoc: `http://127.0.0.1:8001/redoc`

### 5. Start the frontend

In another terminal:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`.

## Docker Compose

The complete local stack can be started with:

```bash
docker compose up --build
```

| Service | Local URL |
| --- | --- |
| Frontend | `http://localhost:5173` |
| Backend | `http://localhost:8000` |
| PostgreSQL | `localhost:5432` |

Stop the stack with `docker compose down`. Add `-v` only when you also want to delete the local database volume.

## Demo Data

The optional seed script creates a demo account and sample meals. It refuses production databases.

```powershell
$env:CALTRACK_DEMO_PASSWORD="<unique-password>"
Set-Location backend
.\.venv\Scripts\python.exe -m scripts.seed
```

Use the password through the normal login screen; never use a demo password in production.

## API Overview

Application routes are under `/api/v1`. Health routes are also available at the root.

| Area | Endpoints |
| --- | --- |
| Authentication | `POST /auth/register`, `POST /auth/login`, `POST /auth/refresh`, `POST /auth/logout`, `GET/PATCH /auth/me`, `POST /auth/change-password` |
| Meals | `GET/POST /meals`, `GET/PUT/DELETE /meals/{meal_id}` |
| Goals | `GET/POST/PUT/PATCH/DELETE /goals` |
| Nutrition | `GET /nutrition/daily`, `/weekly`, `/trends`, `/micronutrients`, `/goal-comparison` |
| AI | `POST /ai/analyze-food`, `GET /ai/providers`, `POST /ai/corrections` |
| Chat | `POST /chat` |
| PDF import | `POST /import/pdf`, `POST /import/pdf/confirm`, `POST /import/meal-plan`, `POST /import/meal-plan/confirm` |
| Health | `GET /health`, `/health/ready`, `/health/db`, `/health/ai` |

## Testing

Run backend tests:

```bash
cd backend
pytest
```

Run frontend tests and checks:

```bash
cd frontend
npm test
npm run lint
npm run build
```

## Deployment

- Frontend: [Vercel](https://cal-track-cz85.vercel.app/)
- Backend: Railway using [backend/railway.toml](backend/railway.toml)
- Database: hosted PostgreSQL

Railway runs Alembic migrations before startup and exposes `/health` for process checks. Set production secrets in the hosting platform, not in source files.

[render.yaml](render.yaml) is an optional Render Blueprint. Additional deployment notes are in [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) and [docs/DEPLOYMENT_READINESS_REPORT.md](docs/DEPLOYMENT_READINESS_REPORT.md).

## Limitations

- Gemini and photo-analysis results are estimates and should be reviewed before saving.
- Unknown foods may require manual nutrition values.
- PDF import works best with readable text or structured documents.
- Nutrition report dates use UTC calendar dates.
- Chat memory is request-scoped; no durable conversation-history model is included.
- The experimental training pipeline is separate from the deployed application and uses local promotion tooling.
- No license file is currently included in the repository.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and [DEVELOPMENT_SETUP.md](DEVELOPMENT_SETUP.md).

Before submitting a change:

1. Create a focused branch.
2. Add or update relevant pytest or Vitest coverage.
3. Run the targeted tests and frontend lint/build.
4. Keep secrets and environment-specific values out of commits.
5. Open a pull request with a clear summary and validation steps.

## License

No license has been declared for this repository.

## Author

**Prudhvi Raj**

- [GitHub](https://github.com/Prudhvi-60)
- [LinkedIn](https://www.linkedin.com/in/prudhvi-raj-bylla)

# CodeMind AI

**Every Code Review Makes the Next One Smarter.**

## 1. Problem Statement

Software engineering teams repeatedly hit the same coding mistakes, inconsistent review standards, and recurring security vulnerabilities. Generic AI code-review tools inspect submitted code in isolation—they do not remember a team's past engineering decisions, accepted review lessons, rejected suggestions, or verified fixes. As a result:

- Developers repeat previously corrected mistakes.
- Reviewers repeatedly re-explain the same conventions.
- Generic AI advice conflicts with team-specific standards.
- Historical engineering knowledge is lost when team members change projects.

## 2. Proposed Solution

**CodeMind AI** is a persistent-memory-powered intelligent code-review agent. Before reviewing new Python code, uploaded files, or Git diffs, CodeMind AI runs deterministic static analysis (**Ruff** and **Bandit**), queries the workspace's isolated **Hindsight** memory bank for historical conventions and verified lessons, and synthesizes grounded, convention-aware recommendations. When developers accept, reject, or correct findings, verified lessons are retained back into Hindsight so future reviews continuously improve.

## 3. Key Features

- **Workspace-Isolated Authentication & RBAC**: JWT authentication, bcrypt password hashing, Admin/Reviewer/Developer roles, and per-workspace Hindsight memory banks (`codemind-ws-<id>`).
- **Intelligent Code Review**: Supports pasted Python code (Monaco Editor), `.py`/`.diff` uploads, and unified Git diffs with Ruff + Bandit static analysis and structured JSON LLM output.
- **Hindsight Persistent Memory**: Real `hindsight-client` integration (`acreate_bank`, `aretain`, `arecall`, `areflect`, `alist_memories`) with graceful degradation when Hindsight is unavailable.
- **Feedback & Learning Engine**: Accept, Reject (with reason & security-override guard), Correct, Verify, and Promote findings to Team DNA.
- **Memory Replay Lab**: Side-by-side comparison of Mode A (Without Memory) vs Mode B (With Hindsight Memory) on the exact same code and static analysis, computing real diffs.
- **Team DNA & Convention Conflict Detector**: Versioned team rules, supersession history, contradiction detection, and human-confirmed resolution.
- **Developer Mistake DNA, Decision Memory Graph & Review Risk Radar**: Real database-backed analytics, interactive relationship graph, and static-vs-AI risk triage.

## 4. Architecture

```mermaid
flowchart LR
    UI["React + TypeScript + Monaco UI"] --> API["FastAPI Backend + RBAC"]
    API --> SA["Ruff & Bandit Static Analyzer"]
    API --> PG["PostgreSQL (SQLAlchemy + Alembic)"]
    API --> HS["Hindsight Memory Bank (Retain / Recall / Reflect)"]
    SA --> ORC["Review Orchestrator"]
    HS --> ORC
    ORC --> LLM["Groq / OpenAI-Compatible LLM"]
    LLM --> API
```

## 5. Technology Stack

- **Persistent Memory**: Hindsight by Vectorize (`hindsight-client` Python SDK)
- **Backend**: Python 3.12, FastAPI, SQLAlchemy 2.0 (async), Alembic, Pydantic v2, SlowAPI
- **Database**: PostgreSQL 16
- **Static Analysis**: Ruff, Bandit (executed in temporary isolated directory; submitted code is never executed)
- **LLM Provider**: Groq (`openai/gpt-oss-120b`) or OpenAI-compatible endpoint
- **Frontend**: React 18, TypeScript, Vite, Tailwind CSS v4, Monaco Editor, Recharts, Lucide Icons
- **Hackathon Participant Tool**: Band AI Desktop (`https://www.band.ai/`)

## 6. Hindsight Memory Workflow

1. **Workspace Creation**: Calls `Hindsight.acreate_bank()` with a tailored engineering mission and disposition settings.
2. **Code Review (Recall)**: Calls `Hindsight.arecall()` using repository context, static-analysis signals, and code context to retrieve relevant conventions, accepted lessons, and rejections.
3. **Feedback (Retain)**: Calls `Hindsight.aretain()` only on meaningful feedback events (accepted, rejected with reason, corrected, or approved conventions) with strict metadata and tags.
4. **Insights (Reflect)**: Calls `Hindsight.areflect()` on the Memory Explorer to synthesize recurring engineering patterns without replacing factual review records.

See [docs/hindsight-integration.md](docs/hindsight-integration.md) for full details.

## 7. Installation

### Prerequisites

- Python 3.12+
- Node.js 20+
- PostgreSQL 16+ (or Docker)
- Hindsight API key (Hindsight Cloud at `https://api.hindsight.vectorize.io` or self-hosted Hindsight)
- Groq API key (`https://console.groq.com/`)

### Backend Setup

```bash
cd backend
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
# source .venv/bin/activate
pip install -r requirements.txt
```

### Frontend Setup

```bash
cd frontend
npm install
```

## 8. Configuration

Copy `.env.example` to `.env` at the repository root and configure:

| Variable | Purpose |
|---|---|
| `SECRET_KEY` | JWT signing key (use 64+ random chars in production) |
| `DATABASE_URL` | Async PostgreSQL connection string (`postgresql+asyncpg://...`) |
| `DATABASE_URL_SYNC` | Sync PostgreSQL connection string for Alembic (`postgresql+psycopg2://...`) |
| `HINDSIGHT_BASE_URL` | Hindsight Cloud (`https://api.hindsight.vectorize.io`) or self-hosted URL |
| `HINDSIGHT_API_KEY` | Your Hindsight API key |
| `LLM_PROVIDER` | `groq` or `openai` |
| `GROQ_API_KEY` | Your Groq API key |
| `LLM_MODEL` | Model ID (default `llama-3.3-70b-versatile`) |

## 9. Running Locally

```bash
# 1. Run database migrations
cd backend
alembic upgrade head

# 2. Optional: seed demonstration workspace ("Payments Engineering Team")
python ../scripts/seed_demo.py

# 3. Start FastAPI backend
uvicorn app.main:app --reload --port 8000

# 4. In another terminal, start React frontend
cd frontend
npm run dev
```

Or using Docker Compose:

```bash
docker compose up --build
```

## 10. Testing

```bash
# Backend unit, integration & e2e tests
cd backend
pytest -v

# Frontend unit tests & production build check
cd frontend
npm test
npm run build

# Repeatable 20-case benchmark
cd backend
python ../scripts/run_benchmark.py
```

## 11. Deployment

- **Frontend**: Deploy `frontend/` to Vercel (`npm run build` -> `dist/`), setting `VITE_API_BASE_URL` to your deployed backend `/api` URL.
- **Backend**: Deploy `backend/Dockerfile` to Render, Railway, or Fly.io with managed PostgreSQL, `HINDSIGHT_API_KEY`, `GROQ_API_KEY`, and production `CORS_ORIGINS`.
- **Health Check**: `GET /api/health` verifies database connectivity and reports Hindsight/LLM configuration state.

## 12. Demo Video

- Demo Video Link: `[PLACEHOLDER — Insert final recorded video URL after recording]`
- Production Script & Storyboard: [docs/demo-video-script.md](docs/demo-video-script.md)

## 13. Team Member Credits

- **Member 1** (`[Perumalla Raju]` — Backend, Hindsight Integration & Static Analysis) — [content/member-1/](content/member-1/)
- **Member 2** (`[Kotoju Rajeshwari]` — Frontend Architecture, Memory Replay Lab & Visualizations) — [content/member-2/](content/member-2/)
- **Member 3** (`[Gunaganti Sachitha]` — QA Testing, 20-Case Benchmark, Security & DevOps) — [content/member-3/](content/member-3/)

## 14. Documentation Index

- [Hindsight Integration Deep Dive](docs/hindsight-integration.md)
- [Demo Video Script & Storyboard](docs/demo-video-script.md)
- [5-Minute Judging Presentation](docs/judging-presentation.md)
- [Band AI Desktop Checklist](docs/band-ai-desktop.md)
- [Build Progress Log](docs/BUILD_PROGRESS.md)

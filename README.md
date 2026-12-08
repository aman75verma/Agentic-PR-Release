# Agentic PR Release

**AI-powered multi-tenant CI/CD release pipeline** that automates pull request reviews, staged environment promotions (`dev` → `staging` → `prod`), and self-healing rollbacks — backed by a real-time DevOps dashboard and full PostgreSQL audit trail.

[![License: MIT](https://img.shields.io/badge/License-MIT-indigo.svg)](LICENSE)
![Python](https://img.shields.io/badge/Python-FastAPI-009688)
![LLM](https://img.shields.io/badge/LLM-Groq%20Llama%203.3%2070B-f55036)
![Database](https://img.shields.io/badge/Database-PostgreSQL-336791)

---

## Overview

Manual release workflows create bottlenecks at every step: reviewing PR diffs, watching staged deploys, verifying health checks, and rolling back when something breaks. **Agentic PR Release** embeds an LLM agent directly into GitHub Actions to automate that judgment loop across any of your public GitHub repositories.

Connect via GitHub OAuth, toggle a repository **Enable** in the Control Center, and the platform automatically installs the required GitHub Actions workflows into `.github/workflows/` — no manual YAML copying required.

---

## Key Features

- **One-Click Multi-Tenant Onboarding**: Sign in with GitHub OAuth (`repo`, `workflow`, `read:user` scopes) and enable or disable repositories directly from the Control Center. Enabling a repo automatically commits 3 GitHub Actions workflows via the GitHub Contents API; disabling removes them cleanly.
- **Automated AI PR Review (`review_agent`)**: Triggered on `opened`, `synchronize`, and `reopened` PR events. Fetches the unified diff (truncated at 10,000 characters), evaluates it with **Groq (`llama-3.3-70b-versatile`)** against a structured rubric (test coverage, hardcoded secrets/credentials, diff focus/size), posts a formatted review comment, submits an approving review when `approved`, and logs the verdict + reasoning.
- **Event-Driven Staged Promotion (`promotion_agent`)**: Triggered on pushes to `main` (ignoring `.github/workflows/**` to avoid setup loops). Dispatches `agentic_deploy.yml` asynchronously through **`dev` → `staging` → `prod`**, waiting for each callback at `/webhook/deploy-result` before deciding to `promote`, `complete`, or `rollback`.
- **Self-Healing Rollback**: When a deployment reports `failure`, the agent queries PostgreSQL for the most recent `smoke_test_passed` `image_tag` for that repository and environment, automatically re-dispatches `agentic_deploy.yml` with the last known-good tag, records the rollback + AI reasoning, and sends a Slack alert.
- **DevOps Control Center & Dashboard (`dashboard/index.html`)**:
  - **Landing Page** with live animated terminal pipeline demo and architecture overview.
  - **Control Center** (`#/repos`) with repository counts (`Total`, `Active`, `Inactive`), filter tabs (`All` / `Active` / `Inactive`), and one-click Enable/Disable controls.
  - **Repository Dashboard** featuring an **Active Environments** pipeline view (`dev` / `staging` / `prod`), summary stats (`Total Reviews`, `Deployments`, `Rollbacks`, `Success Rate`), and a unified **Activity Timeline** merging reviews, deployments, and rollbacks chronologically with expandable AI reasoning.
- **Full Audit Trail & Alerts**: Every review, deployment, and rollback is stored in PostgreSQL (`backend/db/schema_pg.sql`) and optionally broadcast to Slack via Incoming Webhooks.

---

## Architecture

```mermaid
flowchart TD
    Dev[Developer Opens PR / Merges to main] --> GHA[GitHub Actions in User Repo]
    GHA -->|POST /webhook/pr| API[FastAPI Backend]
    GHA -->|POST /webhook/merge| API
    GHA -->|POST /webhook/deploy-result| API

    API -->|review_pr| RA[Review Agent - Groq Llama 3.3 70B]
    RA -->|Comment & Approve| GH[GitHub REST API]
    RA -->|Log Verdict & Reasoning| DB[(PostgreSQL)]

    API -->|start_pipeline / on_deploy_result| PA[Promotion Agent - Groq Llama 3.3 70B]
    PA -->|workflow_dispatch: dev / staging / prod| GHA
    PA -->|Failure -> Query last good tag & redeploy| DB
    PA -->|Log Deployments & Rollbacks| DB
    PA -->|Alerts| Slack[Slack Incoming Webhook]

    UI[Dashboard SPA] -->|OAuth & REST API| API
```

### Auto-Installed Workflows

When you enable a repository, [`backend/repo_manager.py`](backend/repo_manager.py) installs three workflows from `backend/workflow_templates/` with `{AGENT_URL}` populated from `AGENT_PUBLIC_URL`:

| Workflow File | Trigger | Purpose |
|---|---|---|
| `.github/workflows/agentic_pr_review.yml` | `pull_request` (`opened`, `synchronize`, `reopened`) | Notifies `POST /webhook/pr` so `review_agent` reviews the PR |
| `.github/workflows/agentic_merge_notify.yml` | `push` on `main` (`paths-ignore: .github/workflows/**`) | Notifies `POST /webhook/merge` with `github.sha` to start `dev → staging → prod` |
| `.github/workflows/agentic_deploy.yml` | `workflow_dispatch` (`environment`, `image_tag`, `callback_url`) | Runs build/deploy steps in GitHub Actions and posts `success` or `failure` to `/webhook/deploy-result` |

> **Note:** `agentic_deploy.yml` ships with a customizable placeholder `Build and Deploy` step so any repository can test the full promotion/rollback flow immediately and later replace that step with Docker, Kubernetes, ECS, or SSH deployment commands.

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Backend API** | Python, FastAPI, Uvicorn |
| **LLM Inference** | Groq API (`llama-3.3-70b-versatile`) |
| **Authentication** | GitHub OAuth + `itsdangerous` signed HTTP-only session cookies (`7 days`) |
| **CI/CD Automation** | GitHub Actions (`pull_request`, `push`, `workflow_dispatch`) & GitHub REST API |
| **Database** | PostgreSQL (`psycopg2-binary`), local Docker (`postgres:15-alpine`) or managed Postgres |
| **Notifications** | Slack Incoming Webhooks (optional) |
| **Frontend** | Single-Page Application (`dashboard/index.html`) using Inter & JetBrains Mono |
| **Deployment** | Render Blueprint (`render.yaml`) |

---

## Project Structure

```text
Agentic PR Release/
├── backend/
│   ├── agent/
│   │   ├── prompts.py                 # System prompts & JSON schemas for review and promotion
│   │   ├── promotion_agent.py         # Staged dev -> staging -> prod promotion & rollback logic
│   │   └── review_agent.py            # PR diff evaluation, GitHub commenting, and approval
│   ├── db/
│   │   ├── schema.sql                 # SQLite reference schema
│   │   └── schema_pg.sql              # PostgreSQL schema (auto-applied on FastAPI startup)
│   ├── tools/
│   │   ├── db_tool.py                 # Postgres reads/writes for reviews, deployments, rollbacks
│   │   ├── deploy_tool.py             # GitHub workflow_dispatch trigger, rollback, optional health check
│   │   ├── github_tool.py             # GitHub REST helpers (diff, comment, label, approve, merge)
│   │   ├── slack_tool.py              # Slack Incoming Webhook sender
│   │   └── test_tools.py              # Tooling test helpers
│   ├── workflow_templates/
│   │   ├── agentic_pr_review.yml
│   │   ├── agentic_merge_notify.yml
│   │   └── agentic_deploy.yml
│   ├── .env.example                   # Environment variable template
│   ├── auth.py                        # GitHub OAuth flow & signed session management
│   ├── config.py                      # Environment configuration loader
│   ├── main.py                        # FastAPI app, lifespan DB init, webhook & API routes
│   ├── repo_manager.py                # Repo listing & GitHub Contents API workflow installer
│   └── requirements.txt
├── dashboard/
│   └── index.html                     # Landing page, Control Center, and Repo Dashboard SPA
├── docs/                              # Architecture notes and build logs
├── docker-compose.yml                 # Local PostgreSQL 15 container on port 5433
├── render.yaml                        # Render web service deployment configuration
└── LICENSE                            # MIT License
```

---

## Local Setup & Quickstart

### 1. Prerequisites

- Python 3.10+
- Docker & Docker Compose (for local PostgreSQL)
- A [Groq API Key](https://console.groq.com)
- A [GitHub OAuth App](https://github.com/settings/developers)
- *(Optional)* A public tunnel (e.g., ngrok) if you want GitHub Actions to reach your local server webhooks

### 2. Clone & Install Dependencies

```bash
git clone https://github.com/aman75verma/Agentic-PR-Release.git
cd "Agentic PR Release"

python -m venv venv
# Windows PowerShell:
.\venv\Scripts\Activate.ps1
# macOS/Linux:
# source venv/bin/activate

pip install -r backend/requirements.txt
```

### 3. Start PostgreSQL

```bash
docker-compose up -d
```

This starts `postgres:15-alpine` on port `5433` with database `auditlog` (`admin` / `password`) and mounts `backend/db/schema_pg.sql` automatically. FastAPI also executes `schema_pg.sql` on startup via its `lifespan` hook.

### 4. Configure Environment Variables

Copy `backend/.env.example` to `backend/.env` and fill in your credentials:

```env
GROQ_API_KEY=gsk_your_groq_api_key_here

GITHUB_CLIENT_ID=your_github_oauth_client_id
GITHUB_CLIENT_SECRET=your_github_oauth_client_secret

SESSION_SECRET=replace-with-a-random-secret
AGENT_PUBLIC_URL=http://localhost:8000

SLACK_WEBHOOK_URL=

DB_HOST=localhost
DB_PORT=5433
DB_NAME=auditlog
DB_USER=admin
DB_PASSWORD=password
```

In your GitHub OAuth App settings, set the **Authorization callback URL** to:
```text
http://localhost:8000/auth/github/callback
```
*(Or `<AGENT_PUBLIC_URL>/auth/github/callback` when deployed or tunneled.)*

### 5. Run the Server

```bash
uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000
```

Open **`http://localhost:8000`** in your browser to access the landing page and sign in with GitHub.

---

## Deploying to Render

This repository includes a [`render.yaml`](render.yaml) blueprint configured for Render's Python runtime:

- **Build Command:** `pip install -r backend/requirements.txt`
- **Start Command:** `uvicorn backend.main:app --host 0.0.0.0 --port $PORT`
- **Required Environment Variables (`sync: false` in `render.yaml`):**
  - `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` (e.g., Neon or Render PostgreSQL)
  - `GROQ_API_KEY`
  - `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET`
  - `SESSION_SECRET`
  - `AGENT_PUBLIC_URL` (set to your live Render URL, e.g., `https://agentic-backend.onrender.com`)
  - *(Optional)* `SLACK_WEBHOOK_URL`

Update your GitHub OAuth App callback URL to `<AGENT_PUBLIC_URL>/auth/github/callback` after deployment.

---

## API Reference

### Public & Webhook Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Serves the frontend SPA (`dashboard/index.html`) |
| `GET` | `/health` | Service health check |
| `GET` | `/auth/github/login` | Redirects to GitHub OAuth (`repo workflow read:user`) |
| `GET` | `/auth/github/callback` | Exchanges OAuth code, upserts user, sets signed session cookie |
| `POST` | `/webhook/pr` | Receives PR events (`{"pr_number", "repo"}`) and runs `review_agent` |
| `POST` | `/webhook/merge` | Receives merge events (`{"image_tag", "repo"}`) and starts promotion pipeline |
| `POST` | `/webhook/deploy-result` | Receives workflow callback (`{"repo", "environment", "image_tag", "status"}`) |

### Authenticated Endpoints (Session Cookie Required)

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/auth/me` | Returns authenticated user profile |
| `POST` | `/auth/logout` | Clears session cookie |
| `GET` | `/api/repos` | Lists user's public GitHub repositories with enabled status |
| `GET` | `/api/repos/enabled` | Lists repositories enabled by the user |
| `POST` | `/api/repos/enable` | Installs 3 workflow files into the repo and registers it in Postgres |
| `POST` | `/api/repos/disable` | Removes workflow files from the repo and unregisters it |
| `GET` | `/api/repos/{owner}/{repo}/stats` | Summary metrics (`total_reviews`, `total_deployments`, `total_rollbacks`, `success_rate`) |
| `GET` | `/api/repos/{owner}/{repo}/reviews` | Recent AI PR reviews for the repo |
| `GET` | `/api/repos/{owner}/{repo}/deployments` | Recent environment deployments for the repo |
| `GET` | `/api/repos/{owner}/{repo}/rollbacks` | Recent self-healing rollbacks and reasoning |

---

## Database Schema

Defined in [`backend/db/schema_pg.sql`](backend/db/schema_pg.sql):

- **`users`**: GitHub user identity and OAuth access token.
- **`enabled_repos`**: Per-user enabled repositories and workflow installation state.
- **`pr_reviews`**: PR number, verdict (`approved` / `changes_requested`), and LLM reasoning per repo.
- **`deployments`**: Environment (`dev` / `staging` / `prod`), `image_tag`, status (`deployed`, `smoke_test_passed`, `smoke_test_failed`, `rolled_back`), and `triggered_by`.
- **`rollbacks`**: Linked `deployment_id`, `reverted_to_tag`, and agent reasoning.

---

## License

This project is licensed under the [MIT License](LICENSE).

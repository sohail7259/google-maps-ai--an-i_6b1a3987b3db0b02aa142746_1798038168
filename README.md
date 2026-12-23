# GoTrip AI

> **Your Journey, Intelligently Planned.**  
> *An Intelligent Agent-Based Travel Planning and Road Trip Recommendation System.*

GoTrip AI is a full-stack, AI-powered travel planning web application that understands natural-language travel requests, retrieves verified geographical data via **Google Maps MCP**, generates personalized day-wise itineraries using **Google Agent Development Kit (ADK)**, supports conversational refinement, renders interactive maps, and lets authenticated users save and manage trips.

---

## Status Overview

> **Current Phase:** Milestone 1 (Project Foundation & Architecture Complete; M2–M5 Application Features Planned)  
> See [`docs/INTEGRATION_PLAN.md`](docs/INTEGRATION_PLAN.md) for what is implemented vs. planned across milestones.

---

## Fixed Technology Stack

| Component | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend** | Next.js, React, TypeScript, Tailwind CSS | Responsive web UI, interactive maps, chat & trip management |
| **Backend** | Python, FastAPI, Pydantic | REST API (`/api/v1`), request validation, orchestration |
| **AI Agent** | Google Agent Development Kit (ADK) | Natural-language understanding, follow-ups, itinerary generation & refinement |
| **Maps** | Google Maps MCP | Verified place discovery, coordinates, routes, distances, travel times |
| **Database** | PostgreSQL | Persistent storage for users, preferences, trips, itineraries, favorites, chats |
| **Tooling** | Google Antigravity, GitHub | Collaborative AI-assisted development and version control |

---

## Repository Structure

```text
.
├── AGENTS.md                     # Shared rules for all developers and AI agents
├── README.md                     # Project overview and setup guide (this file)
├── .gitignore                    # Git ignore rules for Python, Node.js, env, OS
├── .env.example                  # Shared environment variable reference
├── docs/                         # Authoritative architecture & planning documents
│   ├── PROJECT_CONTEXT.md
│   ├── requirements.md
│   ├── architecture.md
│   ├── api-contracts.md
│   ├── database.md
│   ├── design-system.md
│   ├── TEAM_RESPONSIBILITIES.md
│   └── INTEGRATION_PLAN.md
├── contracts/                    # Machine-readable API & JSON Schema contracts
│   ├── openapi.yaml
│   └── schemas/
├── backend/                      # FastAPI + Google ADK + Google Maps MCP + PostgreSQL
├── frontend/                     # Next.js + React + TypeScript + Tailwind CSS
└── infra/                        # Docker, CI/CD, and deployment configs (M5)
```

---

## Getting Started (Local Development Setup)

### Prerequisites

- **Python**: `3.11+`
- **Node.js**: `20.x LTS` (with `npm` or `pnpm`)
- **PostgreSQL**: `15+` (local installation or Docker container)
- **Git**: `2.40+`
- **Google API / Maps MCP Credentials**: Required for live AI & Maps features (M2+)

### 1. Clone the Repository

```bash
git clone <repository-url>
cd Go_Trip_AI
```

### 2. Create Your Milestone Branch

Never work directly on `main`. Checkout your assigned milestone branch:

```bash
git checkout -b m2/ai-agent-and-core   # Replace with your milestone branch (m1..m5)
```

### 3. Configure Environment Variables

Copy the templates and fill in local values (never commit `.env` files):

```bash
# Backend
cp backend/.env.example backend/.env

# Frontend
cp frontend/.env.example frontend/.env.local
```

### 4. Backend Environment Setup (Python / FastAPI)

```bash
cd backend
python -m venv .venv

# Windows (PowerShell)
.\.venv\Scripts\Activate.ps1
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

*(Backend server startup and database migrations will be wired in M3.)*

### 5. Frontend Environment Setup (Next.js / TypeScript)

```bash
cd frontend
npm install
```

*(Frontend pages and map components will be wired in M4.)*

---

## Development Workflow

1. **Read First:** Review `AGENTS.md`, `docs/TEAM_RESPONSIBILITIES.md`, and `docs/api-contracts.md`.
2. **Stay in Scope:** Work only on files and features assigned to your milestone.
3. **Contract-First:** Any API or schema change must be aligned with `contracts/openapi.yaml` and approved by the Team Leader.
4. **Verify Before PR:** Run relevant tests/linters, confirm no secrets are staged, and document changes in a Pull Request targeting `main` for Team Leader review.

---

## Team Milestones

- **M1 (Team Leader):** Requirement Analysis, System Architecture & Dev Environment Setup
- **M2:** AI Agent Integration (ADK + Maps MCP), Auth Logic & Core Trip Planning
- **M3:** Backend API Development & PostgreSQL Integration
- **M4:** Frontend Development & Interactive Map UI
- **M5:** Application Testing, Production Build & Deployment

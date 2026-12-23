# AGENTS.md — GoTrip AI Shared Development Rules

**Application:** GoTrip AI — *Your Journey, Intelligently Planned.*  
**Subtitle:** An Intelligent Agent-Based Travel Planning and Road Trip Recommendation System.

This file is the authoritative instruction set for all human developers and AI coding agents working on GoTrip AI across Milestones 1–5.

---

## 1. Fixed Technology Stack (Do Not Change)

| Layer | Approved Technology |
| :--- | :--- |
| **Frontend** | Next.js (App Router), React, TypeScript, Tailwind CSS |
| **Backend** | Python, FastAPI, Pydantic |
| **Database** | PostgreSQL |
| **AI Agent** | Google Agent Development Kit (ADK) |
| **Maps Integration** | Google Maps MCP |
| **IDE / Tooling** | Google Antigravity |
| **Version Control** | GitHub |

Replacing any technology in this table requires explicit Team Leader (M1) approval.

---

## 2. Authoritative Project References

Before modifying any code or creating new modules, inspect the repository and read:

1. `README.md`
2. `docs/PROJECT_CONTEXT.md`
3. `docs/requirements.md`
4. `docs/architecture.md`
5. `docs/api-contracts.md`
6. `docs/database.md`
7. `docs/design-system.md`
8. `docs/TEAM_RESPONSIBILITIES.md`
9. `docs/INTEGRATION_PLAN.md`
10. `contracts/openapi.yaml` and `contracts/schemas/*.json`

---

## 3. Milestone Ownership & Strict Boundaries

| Milestone | Owner | Scope |
| :--- | :--- | :--- |
| **M1** | Member 1 (Team Leader) | Requirement Analysis, System Architecture, Shared Contracts, and Dev Environment Setup |
| **M2** | Member 2 | AI Agent Integration (Google ADK), Google Maps MCP Integration, Authentication Business Logic, Onboarding & Core Trip-Planning Logic |
| **M3** | Member 3 | FastAPI Routes, PostgreSQL Models, Database Persistence, Auth API Integration, Server-Side Authorization |
| **M4** | Member 4 | Next.js Frontend Pages, Visual Components, Interactive Map Rendering, Frontend API Integration |
| **M5** | Member 5 | End-to-End & Integration Testing, Production Build, Docker/CI/CD & Deployment Verification |

### Rules for Every Developer & Agent

1. **Develop only your assigned milestone.** Never implement features owned by another milestone.
2. **Inspect before creating.** Check existing files and contracts before adding new modules.
3. **No duplicate implementations.** Do not create parallel auth systems, duplicate trip CRUD layers, or competing map clients.
4. **Preserve compatibility.** Follow `contracts/openapi.yaml`, `contracts/schemas/*.json`, and `docs/database.md`.
5. **Distinguish planned vs. implemented.** Do not document planned endpoints or UI features as implemented until verified.
6. **Verify dependencies.** Check `backend/requirements.txt`, `backend/pyproject.toml`, and `frontend/package.json` before adding packages.
7. **Keep code beginner-friendly.** Write modular, well-typed, single-responsibility functions with clear docstrings and comments explaining *why*.

---

## 4. AI & Google Maps Accuracy Rules

- **Verified Geographical Data Only:** All place IDs, coordinates (`lat`, `lng`), addresses, routes, distances, and travel durations MUST come from real Google Maps MCP tool results.
- **Never Fabricate Data:** Never invent place IDs, coordinates, routes, or travel times.
- **Costs vs. Facts:** Clearly distinguish estimated costs (`is_estimated: true`) from verified Google Maps facts.
- **Explicit Demo Mode:** Demo/simulated responses MUST carry `is_demo: true` in API payloads and display a clear **Demo Mode** badge in the UI.
- **Fail Transparently:** If Google Maps MCP or Google ADK fails or is unconfigured, return an explicit structured error (`ErrorResponse`) or explicitly labeled demo mode—never silently substitute fabricated results.

---

## 5. Security & Secrets Rules

- Store all secrets in `.env` / `.env.local` (never commit them).
- Only commit `.env.example` templates with placeholder values.
- Never hardcode API keys, database URLs, JWT secrets, or passwords in code or tests.
- Enforce server-side `user_id` ownership checks on all user-scoped database queries (`trips`, `favorites`, `conversations`, `user_preferences`).

---

## 6. GitHub Collaboration Rules

- **Never push directly to `main`.**
- **Never merge directly into `main` without Team Leader review.**
- Work only on your assigned milestone branch:
  - `m1/project-foundation`
  - `m2/ai-agent-and-core`
  - `m3/backend-api-and-db`
  - `m4/frontend-ui`
  - `m5/testing-and-deployment`
- Submit all work via Pull Request with a clear summary, test results, and handover checklist.

# 30-Day KT Plan

Daily learning log for the 30-day Knowledge Transfer with Taha. Each `day-XX/` folder contains that day's exercise.

**Start date:** 2026-05-04
**Final outcome:** A deployable cloud-hosted AI service on GCP Cloud Run + this repo as proof of work.

## Guiding principles

- Code quality and folder structure are top priority — every exercise is production-shaped, not throwaway.
- One commit per day, message format: `day-XX: <topic>`.
- Friday check-ins on Days 5, 10, 15, 20.
- Build cumulatively — Library API → Task Manager → Postgres-backed → Dockerised → Cloud Run → AI-augmented.

## Progress

### Week 1 — Flask, FastAPI & Pydantic Foundations
- [ ] Day 01 — Flask Fundamentals — Library Inventory API
- [ ] Day 02 — Flask Middleware — Auth-token check
- [ ] Day 03 — FastAPI Intro — Port Library API to async
- [ ] Day 04 — Pydantic v2 — User Profile schema
- [ ] Day 05 — **Check-in** — Flask vs FastAPI benchmark

### Week 2 — FastAPI Deep Dive & Project Structure
- [ ] Day 06 — FastAPI Deep Dive — Search Engine endpoint
- [ ] Day 07 — Dependency Injection — Logger dependency
- [ ] Day 08 — RESTful Design — Task Manager CRUD
- [ ] Day 09 — Folder Structure — Refactor Task Manager
- [ ] Day 10 — **Check-in** — Directory audit

### Week 3 — DevOps, Database & ORM
- [ ] Day 11 — Poetry & Dev Ops — Migrate to Poetry
- [ ] Day 12 — GitHub for Teams — PR + conflict resolution
- [ ] Day 13 — PostgreSQL Basics — Dockerised Postgres + 3-table schema
- [ ] Day 14 — SQLModel (ORM) — Connect Task Manager to Postgres
- [ ] Day 15 — **Check-in** — Pydantic ↔ SQLModel mapping audit

### Week 4 — Migrations, Webhooks, Websockets
- [ ] Day 16 — Alembic — Add Status column migration
- [ ] Day 17 — Webhooks — Payment provider receiver (HMAC)
- [ ] Day 18 — Websockets I — Stock price stream
- [ ] Day 19 — Websockets II — Real-time Chat Room
- [ ] Day 20 — **Check-in** — Demo Chat Room + Webhook

### Week 5 — Docker, GCP & Cloud Run
- [ ] Day 21 — Docker Mastery — Multi-stage production image
- [ ] Day 22 — GCP Introduction — Service account (least privilege)
- [ ] Day 23 — GCP Cloud Build — Build trigger pipeline *(detail-heavy day)*
- [ ] Day 24 — GCP Cloud Run I — Deploy Task Manager publicly
- [ ] Day 25 — GCP Cloud Run II — DB string in Secret Manager

### Week 6 — AI/ML Integration & Demo
- [ ] Day 26 — Vertex AI — Gemini prompt/response
- [ ] Day 27 — Structured AI — Sentiment JSON API
- [ ] Day 28 — Advanced — Chat History wrapper
- [ ] Day 29 — Final Integration — Voice-to-Task app
- [ ] Day 30 — **Demo Day** — Live end-to-end presentation

## Layout

```
kt-30day-plan/
├── README.md
├── .gitignore
└── day-01/ … day-30/    # one folder per day, with code + a NOTES.md
```

Each `day-XX/NOTES.md` should answer: what was the topic, what did I build, what tripped me up, what would I do differently.

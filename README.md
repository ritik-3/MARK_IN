# MARK_IN

**QR-based attendance system for training institutes.**

Replace manual roll-calls with fast, auditable QR scanning — session-aware, fraud-resistant, and SaaS-ready.

---

## What is MARK_IN?

MARK_IN is a QR-based attendance system designed for a single-branch training institute (~500 students). Students display a short-lived QR code on their phone; a scanner device reads it to mark attendance. The system validates schedules, prevents proxy attendance via device binding, and provides real-time reporting.

### Phased Rollout
- **Phase 1 (MVP):** [Trainer's phone as scanner → student app shows session QR](docs/03-flows/attendance-flow-iot.md)
- **Phase 2:** [Door IoT devices replace phone scanners](docs/03-flows/attendance-flow-iot.md#phase-2-door-iot-scanner)
- **Phase 3:** [Face scan as second factor for high-assurance classes](docs/03-flows/attendance-flow-iot.md#phase-3-face-scan-confirmation)

---

## Documentation Guide

Start with the [Index](docs/00-index/INDEX.md) for a checklist of all docs and their status.

### Reading Order

| # | Section | What You'll Find |
|---|---------|-----------------|
| 1 | [Project Brief](docs/01-brief/project-brief.md) | Scope, goals, stakeholders, success metrics |
| 2 | [Requirements](docs/02-requirements/) | PRD, BRD, FRD, NFRs, user roles |
| 3 | [Flows](docs/03-flows/) | User flows, attendance phases, QR token lifecycle, offline sync |
| 4 | [Architecture](docs/04-architecture/) | System overview, tech stack |
| 5 | [Data](docs/05-data/) | Entity model, field-level data dictionary |
| 6 | [API](docs/06-api/) | Full REST API contract with endpoints, errors, rate limits |
| 7 | [Security](docs/07-security/) | Privacy policy, threat model, device binding protocol |
| 8 | [Operations](docs/08-operations/) | SOPs, ops runbook, deployment checklist |
| 9 | [Testing](docs/09-testing/) | Test plan and acceptance criteria |
| 10 | [UI](docs/10-ui/) | Screen inventory |
| 11 | [Research](docs/11-research/) | Market research, competitor analysis |
| 99 | [Archive](docs/99-archive/) | Superseded early drafts (historical reference only) |

### Key Design Documents

- **How QR tokens work:** [qr-token-lifecycle.md](docs/03-flows/qr-token-lifecycle.md)
- **How device binding works:** [device-binding-protocol.md](docs/07-security/device-binding-protocol.md)
- **Full API surface:** [api-contract.md](docs/06-api/api-contract.md)
- **Data model & dictionary:** [data-model.md](docs/05-data/data-model.md) / [data-dictionary.md](docs/05-data/data-dictionary.md)

---

## Tech Stack (Summary)

| Layer | Technology |
|-------|-----------|
| Frontend | React + Vite (PWA), Tailwind CSS |
| Backend | Django 5.x + Django REST Framework |
| Database | PostgreSQL |
| Cache/Broker | Redis 7 |
| Background Jobs | Celery + Celery Beat |
| QR Scanner | html5-qrcode |
| Device Binding | WebCrypto API (ECDSA P-256) |
| Auth | JWT (SimpleJWT) |
| Reverse Proxy / Web Server | Nginx |
| Application Interface | Gunicorn (Django WSGI) |
| CI/CD | GitHub Actions |

See [tech-stack.md](docs/04-architecture/tech-stack.md) for full details and rationale.

---

## Project Status

**Phase:** Documentation (pre-development)
**MVP Target:** 1 month from development start

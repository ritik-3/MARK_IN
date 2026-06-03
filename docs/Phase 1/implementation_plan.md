# MARK_IN MVP: End-to-End Implementation Plan

> [!NOTE]
> This document serves as the master blueprint for the Phase 1 MVP of MARK_IN, authored from the perspective of the Principal Software Architect/CTO. It is designed to be handed directly to a development team for execution.

---

## Phase 0 — Foundation & Planning

### Goals
- **Primary:** Deliver a functional QR-based attendance system (MVP) in 1 month (4-6 sprints).
- **Operational:** Reduce attendance taking time per class by >50%.
- **Accuracy:** Achieve >=95% accuracy while eliminating proxy attendance via cryptographic device binding.

### Assumptions
- The training institute (DDA) has ~500 students and operates 10-15 concurrent classes.
- All trainers and students possess smartphones capable of running modern PWAs and accessing the camera.
- Intermittent connectivity in classrooms is expected and must be handled gracefully.

### Constraints
- **Time:** Strict 1-month timeline to MVP.
- **Resources:** Lean development team.
- **Hardware:** No custom hardware (IoT door scanners) in Phase 1. Must use existing trainer/student smartphones.

### Risks
- **Risk:** Students clearing browser data (IndexedDB) losing device binding. 
  - *Mitigation:* Explicit UX warnings and a streamlined admin reset flow.
- **Risk:** Poor camera quality on trainer devices slowing down scans. 
  - *Mitigation:* Use optimized `html5-qrcode` library with a generous 30s token window.

### Success Metrics
- 90% adoption rate across all classes within 3 months.
- Zero verified instances of proxy attendance.
- <1% error/correction rate requiring admin manual intervention.

### Team Structure & Methodology
- **Team:** 1 Tech Lead (Backend/Infra), 1 Frontend Engineer (React/PWA), 1 QA/Ops Engineer.
- **Methodology:** Lean Agile. 1-week sprints. Continuous Integration (CI).

---

## Phase 1 — Product Design

### User Roles
1. **Super Admin / Admin:** Manages institute operations, users, batches, and views global reports.
2. **Trainer:** Conducts classes, selects active sessions, and scans student QRs.
3. **Student:** Generates short-lived QR tokens to mark their own attendance.

### User Journeys
- **Student Journey:** Receives invite email -> Logs in -> Cryptographically binds device -> Views Dashboard -> Opens QR tab -> Shows auto-refreshing QR to trainer.
- **Trainer Journey:** Logs in -> Selects batch & active session -> Opens scanner -> Scans student QRs rapidly -> (If offline) syncs queue when back online.
- **Admin Journey:** Logs in -> Imports student CSV -> Assigns students to batches -> Sets schedule rules -> Views real-time attendance dashboard -> Exports reports.

### Acceptance Criteria & MVP Boundaries
- **In-Scope (MVP):** 
  - Core CRUD for Batches, Students, Schedules.
  - Device binding (ECDSA P-256).
  - PWA-based QR generation and scanning.
  - Offline scan queuing & sync.
- **Out-of-Scope (Non-MVP):** 
  - Geofencing.
  - Biometric/Face scanning.
  - Automated IoT door hardware.
  - Complex payroll/HR integrations.

---

## Phase 2 — System Architecture

### High-Level Architecture
MARK_IN utilizes a Modular Monolith backend serving three distinct React PWAs. 

```mermaid
graph TD
    subgraph Frontend Apps [PWAs deployed via CDN]
        S[Student PWA]
        T[Trainer Scanner PWA]
        A[Admin Web Portal]
    end

    subgraph Backend Infrastructure
        LB[Apache 2.4 mod_wsgi]
        API[Django 5.x REST API]
        DB[(PostgreSQL)]
        Redis[(Redis 7)]
        Celery[Celery Workers & Beat]
    end

    S -->|HTTPS / JWT| LB
    T -->|HTTPS / JWT| LB
    A -->|HTTPS / JWT| LB

    LB --> API
    API --> DB
    API --> Redis
    Celery --> Redis
    Celery --> DB
```

### Architectural Decisions
- **API:** Django REST Framework for rapid CRUD and strict serialization.
- **Auth:** JWT (15m access, 7d refresh) via SimpleJWT.
- **Device Binding:** WebCrypto API on the client, verified by Django on the backend.
- **Offline Sync:** IndexedDB in the Trainer PWA storing pending scan payloads, synchronized via background sync or manual trigger.
- **Session Auto-Generation:** Celery Beat wakes up daily, reads `Schedule` rules, ignores `Holiday` dates, and generates `Session` records.

---

## Phase 3 — Database Design

### Entity-Relationship Diagram

```mermaid
erDiagram
    USER ||--o| STUDENT : "has profile"
    STUDENT ||--o| DEVICE_BINDING : "has active"
    STUDENT ||--o{ STUDENT_BATCH : "enrolled in"
    BATCH ||--o{ STUDENT_BATCH : "contains"
    USER ||--o{ BATCH : "trains"
    BATCH ||--o{ SCHEDULE : "follows"
    BATCH ||--o{ SESSION : "has"
    SESSION ||--o{ SESSION_QR_TOKEN : "issues"
    STUDENT ||--o{ SESSION_QR_TOKEN : "requests"
    SESSION ||--o{ ATTENDANCE : "records"
    STUDENT ||--o{ ATTENDANCE : "has"
    USER ||--o{ AUDIT_LOG : "performed"
```

### Core Entities (Abridged for Implementation)
- **User:** `id (UUID)`, `email`, `password_hash`, `role`.
- **Student:** `id (UUID)`, `user_id (FK)`, `name`, `status`.
- **Batch:** `id (UUID)`, `name`, `trainer_user_id (FK)`.
- **Session:** `id (UUID)`, `batch_id (FK)`, `start_time`, `end_time`, `status (scheduled|active|closed)`.
- **DeviceBinding:** `id (UUID)`, `student_id (FK)`, `device_public_key`, `status`.
- **SessionQrToken:** `token (UUID)`, `session_id`, `student_id`, `used (bool)`, `expires_at`.
- **Attendance:** `id (UUID)`, `student_id`, `session_id`, `status (present|late|excused)`, `client_scan_id (UK - idempotency)`.

---

## Phase 4 — Security Design

### Threat Model & Mitigations
| Threat | Severity | Mitigation |
|--------|----------|------------|
| **Proxy Attendance (QR Sharing)** | High | ECDSA P-256 Device Binding. QRs can only be requested from the bound device. 30s token expiry renders screenshots useless. |
| **Token Replay** | High | `used` boolean flag on `SessionQrToken`. Enforced idempotency via `client_scan_id`. |
| **Offline Scan Manipulation** | Medium | Server verifies `scanned_at` timestamp. If clock skew > 5 mins compared to `server_received_at`, flag for admin review. |
| **Device Theft/Loss** | Medium | Admin reset workflow revokes the old public key instantly via `AuditLog` tracking. |

> [!IMPORTANT]
> The private key generated during Device Binding MUST use `extractable: false` in the WebCrypto API. It must never leave the student's hardware.

---

## Phase 5 — Backend Development Plan

Divide the monolithic Django backend into isolated apps:

1. **`apps.accounts`:** Custom User model, JWT Auth, Role management.
2. **`apps.device_binding`:** Handles `/bind`, `/challenge`, `/verify`, and `/reset`. 
   - *Dependencies:* `cryptography` python package for ECDSA validation.
3. **`apps.attendance`:** Core QR generation, scan validation engine, and Offline Sync endpoint.
   - *Validation Logic:* Strict 9-step check (Session active -> Token valid -> Token unused -> Binding matches -> Enrolled -> Idempotency -> Mark Used -> Determine Present/Late -> Save).
4. **`apps.scheduling`:** Batches, Schedules, and manual Sessions.
5. **`apps.reports`:** Analytics and CSV exports (Celery).
6. **`apps.audit`:** Append-only log tracking admin overrides and manual edits.

---

## Phase 6 — Student PWA Development Plan

### Screen Inventory
1. **Login:** Email/Password. Triggers Device Binding on first successful auth.
2. **Dashboard:** Displays batches, recent attendance %, and active sessions.
3. **QR Display (Active Session):** 
   - *Components:* Large QR Code, Countdown Timer, Refreshing Spinner.
   - *Logic:* Fetches token. Sets `setTimeout` for 25s to fetch next token. Seamlessly replaces QR.
   - *Error Handling:* If offline, shows "Offline - Cannot generate QR".

### State Management
- `Zustand` or React Context for User Role, JWT tokens, and active binding status.

---

## Phase 7 — Trainer Scanner PWA Development Plan

### Screen Inventory
1. **Dashboard:** List of assigned batches and today's sessions.
2. **Session Select:** Trainer explicitly clicks "Start Scanning" for a specific active session.
3. **Scanner View:**
   - *Components:* `html5-qrcode` camera viewport, success/fail toast overlay, offline queue counter.
   - *Logic:* On successful read -> Pause camera -> POST to API -> Play beep sound -> Resume camera.
4. **Offline Queue (Hidden/Settings):** Shows pending syncs. Auto-retries using `navigator.onLine`.

### IndexedDB Schema
- Table: `pending_scans`
- Schema: `{ id: UUID (client_scan_id), token, session_id, scanned_at, status: "pending" }`

---

## Phase 8 — Admin Portal Development Plan

### Screen Inventory
1. **Global Dashboard:** Today's stats (Sessions active, Students present).
2. **Student Directory:** Data grid. "Import CSV" button.
3. **Batch & Schedule Manager:** Form to assign trainers and define Cron-like schedule rules.
4. **Attendance Override:** Manual grid to change `absent` to `excused` or `present`. Forces admin to input a `reason` (saved to Audit Log).
5. **Emergency QR Generator:** Generates a printable QR for students without devices (bypasses device-binding check).

---

## Phase 9 — API Design

Follow strict REST principles under `/api/v1/`.

### Critical Endpoints (MVP Focus)
- `POST /auth/token`
- `POST /device/bind` | `POST /device/challenge` | `POST /device/verify`
- `POST /attendance/qr` (Response: `{qr_token, expires_at}`)
- `POST /attendance/scan` (Request: `{qr_token, session_id, scanned_at, client_scan_id}`)
- `GET /students` | `POST /students/import`
- `GET /batches` | `GET /sessions`

*Error Models:* Standardized to `{ code: "qr_expired", message: "...", details: {} }`.

---

## Phase 10 — Testing Strategy

- **Unit Testing (Pytest):** Focus heavily on the `apps.attendance` validation engine. Mock timers to test token expiry and overlap. Test ECDSA signature validation thoroughly.
- **Integration Testing:** Postman/Newman collections testing the full flow: Auth -> Bind -> QR -> Scan.
- **PWA Testing:** 
  - Mock the camera input for the Trainer app.
  - Test IndexedDB queuing by throttling network to offline in Cypress/Playwright, performing scans, and restoring network.
- **UAT:** Deploy to staging. Have 5 physical devices test scanning simultaneously to verify rate limits and idempotency.

---

## Phase 11 — DevOps & Deployment

- **Environment:** Ubuntu Linux VM or containerized via AWS ECS / DigitalOcean Apps.
- **Web Server:** Apache 2.4 with `mod_wsgi` (as required by legacy infrastructure constraints) or Gunicorn behind Nginx. 
- **CI/CD:** GitHub Actions.
  - *Workflow:* Lint (Ruff/ESLint) -> Test (Pytest) -> Build Vite Apps -> Collectstatic -> Deploy.
- **Monitoring:** Sentry for exception tracking (Frontend & Backend).
- **Backups:** Nightly pg_dump to S3.

---

## Phase 12 — Sprint Roadmap

| Sprint | Goal | Deliverables |
|--------|------|--------------|
| **Sprint 1** | Foundation & DB | Monorepo setup, Django models, Postgres config, JWT Auth. |
| **Sprint 2** | Security & Core API | Device Binding protocol, QR generation logic, Session CRUD. |
| **Sprint 3** | Admin & Background | Admin Portal (React), Celery Beat session generator, CSV imports. |
| **Sprint 4** | Student PWA | Student login, Device binding UI, Auto-refreshing QR screen. |
| **Sprint 5** | Trainer Scanner | Camera integration, Offline IndexedDB queue, Sync logic. |
| **Sprint 6** | Polish & UAT | End-to-end testing, bug fixing, rate limiting, production deployment. |

---

## Phase 13 — Production Readiness Review

> [!CAUTION]
> Do not launch without verifying the following:

- [ ] **Security:** ECDSA private keys are verified as `extractable: false`. Rate limits (Redis) are active.
- [ ] **Performance:** Postgres indexes exist on `(student_id, session_id)` for `Attendance`.
- [ ] **Data Integrity:** `client_scan_id` uniqueness constraint is enforced in DB.
- [ ] **Operations:** Celery beat is running and monitored. Sentry is capturing errors.
- [ ] **Recovery:** Automated DB backups are tested and restorable.

---
*End of Document. Awaiting approval to begin execution.*

# Architecture Overview

## Components

- **Student QR App (PWA):** Session QR display and device binding. See [qr-token-lifecycle.md](../03-flows/qr-token-lifecycle.md) and [device-binding-protocol.md](../07-security/device-binding-protocol.md).
- **Scanner App (PWA):** Phase 1 camera scanning, offline queue, and sync. See [attendance-flow-iot.md](../03-flows/attendance-flow-iot.md) and [offline-sync.md](../03-flows/offline-sync.md).
- **Door IoT Device (Phase 2+):** Fixed scanner at classroom entry. See [attendance-flow-iot.md](../03-flows/attendance-flow-iot.md).
- **Admin Web Portal:** Management and reporting. See [ui-screens.md](../10-ui/ui-screens.md).
- **API Service:** Authentication, scheduling, attendance logic. See [api-contract.md](../06-api/api-contract.md).
- **Database (PostgreSQL):** Stores users, students, device bindings, batches, schedules, sessions, QR tokens, attendance, audit logs. See [data-model.md](../05-data/data-model.md) and [data-dictionary.md](../05-data/data-dictionary.md).
- **Object Storage:** Report exports and logs (S3-compatible, signed URLs).
- **Redis:** Cache and Celery broker.
- **Celery Workers:** Background exports, session auto-generation, and token cleanup.
- **Web Server:** Apache 2.4 with mod_wsgi.

## Data Flow

1. Student logs in on a bound device and requests a short-lived session QR (30s lifetime).
2. Scanner device (Phase 1) or door IoT device (Phase 2+) reads the QR and sends it to the API.
3. API validates session, device binding, QR expiry, and enrollment, then records attendance.
4. Admin portal queries reports and audit logs.
5. Offline scans are synced when connectivity returns (Phase 1 scanner).
6. Report exports run as background Celery jobs and are stored for signed-URL download.
7. Session auto-generation runs via Celery beat based on Schedule rules.

## Deployment

- Web server: Apache 2.4 with mod_wsgi (daemon mode).
- App runtime: Django 5.x on Python 3.10 venv.
- Database: PostgreSQL (local VM).
- Cache/broker: Redis 7.
- Background jobs: Celery workers + Celery beat.
- Frontend hosting: static hosting + CDN.
- TLS: Let's Encrypt certificates.
- Health check: `/api/v1/healthz` endpoint.
- Monitoring: uptime, error rates, scan latency, sync backlog.

## Key Cross-References

| Area | Document |
|------|----------|
| Data model | [data-model.md](../05-data/data-model.md) |
| Field definitions | [data-dictionary.md](../05-data/data-dictionary.md) |
| API endpoints | [api-contract.md](../06-api/api-contract.md) |
| Device binding | [device-binding-protocol.md](../07-security/device-binding-protocol.md) |
| QR lifecycle | [qr-token-lifecycle.md](../03-flows/qr-token-lifecycle.md) |
| Offline sync | [offline-sync.md](../03-flows/offline-sync.md) |
| Security & privacy | [security-privacy.md](../07-security/security-privacy.md) |
| Threat model | [threat-model.md](../07-security/threat-model.md) |
| Tech stack | [tech-stack.md](./tech-stack.md) |
| Project structure | [project-structure.md](./project-structure.md) |
| User roles | [user-roles-permissions.md](../02-requirements/user-roles-permissions.md) |

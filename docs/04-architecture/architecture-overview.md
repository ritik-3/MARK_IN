# Architecture Overview

## Components
- Student QR App (PWA): session QR display and device binding.
- Scanner App (PWA): Phase 1 camera scanning and offline queue.
- Door IoT Device (Phase 2+): fixed scanner at classroom entry.
- Admin Web Portal: management and reporting.
- API Service: authentication, scheduling, attendance logic.
- Database: stores users, students, device bindings, sessions, session QR tokens, attendance.
- Object Storage: optional for exports and logs.
- Redis: cache and Celery broker.
- Celery Workers: background exports and scheduled jobs.
- Web Server: Apache 2.4 with mod_wsgi.

## Data Flow
1. Student logs in on a bound device and requests a short-lived session QR.
2. Scanner device (Phase 1) or door IoT device (Phase 2+) reads the QR and sends it to the API.
3. API validates session, device binding, and QR expiry, then records attendance.
4. Admin portal queries reports and logs.
5. Offline scans are synced when connectivity returns (Phase 1).
6. Report exports run as background jobs and are stored for download.

## Deployment
- Web server: Apache 2.4 with mod_wsgi (daemon mode).
- App runtime: Django 5.x on Python 3.10 venv.
- Database: PostgreSQL (local VM).
- Cache/broker: Redis 7.
- Background jobs: Celery workers + Celery beat.
- Frontend hosting: static hosting + CDN.
- TLS: Let's Encrypt certificates.
- Health check: /healthz endpoint.
- Monitoring for uptime, errors, and scan latency.

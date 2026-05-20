# Architecture Overview

## Components
- Trainer Scanner App (PWA): camera scanning and offline queue.
- Admin Web Portal: management and reporting.
- API Service: authentication, scheduling, attendance logic.
- Database: stores users, students, sessions, attendance.
- Object Storage: optional for exports and logs.
- Redis: cache and Celery broker.
- Celery Workers: background exports and scheduled jobs.
- Web Server: Apache 2.4 with mod_wsgi.

## Data Flow
1. Trainer logs in and selects session.
2. Scanner reads QR and sends token to API.
3. API validates session and records attendance.
4. Admin portal queries reports and logs.
5. Offline scans are synced when connectivity returns.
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

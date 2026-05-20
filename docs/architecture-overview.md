# Architecture Overview

## Components
- Trainer Scanner App (PWA): camera scanning and offline queue.
- Admin Web Portal: management and reporting.
- API Service: authentication, scheduling, attendance logic.
- Database: stores users, students, sessions, attendance.
- Object Storage: optional for exports and logs.

## Data Flow
1. Trainer logs in and selects session.
2. Scanner reads QR and sends token to API.
3. API validates session and records attendance.
4. Admin portal queries reports and logs.
5. Offline scans are synced when connectivity returns.

## Deployment
- Web apps hosted on CDN or static hosting.
- API hosted on cloud app service.
- Database hosted on managed relational DB.
- Monitoring for uptime, errors, and scan latency.

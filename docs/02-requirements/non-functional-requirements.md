# Non-Functional Requirements (NFR)

## Performance
- Scan-to-confirm latency <= 1-2 seconds.
- Dashboard pages load <= 2 seconds under normal load.
- Report generation <= 2 seconds for standard date ranges.

| Metric | Current | Target | Percentile |
|--------|---------|--------|------------|
| Scan latency | N/A (manual) | <= 1.5s | p95 |
| Dashboard load | N/A | <= 2s | p50 |
| Report generation | N/A | <= 2s | p50 |

## Availability
- Cloud service uptime target >= 99.5%.
- Offline mode ensures scans can be recorded even without connectivity.
- Sync backlog should tolerate at least one day of offline usage.

## Reliability
- Attendance writes are atomic and idempotent (no duplicates on sync).
- Daily database backups with verified restore process.
- Offline cache is durable until successful sync.

## Scalability
- Support >= 500 students and 10-15 concurrent classes at launch.
- Design for 10x growth with horizontal scaling of API services.

## Usability
- One-tap scan workflow with clear success/error feedback.
- Mobile-first UI for students and scanner devices; responsive admin UI.
- Minimal training required for trainers and admins.

## Observability
- Log all scans, edits, sync events, and errors.
- Metrics: scan latency, sync lag, error rates, and uptime.
- Alerts for abnormal drops in scans or repeated sync failures.

## Security and Privacy
- HTTPS for all traffic.
- Access controlled by role and batch assignment.
- Data encrypted at rest for sensitive fields.

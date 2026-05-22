# Incident Response

## Principles
- Prioritize student safety, data integrity, and uptime.
- Preserve audit evidence.
- Communicate clearly with stakeholders.

## Suspected Proxy Attendance
1. Identify anomaly in audit logs or reports.
2. Freeze corrections for affected sessions.
3. Review device bindings and scan timestamps.
4. Escalate to admin lead with summary.
5. Record outcome in AuditLog.

## Data Breach Suspected
1. Disable affected accounts or tokens.
2. Rotate secrets and revoke tokens.
3. Export relevant logs and secure evidence.
4. Notify leadership and legal counsel.
5. Start incident postmortem after containment.

## Service Outage
1. Check /healthz and infrastructure status.
2. Restart services in order: Apache, Redis, Celery, app.
3. Enable scanner offline mode if needed.
4. Communicate ETA to admins.
5. Record outage duration and root cause.

## Audit Log Investigation
1. Filter by actor_user_id, entity_type, and date range.
2. Review old_values and new_values for suspicious edits.
3. Preserve logs and export summary.
4. File internal report with recommended actions.

## Post-Incident Review
- Document timeline, impact, and fixes.
- Add follow-up tasks to prevent recurrence.

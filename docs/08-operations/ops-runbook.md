# Ops Runbook

## Alerts
- API error rate spike (5xx > 2% for 5 minutes).
- Scan latency > 2 seconds for 10 minutes.
- Redis down or Celery queue backlog > 500.
- Database connection errors > 1% for 5 minutes.
- /healthz endpoint not returning 200.

## Restart Steps
1. Restart Apache and mod_wsgi.
2. Restart Django app service if applicable.
3. Restart Redis.
4. Restart Celery workers and Celery beat.
5. Verify /healthz and basic login.

## Commands (Ubuntu + systemd + Apache)
- Apache: `sudo systemctl restart apache2`
- Redis: `sudo systemctl restart redis-server`
- Celery worker: `sudo systemctl restart mark_in-celery`
- Celery beat: `sudo systemctl restart mark_in-celery-beat`
- Django app (if separate): `sudo systemctl restart mark_in-web`

## Log Rotation
- Use logrotate for `/var/log/apache2/*.log` and `/var/log/mark_in/*.log`.
- Rotate daily, keep 14 days, compress after 1 day.

## Backup Verification
- Nightly `pg_dump` to offsite storage.
- Weekly restore test to a staging database.
- Record restore time and success in an ops log.

## Database Connection Pool Troubleshooting
- Check active connections: `SELECT count(*) FROM pg_stat_activity;`
- Identify long-running queries: `SELECT pid, now() - query_start AS duration, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY duration DESC;`
- If pool is saturated, scale workers down temporarily and investigate slow queries.

## Log Paths (VM)
- Apache access log: /var/log/apache2/access.log
- Apache error log: /var/log/apache2/error.log
- Django app logs: /var/log/mark_in/app.log
- Celery worker log: /var/log/mark_in/celery.log
- Celery beat log: /var/log/mark_in/celery-beat.log

## Quick Checks
- Database connectivity test.
- Redis ping check.
- Scan API test with a sample token.
- Device binding endpoint test.
- Session QR issuance test.
- Export generation test.

## Escalation
- If errors persist > 30 minutes, notify the tech lead.
- If data loss is suspected, initiate incident response procedure.

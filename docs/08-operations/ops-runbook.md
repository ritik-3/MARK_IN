# Ops Runbook

## Alerts
- API error rate spike (5xx > 2% for 5 minutes).
- Scan latency > 2 seconds for 10 minutes.
- Redis down or Celery queue backlog > 500.
- Database connection errors > 1% for 5 minutes.
- `/api/v1/healthz` endpoint not returning 200.

## Restart Steps
1. Check Nginx configuration with `sudo nginx -t`.
2. Restart/reload Nginx if required.
3. Restart Gunicorn application service.
4. Restart Redis if required.
5. Restart Celery workers and Celery Beat if required.
6. Verify `/api/v1/healthz`, login, and a controlled scan test.

## Commands (Ubuntu + systemd + Nginx)
- Nginx config test: `sudo nginx -t`
- Nginx reload: `sudo systemctl reload nginx`
- Nginx restart: `sudo systemctl restart nginx`
- Gunicorn: `sudo systemctl restart mark_in-gunicorn`
- Redis: `sudo systemctl restart redis-server`
- Celery worker: `sudo systemctl restart mark_in-celery`
- Celery Beat: `sudo systemctl restart mark_in-celery-beat`

Service names are illustrative and must match the actual systemd unit files created during deployment.

## Log Rotation
- Use logrotate for Nginx logs (commonly `/var/log/nginx/*.log`) and application logs under `/var/log/mark_in/`.
- Rotate daily, retain 14 days, and compress older logs according to the institute's retention policy.

## Backup Verification
- Nightly `pg_dump` to offsite storage.
- Weekly restore test to a staging database.
- Record restore time and success in an ops log.

## Database Connection Troubleshooting
- Check active connections: `SELECT count(*) FROM pg_stat_activity;`
- Identify long-running queries: `SELECT pid, now() - query_start AS duration, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY duration DESC;`
- If connection capacity is exhausted, inspect worker concurrency, transaction duration, and slow queries before changing process counts.

## Log Paths (VM)
- Nginx access log: `/var/log/nginx/access.log`
- Nginx error log: `/var/log/nginx/error.log`
- Gunicorn/Django application logs: deployment-configured paths under `/var/log/mark_in/`
- Celery worker log: deployment-configured path under `/var/log/mark_in/`
- Celery Beat log: deployment-configured path under `/var/log/mark_in/`

## Quick Checks
- Nginx configuration test.
- Nginx and Gunicorn service health.
- Database connectivity test.
- Redis ping check.
- API health endpoint test.
- Scanner API test with a controlled test token.
- Device binding endpoint test.
- Session QR issuance test.
- Export generation test.

## Escalation
- If errors persist > 30 minutes, notify the tech lead.
- If data loss is suspected, initiate the incident response procedure.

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

# Deployment Checklist

## Pre-Deploy
1. Provision hosting, domain, and HTTPS.
2. Install and configure Nginx as the reverse proxy and static-file server.
3. Configure Gunicorn as the Django WSGI application server, managed by systemd.
4. Create the production database and configure automated backups.
5. Configure environment variables and secrets.
6. Configure firewall rules so Gunicorn is reachable only through a protected Unix socket or loopback interface.

## Deploy
7. Build and publish frontend assets.
8. Run database migrations.
9. Run Django collectstatic where applicable and configure Nginx static-file paths.
10. Start/verify Redis, Celery workers, and Celery Beat.
11. Start/verify Gunicorn and validate the Nginx upstream configuration.
12. Configure structured logging and monitoring.

## Post-Deploy Verification
13. Create admin accounts and roles.
14. Import initial student data.
15. Verify device binding flow for a test student.
16. Verify session QR issuance for a test student.
17. Test scanner PWA on target devices.
18. Verify `/api/v1/healthz` returns HTTP 200 through Nginx.
19. Verify HTTPS redirect, certificate renewal, static asset delivery, and API proxying.

## Rollout
20. Perform pilot rollout and validate KPIs.
21. Enable full rollout after operational sign-off.

## Rollback Notes
- Keep the previous application release available for rollback.
- Apply database migrations using backward-compatible rollout practices wherever possible.
- If a migration fails, follow the documented database recovery procedure; do not automatically restore a database snapshot without assessing data written after the snapshot.
- If scanning or API requests fail, preserve locally queued scanner events and pause new sessions until service health is restored.

# Deployment Checklist

## Pre-Deploy
1. Provision hosting and domain with HTTPS. (30-60 min)
2. Configure Apache vhost and mod_wsgi daemon settings. (20 min)
3. Create production database and backups. (20 min)
4. Configure environment variables and secrets. (15 min)

## Deploy
5. Run database migrations. (10 min)
6. Start Redis and Celery services (workers + beat). (10 min)
7. Set up logging and monitoring. (20 min)

## Post-Deploy Verification
8. Create admin accounts and roles. (10 min)
9. Import initial student data. (30-60 min)
10. Verify device binding flow for a test student. (10 min)
11. Verify session QR issuance for a test student. (10 min)
12. Test scanner app on target devices. (20 min)
13. Verify /healthz endpoint returns 200. (5 min)

## Rollout
14. Perform pilot rollout and validate KPIs. (1-2 weeks)
15. Enable full rollout.

## Rollback Notes
- If migrations fail: restore the last database snapshot and redeploy.
- If scans fail: switch scanner devices to offline mode and pause new sessions.

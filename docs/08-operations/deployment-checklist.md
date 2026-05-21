# Deployment Checklist

- [ ] Provision hosting and domain with HTTPS.
- [ ] Configure Apache vhost and mod_wsgi daemon settings.
- [ ] Create production database and backups.
- [ ] Configure environment variables and secrets.
- [ ] Run database migrations.
- [ ] Start Redis and Celery services (workers + beat).
- [ ] Set up logging and monitoring.
- [ ] Create admin accounts and roles.
- [ ] Import initial student data.
- [ ] Verify device binding flow for a test student.
- [ ] Verify session QR issuance for a test student.
- [ ] Test scanner app on target devices.
- [ ] Verify /healthz endpoint returns 200.
- [ ] Perform pilot rollout and validate KPIs.
- [ ] Enable full rollout.

# Tech Stack

## Frontend
- Student QR PWA: React + Vite, WebCrypto device binding, and Tailwind CSS.
- Scanner PWA: React + Vite, html5-qrcode, and Tailwind CSS.
- Admin portal: React + Vite with a component library (e.g., Radix UI).
- State and data: TanStack Query for API caching.

## Backend
- API: Django with Django REST Framework.
- Auth: JWT access tokens + refresh tokens (SimpleJWT).
- Application server: Gunicorn serving Django WSGI.
- Validation: DRF serializers.
- CORS: django-cors-headers.
- Config: django-environ.
- Security: django-axes.
- Audit: django-auditlog.
- Rate limiting: django-ratelimit.

## Database
- PostgreSQL (primary relational store).
- Django ORM with migrations.

## Storage and Exports
- Object storage for report exports (S3-compatible).
- Signed URLs for secure download.

## QR and Media
- QR scan: html5-qrcode for camera scanning.
- QR generate: qrcode library for short-lived session tokens.

## Hosting and Infrastructure
- Reverse proxy and static frontend server: Nginx.
- Application runtime: Django 5.x on Python 3.10 virtual environment.
- WSGI process manager: Gunicorn.
- Nginx proxies dynamic API requests to Gunicorn over a protected local socket or loopback interface.
- Nginx serves built frontend assets and Django static/media assets where appropriate.
- PostgreSQL (local VM or managed service).
- Redis 7 for cache and Celery broker.
- Celery workers + Celery Beat for background jobs.
- HTTPS via Let's Encrypt certificates, with TLS termination at Nginx.

## CI/CD
- GitHub Actions for build, test, deploy.
- Environment-based deployments (dev, staging, prod).

## Observability
- Logs: structured JSON logs to a centralized sink.
- Errors: Sentry for frontend and backend.
- Metrics: uptime and response-time monitoring.
- Metrics export: django-prometheus.
- Nginx access/error logs and Gunicorn application logs should be collected and correlated using request IDs.

## Background Jobs and Caching
- Jobs: Celery.
- Scheduler: django-celery-beat.
- Broker/cache: Redis.

## Testing
- Unit tests: Vitest (frontend) and pytest-django (backend).
- Test data: factory-boy and faker.
- Integration tests: Playwright for scanner flows.

## Rationale
- PWA enables fast rollout without app stores.
- Django + DRF aligns with team experience and speeds delivery.
- PostgreSQL + Django ORM provides a stable, well-known backend stack.
- Nginx provides reverse proxy, TLS termination, static asset delivery, and request handling; Gunicorn runs the Django application processes behind it.

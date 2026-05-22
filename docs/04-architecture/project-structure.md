# Project Structure (Monorepo, Modular Monolith)

This structure keeps a single backend service with clear domain boundaries, while supporting multiple frontend apps and shared UI code.

Note: This is a pre-development blueprint. The directories listed below do not exist yet and will be created during project initialization. See [deployment-checklist.md](../08-operations/deployment-checklist.md) for setup steps.

---

## Root Layout

```text
MARK_IN/
  README.md
  package.json
  pnpm-workspace.yaml
  docker-compose.yml
  .env.example
  .gitignore
  .github/
    workflows/
      ci.yml

  apps/
    student-pwa/
    scanner-pwa/
    admin-portal/
    backend/

  shared/
    ui/
    types/
    schemas/
    config/

  infra/
    docker/
    apache/
    env/
    scripts/

  ops/
    monitoring/
    runbooks/
    migration/

  docs/
    00-index/
    01-brief/
    02-requirements/
    03-flows/
    04-architecture/
    05-data/
    06-api/
    07-security/
    08-operations/
    09-testing/
    10-ui/
    11-research/
    99-archive/
```

---

## apps/ (Product Applications)

### apps/student-pwa/
React + Vite PWA for student QR display.

```text
  apps/student-pwa/
    public/
    src/
      assets/
      components/
      pages/
      hooks/
      services/        # API calls
      state/           # app state
      utils/
      styles/
    tests/
    index.html
    vite.config.ts
    package.json
    tsconfig.json
  ```

### apps/scanner-pwa/
React + Vite PWA for scanning QR codes.

```text
  apps/scanner-pwa/
    public/
    src/
      assets/
      components/
      pages/
      scanner/         # camera + QR logic
      services/
      state/
      utils/
      styles/
    tests/
    index.html
    vite.config.ts
    package.json
    tsconfig.json
  ```

### apps/admin-portal/
Custom admin dashboard and reporting UI.

```text
  apps/admin-portal/
    public/
    src/
      assets/
      components/
      pages/
      layouts/
      services/
      state/
      utils/
      styles/
    tests/
    index.html
    vite.config.ts
    package.json
    tsconfig.json
  ```

---

## apps/backend/ (Modular Monolith)

Django + DRF backend with domain apps and a central API router.

```text
  apps/backend/
    manage.py
    pyproject.toml
    requirements.txt
    config/
      settings/
        base.py
        dev.py
        prod.py
      urls.py
      wsgi.py
      asgi.py

    apps/
      api/             # central /api/v1 router
        urls.py
        routers.py
        permissions.py

      accounts/
      attendance/
      scheduling/
      device_binding/
      qr_tokens/
      reports/
      audit/
      notifications/

    common/
      permissions/
      middleware/
      utils/
      validators/

    static/
    templates/
    tests/
  ```

  - Django admin lives inside the backend domain apps (admin.py) and is intended for internal ops.
  - Use a single dependency source of truth: prefer pyproject.toml, otherwise keep requirements.txt only.

---

## shared/ (Monorepo Shared Packages)

Shared code used across React apps.

```text
  shared/
    ui/
      src/
        components/
        tokens/         # design tokens
        styles/
      package.json
      tsconfig.json

    types/
      src/
        api/
        entities/
      package.json
      tsconfig.json

    schemas/
      src/
        validation/
      package.json
      tsconfig.json

    config/
      tailwind/
        tailwind.config.js
      eslint/
      prettier/
```

---

## infra/ (Infrastructure and Deployment)

```text
  infra/
    docker/
      Dockerfile.backend
      Dockerfile.frontend
    apache/
      vhost.conf
    env/
      prod.env
      staging.env
    scripts/
      migrate.sh
      collectstatic.sh
```

---

## ops/ (Operational Docs and Tools)

```text
  ops/
    monitoring/
    runbooks/
    migration/
```

---

## Root-Level Dev Conveniences

- docker-compose.yml: local Postgres + Redis + Celery
- pnpm-workspace.yaml: monorepo workspace config
- package.json: workspace scripts and shared tooling

---

## Notes

- Monorepo workspace makes shared UI and types easy to consume:
  - import { PrimaryButton } from "@mark-in/ui"
  - import { SessionQrToken } from "@mark-in/types"
- Backend remains a single service but with clear module boundaries for future split.
- Central API router keeps /api/v1 consistent and easy to version.

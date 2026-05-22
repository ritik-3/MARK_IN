# Documentation Checklist

Use this checklist to track required docs for the QR attendance project. Mark items as you complete them.

## Required

- [x] [project-brief.md](../01-brief/project-brief.md) - Project scope, goals, stakeholders, and success metrics.
- [x] [brd.md](../02-requirements/brd.md) - Business requirements, constraints, and success criteria.
- [x] [prd.md](../02-requirements/prd.md) - Product requirements and prioritized feature scope.
- [x] [frd.md](../02-requirements/frd.md) - Functional requirements and acceptance criteria.
- [x] [non-functional-requirements.md](../02-requirements/non-functional-requirements.md) - Performance, availability, security, and privacy needs.
- [x] [user-roles-permissions.md](../02-requirements/user-roles-permissions.md) - Role definitions and access rules.
- [x] [user-flows.md](../03-flows/user-flows.md) - End-to-end flows for scan, exceptions, and corrections.
- [x] [attendance-flow-iot.md](../03-flows/attendance-flow-iot.md) - Phased flow (Phase 1 scanner, Phase 2 door IoT, Phase 3 face scan).
- [x] [ui-screens.md](../10-ui/ui-screens.md) - Screen list or wireframe references with intent.
- [x] [design-system.md](../10-ui/design-system.md) - Complete UI/UX design rules, colors, fonts, and styling direction.
- [x] [data-model.md](../05-data/data-model.md) - Entities, relationships, and key constraints.
- [x] [data-dictionary.md](../05-data/data-dictionary.md) - Field definitions, formats, and validation rules.
- [x] [api-contract.md](../06-api/api-contract.md) - Endpoints, request/response schemas, and error codes.
- [x] [architecture-overview.md](../04-architecture/architecture-overview.md) - Components, data flow, and deployment diagram.
- [x] [tech-stack.md](../04-architecture/tech-stack.md) - Chosen technologies and rationale.
- [x] [project-structure.md](../04-architecture/project-structure.md) - Monorepo layout, app boundaries, and shared packages.
- [x] [security-privacy.md](../07-security/security-privacy.md) - Token rules, access control, logging, and retention.
- [x] [threat-model.md](../07-security/threat-model.md) - Risks, mitigations, and residual risk notes.
- [x] [offline-sync.md](../03-flows/offline-sync.md) - Offline queueing, sync, and dedup rules.
- [x] [qr-token-lifecycle.md](../03-flows/qr-token-lifecycle.md) - QR token format, lifetime, auto-refresh, scan validation order.
- [x] [device-binding-protocol.md](../07-security/device-binding-protocol.md) - ECDSA P-256 key protocol, binding/verification flows, admin reset.
- [x] [operational-sops.md](../08-operations/operational-sops.md) - Trainer/admin procedures and edge cases.
- [x] [testing-plan.md](../09-testing/testing-plan.md) - Test scenarios, device matrix, and acceptance tests.
- [x] [deployment-checklist.md](../08-operations/deployment-checklist.md) - Environments, secrets, migrations, and go-live steps.

## Optional (Use If Needed)

- [ ] [adr-log.md](../04-architecture/adr-log.md) - Architecture decision records index.
- [ ] [analytics-metrics.md](../05-data/analytics-metrics.md) - KPIs, dashboards, and reporting definitions.
- [ ] [integration-plan.md](../04-architecture/integration-plan.md) - External system integrations and data exchange.
- [ ] [migration-plan.md](../05-data/migration-plan.md) - Legacy data import and cutover steps.
- [x] [ops-runbook.md](../08-operations/ops-runbook.md) - Alerts, restarts, and log locations for operations.
- [ ] [support-playbook.md](../08-operations/support-playbook.md) - Support workflows and escalation paths.
- [ ] [release-notes.md](../01-brief/release-notes.md) - Versioned changes for stakeholders.
- [ ] [error-codes.md](../06-api/error-codes.md) - API error codes and user actions.
- [ ] [rate-limiting.md](../06-api/rate-limiting.md) - Rate limit policy and headers.
- [ ] [incident-response.md](../08-operations/incident-response.md) - Incident response playbooks.

## Research & Archives

- [x] [MARK_IN_Research.md](../11-research/MARK_IN_Research.md) - Deep-dive research document for MarkIn project.
- [x] [NFR_SecurityPrivacy_Threat_Model.md](../07-security/NFR_SecurityPrivacy_Threat_Model.md) - Research compilation (see header for current doc pointers).
- [x] [FRD_BRD.md](../99-archive/FRD_BRD.md) - ⚠️ Archived early draft — see `02-requirements/` for current specs.

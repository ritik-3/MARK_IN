# Threat Model

## Assets
- Student identities and attendance records.
- QR tokens and session schedules.
- Admin credentials and audit logs.

## Attackers
- Students attempting proxy attendance.
- Rogue or careless scanners.
- External attackers seeking data or disruption.
- Device thieves with access to cached scans.

## Threats and Mitigations
- Proxy attendance via QR sharing.
  - Mitigation: short-lived session QR, device binding, duplicate scan blocking, Phase 3 face scan.
- Replay of old scans.
  - Mitigation: short-lived QR expiry, session validation, and idempotent record keys.
- Clock tampering during offline scans.
  - Mitigation: compare device timestamps with server time on sync.
- Duplicate sync submissions.
  - Mitigation: unique keys per student+session and dedup on server.
- Unauthorized access to records.
  - Mitigation: role-based access, MFA for admins, short sessions.
- Data breach via API or storage.
  - Mitigation: TLS, encryption at rest, input validation, least privilege.
- Denial of service on scan API.
  - Mitigation: rate limiting and offline capture fallback.

## Risk Ratings (Qualitative)
- Proxy attendance: High likelihood, high impact.
- Data leakage: Medium likelihood, high impact.
- Admin misuse: Low-medium likelihood, high impact.
- Downtime: Low likelihood, medium impact.

## Residual Risks
- In-person QR sharing may still occur without stronger verification.
- Offline data exposure if a device is stolen before sync.
- Social engineering of admin accounts.

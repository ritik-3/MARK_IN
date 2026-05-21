# Testing Plan

## Unit Tests
- Token validation and session checks.
- Duplicate scan prevention.
- Role-based access rules.
- Device binding enforcement and reset.

## Integration Tests
- End-to-end scan flow (online).
- Short-lived QR issuance and expiry.
- Offline queue and sync.
- Admin edits and audit logs.

## Security Tests
- Auth required for protected endpoints.
- Role-based access checks for trainer vs admin.
- Rate limit on scan endpoint.
- Replay and duplicate scan rejection.
- Clock skew handling for offline scans.

## Device Matrix
- Android Chrome (scanner).
- iOS Safari (scanner).
- Android Chrome (student QR).
- iOS Safari (student QR).
- Desktop Chrome (admin).

## Acceptance Tests
- Attendance recorded within 2 seconds.
- Scans outside session rejected.
- Device binding blocks login on an unbound device.
- Expired session QR is rejected.
- Reports export successfully.
- Offline scans sync without duplication.

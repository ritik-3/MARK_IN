# Testing Plan

## Unit Tests
- Token validation and session checks.
- Duplicate scan prevention.
- Role-based access rules.

## Integration Tests
- End-to-end scan flow (online).
- Offline queue and sync.
- Admin edits and audit logs.

## Security Tests
- Auth required for protected endpoints.
- Role-based access checks for trainer vs admin.
- Rate limit on scan endpoint.
- Replay and duplicate scan rejection.
- Clock skew handling for offline scans.

## Device Matrix
- Android Chrome (trainer).
- iOS Safari (trainer).
- Desktop Chrome (admin).

## Acceptance Tests
- Attendance recorded within 2 seconds.
- Scans outside session rejected.
- Reports export successfully.
- Offline scans sync without duplication.

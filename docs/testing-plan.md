# Testing Plan

## Unit Tests
- Token validation and session checks.
- Duplicate scan prevention.
- Role-based access rules.

## Integration Tests
- End-to-end scan flow (online).
- Offline queue and sync.
- Admin edits and audit logs.

## Device Matrix
- Android Chrome (trainer).
- iOS Safari (trainer).
- Desktop Chrome (admin).

## Acceptance Tests
- Attendance recorded within 2 seconds.
- Scans outside session rejected.
- Reports export successfully.
- Offline scans sync without duplication.

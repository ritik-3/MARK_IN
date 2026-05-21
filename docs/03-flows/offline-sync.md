# Offline Sync

## Goals
- Allow scanning when internet is unavailable.
- Prevent duplicate records during sync.

## Local Queue
- Store scans in IndexedDB with fields: qr_token, session_id, scanned_at, device_id, client_scan_id.
- Mark each entry with a local UUID.

## Sync Strategy
- When online, push queued scans to /api/attendance/scan in order.
- Server enforces uniqueness on (student_id, session_id).
- Server also enforces idempotency on client_scan_id.
- Client removes entries only after success response.

## Conflict Handling
- If server returns duplicate_scan, mark local entry as resolved.
- If server returns outside_session, flag for admin review.
- If server returns qr_expired, flag for admin review.

## Clock Skew
- Send device time and server time; store both for audit.

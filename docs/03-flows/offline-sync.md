# Offline Sync

## Goals
- Allow scanning when internet is unavailable.
- Prevent duplicate records during sync.

## Local Queue
- Store scans in IndexedDB with fields: qr_token, session_id, scanned_at, device_id, client_scan_id.
- Mark each entry with a local UUID.

## Queue Limits
- Default max queue size: 5,000 scans per device.
- When full, block new scans and show a warning: "Offline queue full. Please sync before continuing."

## Sync Strategy
- When online, push queued scans to /api/attendance/scan in order.
- Server enforces uniqueness on (student_id, session_id).
- Server also enforces idempotency on client_scan_id.
- Client removes entries only after success response.

## Retry Strategy
- Use exponential backoff with jitter per entry.
- Suggested sequence: 2s, 5s, 10s, 20s, 40s (max), then repeat every 60s.
- After 10 failed attempts, pause and prompt the user to check connectivity.

## Conflict Handling
- If server returns duplicate_scan, mark local entry as resolved.
- If server returns outside_session, flag for admin review.
- If server returns qr_expired, flag for admin review.
- If server returns device_mismatch or device_unbound, stop sync and prompt admin reset.

## Clock Skew
- Send device time and server time; store both for audit.
- If skew is > 5 minutes, mark the scan as "skewed" and include a warning in admin review.

## Pseudocode
```text
for each queued_scan in order:
	attempt = 0
	while attempt < 10:
		response = post /api/attendance/scan
		if response == success or response == duplicate_scan:
			remove queued_scan
			break
		if response in [device_mismatch, device_unbound]:
			pause sync and notify admin
			return
		wait with exponential backoff + jitter
		attempt += 1
	if attempt == 10:
		pause sync and notify user
		return
```

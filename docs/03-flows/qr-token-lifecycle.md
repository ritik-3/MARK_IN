# QR Token Lifecycle

## Purpose

Define how short-lived session QR tokens are issued, displayed, scanned, and expired. This is the core attendance mechanism in MARK_IN.

---

## Overview

```mermaid
sequenceDiagram
    participant Student as Student App
    participant Server as API Server
    participant Scanner as Scanner App

    Student->>Server: POST /api/v1/attendance/qr {session_id}
    Server->>Server: Validate session is active
    Server->>Server: Validate student enrolled in batch
    Server->>Server: Validate device binding is active
    Server->>Server: Generate UUID v4 token
    Server->>Server: Store SessionQrToken (expires_at = now + 30s)
    Server-->>Student: {qr_token, expires_at, lifetime_seconds: 30}
    Student->>Student: Render QR code encoding the token string
    Student->>Student: Start 25s countdown for auto-refresh

    Note over Student, Scanner: Within 30 seconds
    Scanner->>Scanner: Camera reads QR → extracts token string
    Scanner->>Server: POST /api/v1/attendance/scan {qr_token, session_id, ...}
    Server->>Server: Validate token (exists, not expired, not used)
    Server->>Server: Mark token as used=true
    Server->>Server: Create Attendance record
    Server-->>Scanner: 200 {status: "present", student_name, ...}
```

---

## Token Specifications

| Property | Value |
|----------|-------|
| Format | UUID v4 (opaque string, 36 characters) |
| Contains PII | **No** — just a random identifier |
| Default lifetime | **30 seconds** |
| Configurable range | 15–60 seconds (admin system setting) |
| One-time use | **Yes** — `used` flag set to `true` after successful scan |
| Issued per | One token per student per request |
| Auto-refresh | Client requests new token every **25 seconds** (5s overlap with previous) |
| Max active tokens | No hard limit — each new token is independent; expired/used tokens are inert |

---

## QR Payload

The QR code encodes **only the token string**:

```
a1b2c3d4-e5f6-7890-abcd-ef1234567890
```

**Nothing else.** No JSON, no URL, no student name, no session ID. The scanner app already knows the `session_id` (selected by the trainer) and constructs the full API request.

### Why just the token?
- **Privacy:** No PII in the QR — if someone photographs the screen, they only get a random string that expires in 30 seconds.
- **Simplicity:** Shorter payload → smaller, faster-to-scan QR code.
- **Security:** All validation happens server-side; the QR is just a lookup key.

---

## Issuance Rules

| Condition | Result |
|-----------|--------|
| Session status ≠ `active` | ❌ Error: `session_not_active` |
| Student not enrolled in session's batch | ❌ Error: `not_enrolled` |
| Student has no active device binding | ❌ Error: `device_unbound` |
| Student has an active binding on a **different device** | ❌ Error: `device_mismatch` |
| All checks pass | ✅ Token issued |

Issuing a new token does **not** invalidate previous tokens. Old tokens expire naturally (by time) or are marked `used` when scanned.

---

## Auto-Refresh Behavior

The student app implements automatic QR refresh:

1. Token is received with `lifetime_seconds: 30`.
2. App starts a countdown timer.
3. At **T-5 seconds** (25s after issuance), app requests a **new token** in the background.
4. When the new token arrives, the QR display updates seamlessly.
5. The old token remains valid until its `expires_at` — this provides a brief overlap window so a scan in-progress isn't disrupted.

### Failure handling:
- If the refresh request fails (network error), the app shows a "Reconnecting..." indicator.
- The old QR remains visible until it expires; then the display shows "QR Expired — Tap to retry."
- Student can manually tap to request a new QR at any time.

---

## Scan Validation Order

When the scanner sends `POST /api/v1/attendance/scan`, the server validates in this exact order:

1. **Session exists and is `active`** → else `session_not_active`
2. **Token exists in `SessionQrToken` table** → else `qr_invalid`
3. **Token is not expired** (`now <= expires_at`) → else `qr_expired`
4. **Token is not used** (`used = false`) → else `qr_used`
5. **Token's `session_id` matches request `session_id`** → else `qr_invalid`
6. **Student (from token) has active device binding** → else `device_unbound`
7. **Student is enrolled in session's batch** → else `not_enrolled`
8. **No existing `Attendance` record for `(student_id, session_id)`** → else `duplicate_scan`
9. **Idempotency check:** if `client_scan_id` already exists → return existing record (200 OK, not an error)

If all checks pass:
- Mark `SessionQrToken.used = true`
- Determine status: `present` if `scanned_at <= start_time + grace_period_min`, else `late`
- Create `Attendance` record
- Return success response

---

## Offline Scanning Interaction

When the scanner is offline:

1. Scanner app reads the QR and stores the scan locally (IndexedDB):
   ```json
   {
     "qr_token": "...",
     "session_id": "...",
     "scanned_at": "2026-05-21T10:02:15+05:30",
     "device_id": "...",
     "client_scan_id": "uuid-v4"
   }
   ```
2. When connectivity returns, scans are synced in order via `POST /api/v1/attendance/scan`.
3. The server applies the same validation. Possible outcomes:
   - `qr_expired` — token was valid when scanned but has since expired. **Server should accept offline scans where `scanned_at <= expires_at`** (i.e., validate against `scanned_at` rather than `now` for offline-sourced scans).
   - `duplicate_scan` — already synced; mark local entry as resolved.
4. See [offline-sync.md](./offline-sync.md) for full sync protocol.

> **Important:** For offline scans, the server uses the `scanned_at` device timestamp (not `now`) for expiry validation, but stores both `scanned_at` and `server_received_at` for audit. Clock skew is flagged if the difference exceeds 5 minutes.

---

## Token Cleanup

- **Expired + used tokens** can be purged after 24 hours (Celery beat job).
- **Expired + unused tokens** should be retained for 7 days for audit/debugging, then purged.
- Purge jobs should log the count of deleted tokens.

---

## Security Notes

- Tokens are **UUID v4** — 122 bits of randomness, not guessable by brute force.
- Tokens are **not JWTs** — no claims, no signatures. The token is just a database lookup key. All logic is server-side.
- QR screenshots become useless after 30 seconds (or after first scan, whichever comes first).
- Even if a token is intercepted, it's only valid for the specific student + session + device binding.

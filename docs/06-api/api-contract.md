# API Contract

> **Base URL:** `/api/v1`
> **Auth:** All endpoints (except auth and healthz) require `Authorization: Bearer <access_token>`.
> **Content-Type:** `application/json` for all requests and responses.
> **Pagination:** List endpoints use cursor-based pagination: `?cursor=<opaque>&limit=<int>` (default limit: 20, max: 100). Response includes `next_cursor` (null if no more results).

---

## Health Check

- **GET /api/v1/healthz** — No auth required.
  - Response: `{"status": "ok", "db": "ok", "redis": "ok", "timestamp": ""}`
  - Rate limit: 60/min

---

## Authentication

- **POST /api/v1/auth/token**
  - Request: `{"email": "", "password": ""}`
  - Response: `{"access": "", "refresh": "", "role": "", "user_id": "", "expires_in": 900}`
  - Rate limit: 10/min per IP
  - Notes: Access token TTL = **15 minutes**. Refresh token TTL = **7 days**.

- **POST /api/v1/auth/token/refresh**
  - Request: `{"refresh": ""}`
  - Response: `{"access": "", "expires_in": 900}`
  - Rate limit: 30/min

- **POST /api/v1/auth/logout**
  - Request: `{"refresh": ""}` — blacklists the refresh token
  - Response: `{"status": "logged_out"}`

- **POST /api/v1/auth/forgot-password**
  - Request: `{"email": ""}`
  - Response: `{"status": "reset_email_sent"}` (always returns success to prevent email enumeration)
  - Rate limit: 5/min per IP

- **POST /api/v1/auth/reset-password**
  - Request: `{"token": "", "new_password": ""}`
  - Response: `{"status": "password_reset"}`

---

## Device Binding

See [device-binding-protocol.md](../07-security/device-binding-protocol.md) for full protocol details.

- **POST /api/v1/device/bind** — Student binds their device on first login.
  - Request: `{"device_public_key": "", "device_id": ""}`
  - Response: `{"status": "bound", "binding_id": ""}`
  - Auth: Student role only.
  - Rate limit: 5/min

- **POST /api/v1/device/challenge** — Server issues a nonce for device proof.
  - Request: `{"student_id": ""}`
  - Response: `{"challenge": "<nonce>", "expires_in": 30}`
  - Auth: Student role only (during login flow).

- **POST /api/v1/device/verify** — Client proves device ownership.
  - Request: `{"challenge": "", "signature": "", "student_id": ""}`
  - Response: `{"status": "verified"}`
  - Auth: Student role only.

- **GET /api/v1/device/bindings?student_id=** — Admin views bindings for a student.
  - Response: `[{"binding_id": "", "device_id": "", "status": "", "bound_at": "", "revoked_at": ""}]`
  - Auth: Admin or Super Admin only.

- **POST /api/v1/device/reset** — Admin revokes a student's device binding.
  - Request: `{"student_id": "", "reason": ""}`
  - Response: `{"status": "reset", "audit_log_id": ""}`
  - Auth: Admin or Super Admin only.
  - Side effect: Creates AuditLog entry.

---

## Students

- **GET /api/v1/students?batch_id=&status=&cursor=&limit=**
  - Response: `{"results": [...], "next_cursor": ""}`
  - Auth: Admin, Super Admin, or Trainer (filtered to assigned batches).

- **GET /api/v1/students/{id}**
  - Response: `{"id": "", "user_id": "", "name": "", "phone": "", "status": "", "batches": [...], "device_binding": {...}, "created_at": "", "updated_at": ""}`
  - Auth: Admin, Super Admin, or the student themselves.

- **POST /api/v1/students**
  - Request: `{"name": "", "email": "", "phone": "", "batch_ids": [""]}`
  - Response: `{"id": "", "user_id": "", ...}`
  - Side effects: Creates User (role=student) + Student + StudentBatch entries. Sends welcome email with temporary password.
  - Auth: Admin or Super Admin.

- **POST /api/v1/students/import**
  - Request: multipart/form-data with CSV file. Columns: `name, email, phone, batch_name`
  - Response: `{"imported": 45, "skipped": 2, "errors": [{"row": 12, "reason": "duplicate email"}]}`
  - Auth: Admin or Super Admin.
  - Rate limit: 2/min

- **PUT /api/v1/students/{id}**
  - Request: `{"name": "", "phone": "", "status": "", "batch_ids": [""]}`
  - Response: updated student object
  - Auth: Admin or Super Admin.
  - Side effect: Creates AuditLog entry.

- **DELETE /api/v1/students/{id}** — Soft-delete (sets status = inactive).
  - Response: `{"status": "deactivated"}`
  - Auth: Admin or Super Admin.
  - Side effect: Revokes device binding, creates AuditLog entry.

---

## Batches

- **GET /api/v1/batches?status=&cursor=&limit=**
  - Response: `{"results": [...], "next_cursor": ""}`
  - Auth: Admin, Super Admin, or Trainer (filtered to assigned).

- **GET /api/v1/batches/{id}**
  - Response: `{"id": "", "name": "", "trainer_user_id": "", "trainer_name": "", "status": "", "schedules": [...], "student_count": 0, "created_at": "", "updated_at": ""}`
  - Auth: Admin, Super Admin, or assigned Trainer.

- **POST /api/v1/batches**
  - Request: `{"name": "", "trainer_user_id": ""}`
  - Response: created batch object
  - Auth: Admin or Super Admin.

- **PUT /api/v1/batches/{id}**
  - Request: `{"name": "", "trainer_user_id": "", "status": ""}`
  - Response: updated batch object
  - Auth: Admin or Super Admin.
  - Side effect: Creates AuditLog entry.

- **DELETE /api/v1/batches/{id}** — Soft-archive (sets status = archived).
  - Response: `{"status": "archived"}`
  - Auth: Admin or Super Admin.

---

## Schedules

- **GET /api/v1/schedules?batch_id=**
  - Response: `[{"id": "", "batch_id": "", "day_time_rules": {...}, "effective_from": "", "effective_to": ""}]`
  - Auth: Admin, Super Admin, or assigned Trainer.

- **POST /api/v1/schedules**
  - Request: `{"batch_id": "", "day_time_rules": {...}, "effective_from": "", "effective_to": ""}`
  - Response: created schedule object
  - Auth: Admin or Super Admin.
  - See [data-dictionary.md](../05-data/data-dictionary.md) for `day_time_rules` JSON format.

- **PUT /api/v1/schedules/{id}**
  - Request: `{"day_time_rules": {...}, "effective_from": "", "effective_to": ""}`
  - Response: updated schedule object
  - Auth: Admin or Super Admin.

- **DELETE /api/v1/schedules/{id}**
  - Response: `{"status": "deleted"}`
  - Auth: Admin or Super Admin.

---

## Sessions

- **GET /api/v1/sessions?batch_id=&date=&status=&cursor=&limit=**
  - Response: `{"results": [...], "next_cursor": ""}`
  - Auth: Admin, Super Admin, or assigned Trainer.

- **GET /api/v1/sessions/{id}**
  - Response: `{"id": "", "batch_id": "", "start_time": "", "end_time": "", "grace_period_min": 5, "status": "", "source": "", "attendance_count": 0, "total_students": 0}`
  - Auth: Admin, Super Admin, or assigned Trainer.

- **POST /api/v1/sessions** — Manual session creation.
  - Request: `{"batch_id": "", "start_time": "", "end_time": "", "grace_period_min": 5}`
  - Response: created session object (status = scheduled, source = manual)
  - Auth: Admin or Super Admin.

- **PUT /api/v1/sessions/{id}** — Update or cancel a session.
  - Request: `{"status": "cancelled", "reason": ""}` or `{"end_time": ""}`
  - Response: updated session object
  - Auth: Admin or Super Admin.
  - Side effect: Creates AuditLog entry if status changes.
  - Status transitions allowed: `scheduled` → `active`, `active` → `closed`, `*` → `cancelled`.

---

## Attendance — QR Issuance

- **POST /api/v1/attendance/qr** — Student requests a short-lived session QR.
  - Request: `{"session_id": ""}`
  - Response: `{"qr_token": "", "expires_at": "", "lifetime_seconds": 30}`
  - Auth: Student role only (must be enrolled in the session's batch).
  - Validation: Session must be `active`. Student must have an active device binding.
  - Rate limit: 30/min (supports auto-refresh every ~25s)
  - See [qr-token-lifecycle.md](../03-flows/qr-token-lifecycle.md) for full details.

- **POST /api/v1/attendance/qr/admin-override** — Admin issues a session QR for a student without a device.
  - Request: `{"student_id": "", "session_id": "", "reason": ""}`
  - Response: `{"qr_token": "", "expires_at": "", "lifetime_seconds": 30}`
  - Auth: Admin or Super Admin.
  - Side effect: Creates AuditLog entry with source `admin_override`.
  - Rate limit: 5/min

---

## Attendance — Scan

- **POST /api/v1/attendance/scan** — Scanner submits a scanned QR.
  - Request:
    ```json
    {
      "qr_token": "",
      "session_id": "",
      "scanned_at": "",
      "device_id": "",
      "client_scan_id": ""
    }
    ```
  - Response (success):
    ```json
    {
      "status": "present|late",
      "student_name": "",
      "student_id": "",
      "attendance_id": "",
      "server_time": ""
    }
    ```
  - Auth: Trainer role only (must be assigned to the session's batch).
  - Validation order:
    1. Session is `active`
    2. QR token exists, is not expired, and is not `used`
    3. Student's device binding matches the device that issued the QR
    4. Student is enrolled in the session's batch
    5. No existing attendance record for `(student_id, session_id)`
    6. Idempotency: if `client_scan_id` already exists, return the existing record
  - Rate limit: 120/min (supports rapid sequential scanning)

---

## Attendance — Records

- **GET /api/v1/attendance?session_id=&student_id=&status=&cursor=&limit=**
  - Response: `{"results": [...], "next_cursor": ""}`
  - Auth: Admin, Super Admin, or assigned Trainer.

- **GET /api/v1/me/attendance?from=&to=&cursor=&limit=** — Student views own records.
  - Response: `{"results": [...], "summary": {"total_sessions": 0, "present": 0, "late": 0, "absent": 0, "percentage": 0.0}, "next_cursor": ""}`
  - Auth: Student role only (returns only their own data).

- **PUT /api/v1/attendance/{id}** — Admin corrects an attendance record.
  - Request: `{"status": "present|late|absent|excused", "reason": ""}`
  - Response: updated attendance object
  - Auth: Admin or Super Admin.
  - Side effect: Creates AuditLog entry with old_values, new_values, and reason.

---

## Holidays

- **GET /api/v1/holidays?from=&to=&cursor=&limit=**
  - Response: `{"results": [...], "next_cursor": ""}`
  - Auth: Any authenticated user.

- **GET /api/v1/holidays/{id}**
  - Response: `{"id": "", "date": "", "name": "", "type": "", "created_at": ""}`
  - Auth: Any authenticated user.

- **POST /api/v1/holidays**
  - Request: `{"date": "", "name": "", "type": "national|institute|custom"}`
  - Response: created holiday object
  - Auth: Admin or Super Admin.

- **PUT /api/v1/holidays/{id}**
  - Request: `{"date": "", "name": "", "type": "national|institute|custom"}`
  - Response: updated holiday object
  - Auth: Admin or Super Admin.

- **DELETE /api/v1/holidays/{id}**
  - Response: `{"status": "deleted"}`
  - Auth: Admin or Super Admin.

---

## Leave Requests

- **GET /api/v1/leaves?student_id=&session_id=&status=&cursor=&limit=**
  - Response: `{"results": [...], "next_cursor": ""}`
  - Auth: Admin, Super Admin, assigned Trainer, or the student themselves.

- **GET /api/v1/leaves/{id}**
  - Response: `{"id": "", "student_id": "", "session_id": "", "reason": "", "status": "", "reviewed_by": "", "reviewed_at": "", "created_at": "", "updated_at": ""}`
  - Auth: Admin, Super Admin, assigned Trainer, or the student themselves.

- **POST /api/v1/leaves** — Student requests leave.
  - Request: `{"session_id": "", "reason": ""}`
  - Response: created leave request object (status = pending)
  - Auth: Student role only.

- **PUT /api/v1/leaves/{id}/review** — Admin reviews leave request.
  - Request: `{"status": "approved|rejected"}`
  - Response: updated leave request object
  - Auth: Admin or Super Admin.
  - Side effect: If `approved`, sets corresponding `Attendance.status` to `excused`. Creates AuditLog entry.

---

## Reports

- **GET /api/v1/reports/attendance?batch_id=&from=&to=&format=json**
  - Response: `{"batch_name": "", "period": "", "students": [{"name": "", "total": 0, "present": 0, "late": 0, "absent": 0, "percentage": 0.0}]}`
  - Auth: Admin, Super Admin, or assigned Trainer.

- **POST /api/v1/reports/export** — Trigger async CSV/PDF export.
  - Request: `{"batch_id": "", "from": "", "to": "", "format": "csv|pdf"}`
  - Response: `{"export_id": "", "status": "processing"}`
  - Auth: Admin or Super Admin.

- **GET /api/v1/reports/export/{export_id}** — Check export status / download.
  - Response: `{"export_id": "", "status": "processing|ready|failed", "download_url": ""}`
  - Notes: `download_url` is a signed URL valid for 1 hour.
  - Auth: Admin or Super Admin.

---

## Audit Logs

- **GET /api/v1/audit-logs?entity_type=&target_id=&actor_user_id=&from=&to=&cursor=&limit=**
  - Response: `{"results": [...], "next_cursor": ""}`
  - Auth: Admin or Super Admin.

---

## Errors

All error responses follow this format:

```json
{
  "code": "",
  "message": "",
  "details": {}
}
```

### Error Catalog

| HTTP | Code | Example Message | When |
|------|------|-----------------|------|
| 400 | `invalid_request` | "Missing session_id" | Malformed request body |
| 401 | `unauthorized` | "Access token expired" | Missing or invalid auth token |
| 403 | `forbidden` | "Trainer not assigned to batch" | Insufficient permissions |
| 404 | `not_found` | "Student not found" | Resource doesn't exist |
| 409 | `duplicate_scan` | "Attendance already recorded" | Same student+session already exists |
| 409 | `device_mismatch` | "Device not bound to student" | QR was issued from a different device |
| 409 | `device_unbound` | "No device bound for student" | Student hasn't bound a device yet |
| 409 | `already_bound` | "Student already has an active device binding" | Trying to bind when already bound |
| 422 | `outside_session` | "No active session" | Session is not in `active` status |
| 422 | `qr_expired` | "QR token expired" | `now > expires_at` |
| 422 | `qr_used` | "QR token already used" | Token's `used` flag is `true` |
| 422 | `qr_invalid` | "QR token invalid" | Token not found in database |
| 422 | `not_enrolled` | "Student not enrolled in batch" | Student has no active StudentBatch for session's batch |
| 422 | `session_not_active` | "Session is not active" | Session status ≠ active |
| 429 | `rate_limited` | "Too many requests" | Rate limit exceeded |

See [error-codes.md](./error-codes.md) for the complete list.

---

## Rate Limit Summary

| Endpoint Group | Limit | Window |
|---------------|-------|--------|
| Auth (token, forgot-password) | 10/min | Per IP |
| Device bind | 5/min | Per user |
| QR issuance | 30/min | Per user |
| Scan | 120/min | Per user |
| Student import | 2/min | Per user |
| Report export | 5/min | Per user |
| All other endpoints | 60/min | Per user |
| Health check | 60/min | Per IP |

See [rate-limiting.md](./rate-limiting.md) for policy details and headers.

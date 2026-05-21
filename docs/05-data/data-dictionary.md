# Data Dictionary

> All IDs are UUID v4. All timestamps are UTC (`datetime with timezone`).
> For entity relationships and constraints, see [data-model.md](./data-model.md).

---

## User

| Field | Type | Required | Unique | Notes |
|-------|------|----------|--------|-------|
| id | uuid | PK | yes | |
| email | string | yes | yes | Used for login |
| password_hash | string | yes | no | Argon2 or bcrypt hash |
| role | enum | yes | no | `super_admin \| admin \| trainer \| student` |
| status | enum | yes | no | `active \| inactive` |
| created_at | datetime | yes | no | Auto-set on creation |
| updated_at | datetime | yes | no | Auto-set on update |

---

## Student

| Field | Type | Required | Unique | Notes |
|-------|------|----------|--------|-------|
| id | uuid | PK | yes | |
| user_id | uuid FK → User | yes | yes | One-to-one link to auth identity |
| name | string | yes | no | Display name |
| phone | string | no | no | For notifications (optional) |
| status | enum | yes | no | `active \| inactive` |
| created_at | datetime | yes | no | Auto-set |
| updated_at | datetime | yes | no | Auto-set |

---

## DeviceBinding

| Field | Type | Required | Unique | Notes |
|-------|------|----------|--------|-------|
| id | uuid | PK | yes | |
| student_id | uuid FK → Student | yes | no | Multiple bindings possible (only one `active` at a time) |
| device_id | string | yes | no | Browser/device fingerprint identifier |
| device_public_key | string | yes | yes | ECDSA P-256 public key (see [device-binding-protocol.md](../07-security/device-binding-protocol.md)) |
| status | enum | yes | no | `active \| revoked` |
| bound_at | datetime | yes | no | When binding was created |
| revoked_at | datetime | no | no | Set when admin revokes the binding |

**Constraint:** At most one row per `student_id` with `status = active`.

---

## StudentBatch

| Field | Type | Required | Unique | Notes |
|-------|------|----------|--------|-------|
| id | uuid | PK | yes | |
| student_id | uuid FK → Student | yes | no | |
| batch_id | uuid FK → Batch | yes | no | |
| enrolled_at | datetime | yes | no | Auto-set on enrollment |
| status | enum | yes | no | `active \| withdrawn` |

**Constraint:** Unique on `(student_id, batch_id)`.

---

## Batch

| Field | Type | Required | Unique | Notes |
|-------|------|----------|--------|-------|
| id | uuid | PK | yes | |
| name | string | yes | no | e.g., "Python Batch A" |
| trainer_user_id | uuid FK → User | yes | no | Must have role = trainer |
| status | enum | yes | no | `active \| archived` |
| created_at | datetime | yes | no | Auto-set |
| updated_at | datetime | yes | no | Auto-set |

---

## Schedule

Defines recurring time rules for session auto-generation.

| Field | Type | Required | Unique | Notes |
|-------|------|----------|--------|-------|
| id | uuid | PK | yes | |
| batch_id | uuid FK → Batch | yes | no | |
| day_time_rules | json | yes | no | Structured JSON (see format below) |
| effective_from | date | yes | no | Schedule starts applying from this date |
| effective_to | date | no | no | Schedule stops applying (null = indefinite) |
| created_at | datetime | yes | no | Auto-set |

### `day_time_rules` JSON Format

```json
{
  "rules": [
    {
      "days": ["mon", "wed", "fri"],
      "start_time": "16:00",
      "end_time": "18:00",
      "grace_period_min": 5
    }
  ],
  "timezone": "Asia/Kolkata"
}
```

**Field definitions:**
- `days`: array of lowercase three-letter day codes (`mon`, `tue`, `wed`, `thu`, `fri`, `sat`, `sun`)
- `start_time`: 24-hour format `HH:MM` — session start
- `end_time`: 24-hour format `HH:MM` — session end
- `grace_period_min`: integer — minutes after `start_time` before a scan is marked `late` (default: 5)
- `timezone`: IANA timezone string (default: `Asia/Kolkata`)

**Auto-generation:** A Celery beat job runs daily, reads active schedules, and creates `Session` records for the next day (or week). Sessions can also be created manually.

---

## Session

| Field | Type | Required | Unique | Notes |
|-------|------|----------|--------|-------|
| id | uuid | PK | yes | |
| batch_id | uuid FK → Batch | yes | no | |
| start_time | datetime | yes | no | UTC; includes date |
| end_time | datetime | yes | no | UTC; includes date |
| grace_period_min | int | yes | no | Copied from schedule rule; default 5 |
| status | enum | yes | no | `scheduled \| active \| closed \| cancelled` |
| source | enum | yes | no | `auto \| manual` — how the session was created |
| created_at | datetime | yes | no | Auto-set |
| updated_at | datetime | yes | no | Auto-set |

**Status transitions:**
- `scheduled` → `active` (when `now >= start_time`, set automatically or by trainer)
- `active` → `closed` (when `now > end_time`, or manually by trainer/admin)
- `scheduled` → `cancelled` (admin cancels before session starts)
- `active` → `cancelled` (admin cancels mid-session; existing scans are preserved)

---

## SessionQrToken

| Field | Type | Required | Unique | Notes |
|-------|------|----------|--------|-------|
| id | uuid | PK | yes | |
| session_id | uuid FK → Session | yes | no | |
| student_id | uuid FK → Student | yes | no | |
| token | string | yes | yes | UUID v4 — opaque, no PII |
| used | boolean | yes | no | Default `false`; set `true` after successful scan |
| expires_at | datetime | yes | no | `issued_at + token_lifetime` (default 30s) |
| issued_at | datetime | yes | no | Auto-set |

**Lifecycle:** See [qr-token-lifecycle.md](../03-flows/qr-token-lifecycle.md) for full details.

---

## Attendance

| Field | Type | Required | Unique | Notes |
|-------|------|----------|--------|-------|
| id | uuid | PK | yes | |
| student_id | uuid FK → Student | yes | no | |
| session_id | uuid FK → Session | yes | no | |
| status | enum | yes | no | `present \| late \| absent \| excused` |
| scanned_at | datetime | yes | no | Device-reported timestamp |
| source | enum | yes | no | `online \| offline` |
| device_id | string | yes | no | Scanner device identifier |
| client_scan_id | string | yes | yes | Idempotency key from scanner |
| server_received_at | datetime | yes | no | Server timestamp when scan was processed |
| created_at | datetime | yes | no | Auto-set |
| updated_at | datetime | yes | no | Auto-set |

**Constraints:**
- Unique on `(student_id, session_id)` — one record per student per session.
- `client_scan_id` is unique — server returns existing record on duplicate.
- `status = late` if `scanned_at > session.start_time + grace_period_min`.

---

## Holiday

| Field | Type | Required | Unique | Notes |
|-------|------|----------|--------|-------|
| id | uuid | PK | yes | |
| date | date | yes | yes | The date of the holiday |
| name | string | yes | no | e.g., "Diwali", "Republic Day" |
| type | enum | yes | no | `national \| institute \| custom` |
| created_at | datetime | yes | no | Auto-set |

---

## LeaveRequest

| Field | Type | Required | Unique | Notes |
|-------|------|----------|--------|-------|
| id | uuid | PK | yes | |
| student_id | uuid FK → Student | yes | no | |
| session_id | uuid FK → Session | yes | no | The session the student is requesting leave for |
| reason | string | yes | no | Reason for the leave |
| status | enum | yes | no | `pending \| approved \| rejected` |
| reviewed_by | uuid FK → User | no | no | Admin who approved/rejected |
| reviewed_at | datetime | no | no | Timestamp of review |
| created_at | datetime | yes | no | Auto-set |
| updated_at | datetime | yes | no | Auto-set |

**Workflow:**
- Student creates request (`status = pending`).
- Admin reviews and updates `status` to `approved` or `rejected`.
- If `approved`, the system automatically sets the student's `Attendance` record for that session to `status = excused`.

---

## AuditLog

| Field | Type | Required | Unique | Notes |
|-------|------|----------|--------|-------|
| id | uuid | PK | yes | |
| actor_user_id | uuid FK → User | yes | no | Who performed the action |
| action | string | yes | no | e.g., `attendance.edit`, `device.reset`, `student.deactivate` |
| entity_type | string | yes | no | e.g., `attendance`, `student`, `device_binding` |
| target_id | uuid | yes | no | ID of the affected entity |
| old_values | json | no | no | Previous field values (for edits) |
| new_values | json | no | no | Updated field values (for edits) |
| reason | string | no | no | Admin-provided justification |
| created_at | datetime | yes | no | Append-only; no updates or deletes |

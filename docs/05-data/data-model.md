# Data Model

## Design Decisions

> These defaults were chosen based on existing docs. Override if needed.

- **Student ↔ Batch:** Many-to-many via `StudentBatch` junction table (supports students in multiple batches, e.g., Python morning + Java evening). Can be simplified to single FK if DDA confirms one-batch-per-student.
- **Trainer ↔ Batch:** One trainer per batch for MVP. A `BatchTrainer` junction table can be added later for substitutes.
- **Sessions:** Auto-generated from `Schedule` rules by a background job (Celery beat). Admins can also create/cancel sessions manually.
- **Soft-delete:** All entities use a `status` field (e.g., `active | inactive | archived`) instead of hard deletes. No rows are ever physically removed during normal operations.
- **Timezone policy:** All timestamps are stored in UTC. Display in Asia/Kolkata (IST) unless explicitly stated. Offline devices use local time and are reconciled on sync.

## Entities

- **User** — authentication identity (admin, trainer, student login)
- **Student** — student profile, linked to User via `user_id` FK
- **DeviceBinding** — student device key and binding status
- **StudentBatch** — junction linking students to batches (many-to-many)
- **Batch** — course or class group
- **Schedule** — recurring time rules for a batch (days + time window)
- **Holiday** — institute-wide non-working days (auto-session generator skips these)
- **Session** — a specific class instance generated from a schedule or created manually
- **SessionQrToken** — short-lived session QR token (30s default, see [qr-token-lifecycle.md](../03-flows/qr-token-lifecycle.md))
- **Attendance** — scan record (status: present, late, absent, or excused)
- **LeaveRequest** — student-initiated leave request with admin approval workflow
- **AuditLog** — edits, overrides, and system events

## Relationships

- User (role=student) has one Student profile.
- Student has one DeviceBinding (active at a time; revoked bindings are kept for audit).
- Student has many StudentBatch entries → each links to one Batch.
- Batch has many StudentBatch entries → each links to one Student.
- Batch has one Trainer (User with role=trainer).
- Batch has many Schedules (e.g., Mon/Wed 4–6pm, Fri 2–4pm).
- Batch has many Sessions.
- Session belongs to one Batch.
- Session has many SessionQrTokens (one per student per request).
- Student has many SessionQrTokens.
- Student has many Attendance records.
- Session has many Attendance records.
- Student has many LeaveRequests.
- LeaveRequest links to a Session (the session the student wants to miss).
- User has many AuditLog entries (as actor).

## Attendance Percentage Calculation

```
percentage = (present + late) / total_sessions × 100
```

- `total_sessions` = all non-cancelled sessions for the student's batch within the period.
- `excused` absences **count against** the percentage (they reduce it) but are displayed as a separate stat so admins and students can see the distinction.
- Example: 20 sessions, 16 present, 2 late, 1 absent, 1 excused → `(16 + 2) / 20 = 90%`, shown with a note: "1 excused absence".

## Holiday Rules

- Holidays are institute-wide (not per-batch).
- The session auto-generator (Celery beat) checks the Holiday table and **skips** any date that has a holiday entry.
- Admins can still create a manual session on a holiday if needed (e.g., makeup class) — the Holiday table only blocks auto-generation, not manual creation.
- Holidays have a `type` field (`national | institute | custom`) for reporting/filtering.

## Key Constraints

- `User.email` is unique.
- `Student.user_id` is unique (one-to-one with User).
- `StudentBatch` is unique on `(student_id, batch_id)`.
- `DeviceBinding.device_public_key` is unique.
- `DeviceBinding` has at most one `active` binding per `student_id`.
- `SessionQrToken.token` is unique and `expires_at` is required.
- `Attendance` is unique on `(student_id, session_id)`.
- `Attendance.client_scan_id` is unique (idempotency key).
- `Session` times are stored with timezone (UTC internally, displayed in IST).
- `AuditLog` entries are append-only (no updates or deletes).
- All mutable entities have `created_at` and `updated_at` timestamps.

## Entity-Relationship Diagram

```mermaid
erDiagram
    USER {
        uuid id PK
        string email UK
        string role "super_admin|admin|trainer|student"
        string status "active|inactive"
        datetime created_at
        datetime updated_at
    }
    STUDENT {
        uuid id PK
        uuid user_id FK UK "→ User"
        string name
        string phone
        string status "active|inactive"
        datetime created_at
        datetime updated_at
    }
    DEVICE_BINDING {
        uuid id PK
        uuid student_id FK
        string device_id
        string device_public_key UK
        string status "active|revoked"
        datetime bound_at
        datetime revoked_at
    }
    STUDENT_BATCH {
        uuid id PK
        uuid student_id FK
        uuid batch_id FK
        datetime enrolled_at
        string status "active|withdrawn"
    }
    BATCH {
        uuid id PK
        string name
        uuid trainer_user_id FK "→ User"
        string status "active|archived"
        datetime created_at
        datetime updated_at
    }
    SCHEDULE {
        uuid id PK
        uuid batch_id FK
        json day_time_rules "see data-dictionary"
        datetime effective_from
        datetime effective_to
        datetime created_at
    }
    SESSION {
        uuid id PK
        uuid batch_id FK
        datetime start_time
        datetime end_time
        int grace_period_min "default 5"
        string status "scheduled|active|closed|cancelled"
        string source "auto|manual"
        datetime created_at
        datetime updated_at
    }
    SESSION_QR_TOKEN {
        uuid id PK
        uuid session_id FK
        uuid student_id FK
        string token UK
        boolean used "default false"
        datetime expires_at
        datetime issued_at
    }
    ATTENDANCE {
        uuid id PK
        uuid student_id FK
        uuid session_id FK
        string status "present|late|absent|excused"
        datetime scanned_at
        string source "online|offline"
        string device_id
        string client_scan_id UK
        datetime server_received_at
        datetime created_at
        datetime updated_at
    }
    HOLIDAY {
        uuid id PK
        date date UK
        string name
        string type "national|institute|custom"
        datetime created_at
    }
    LEAVE_REQUEST {
        uuid id PK
        uuid student_id FK
        uuid session_id FK
        string reason
        string status "pending|approved|rejected"
        uuid reviewed_by FK "→ User"
        datetime reviewed_at
        datetime created_at
        datetime updated_at
    }
    AUDIT_LOG {
        uuid id PK
        uuid actor_user_id FK
        string action
        string entity_type
        uuid target_id
        json old_values
        json new_values
        string reason
        datetime created_at
    }

    USER ||--o| STUDENT : "has profile"
    STUDENT ||--o| DEVICE_BINDING : "has active"
    STUDENT ||--o{ STUDENT_BATCH : "enrolled in"
    BATCH ||--o{ STUDENT_BATCH : "contains"
    USER ||--o{ BATCH : "trains"
    BATCH ||--o{ SCHEDULE : "follows"
    BATCH ||--o{ SESSION : "has"
    SESSION ||--o{ SESSION_QR_TOKEN : "issues"
    STUDENT ||--o{ SESSION_QR_TOKEN : "requests"
    SESSION ||--o{ ATTENDANCE : "records"
    STUDENT ||--o{ ATTENDANCE : "has"
    STUDENT ||--o{ LEAVE_REQUEST : "submits"
    SESSION ||--o{ LEAVE_REQUEST : "for"
    USER ||--o{ AUDIT_LOG : "performed"
```

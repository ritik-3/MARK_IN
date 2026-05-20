# Data Model

## Entities
- User (admin, trainer, student login)
- Student (profile and QR token)
- Batch (course or class group)
- Session (scheduled class instance)
- Attendance (scan record)
- AuditLog (edits and overrides)

## Relationships
- Batch has many Sessions.
- Batch has many Students.
- Trainer (User) is assigned to one or more Batches.
- Student has many Attendance records.
- Session has many Attendance records.

## Key Constraints
- Student.qr_token is unique.
- Attendance is unique on (student_id, session_id).
- Session times are stored with timezone.
- AuditLog entries are append-only.

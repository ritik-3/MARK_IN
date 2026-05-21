# Data Model

## Entities
- User (admin, trainer, student login)
- Student (profile and device binding)
- DeviceBinding (student device key and binding status)
- Batch (course or class group)
- Session (scheduled class instance)
- SessionQrToken (short-lived session QR)
- Attendance (scan record)
- AuditLog (edits and overrides)

## Relationships
- Batch has many Sessions.
- Batch has many Students.
- Trainer (User) is assigned to one or more Batches.
- Student has one DeviceBinding.
- Session has many SessionQrTokens.
- Student has many Attendance records.
- Session has many Attendance records.
- User has many AuditLog entries.

## Key Constraints
- DeviceBinding.device_public_key is unique.
- SessionQrToken.token is unique and expires_at is required.
- Attendance is unique on (student_id, session_id).
- Attendance.client_scan_id is unique.
- Session times are stored with timezone.
- AuditLog entries are append-only.

# Data Dictionary

## User
- id: string, primary key.
- email: string, required, unique.
- role: string, super_admin|admin|trainer|student.
- status: string, active|inactive.
- created_at: datetime.

## Student
- id: string, primary key.
- name: string, required.
- batch_id: string, required.
- status: string, active|inactive.
- created_at: datetime.

## DeviceBinding
- id: string, primary key.
- student_id: string, required, unique.
- device_id: string, required.
- device_public_key: string, required, unique.
- status: string, active|revoked.
- bound_at: datetime, required.
- revoked_at: datetime, optional.

## Batch
- id: string, primary key.
- name: string, required.
- trainer_user_id: string, required.
- schedule_rule: string (days and time window).
- created_at: datetime.

## Session
- id: string, primary key.
- batch_id: string, required.
- start_time: datetime, required.
- end_time: datetime, required.
- status: string, scheduled|closed.

## SessionQrToken
- id: string, primary key.
- session_id: string, required.
- student_id: string, required.
- token: string, required, unique.
- expires_at: datetime, required.
- issued_at: datetime, required.

## Attendance
- id: string, primary key.
- student_id: string, required.
- session_id: string, required.
- status: string, present|late|absent.
- scanned_at: datetime, required.
- source: string, online|offline.
- device_id: string, required.
- client_scan_id: string, required, unique.
- server_received_at: datetime.

## AuditLog
- id: string, primary key.
- actor_user_id: string, required.
- action: string, required.
- target_id: string, required.
- reason: string, optional.
- created_at: datetime.

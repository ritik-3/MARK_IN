# Functional Requirements Document (FRD)

## Core Requirements
1. Student QR tokens must be unique and non-guessable.
2. Trainers can scan only for assigned batches and active sessions.
3. Scans outside schedule are rejected with clear feedback.
4. Duplicate scans within a session are blocked.
5. Attendance status is recorded with timestamps.
6. Admins can edit attendance with audit logging.
7. Reports are available by student, batch, and date range.
8. Offline scans are queued and synced when online.
9. Scan requests include device_id and client_scan_id for idempotency.

## Functional Acceptance Criteria
- When a trainer scans a valid student QR during an active session, the system records attendance and returns a success message in <= 2 seconds.
- When a trainer scans a valid QR outside the session window, the system returns an error and does not record attendance.
- When the same QR is scanned twice in the same session, the second scan is rejected and logged.
- When the same client_scan_id is sent twice, the server returns a duplicate response without creating a new record.
- Admin edits create an audit record with user, time, and reason.
- Reports export successfully in CSV format.

## Use Cases
- Trainer marks attendance for an active session.
- Trainer retries scans after error feedback.
- Admin creates a batch and schedule.
- Admin imports students and generates QR codes.
- Admin reviews and corrects attendance records.
- Student views attendance history.

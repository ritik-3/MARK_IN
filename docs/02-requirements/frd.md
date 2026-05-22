# Functional Requirements Document (FRD)

## Core Requirements
1. Student app generates short-lived session QR codes that are unique and non-guessable.
2. Phase 1 scanner (trainer/secondary phone) can scan only for assigned batches and active sessions.
3. Scans outside schedule are rejected with clear feedback.
4. Duplicate scans within a session are blocked.
5. Attendance status is recorded with timestamps.
6. Device binding enforces one student account per device, with admin reset flow.
7. Admins can edit attendance with audit logging.
8. Reports are available by student, batch, and date range.
9. Offline scans are queued and synced when online.
10. Scan requests include device_id and client_scan_id for idempotency.

## Functional Acceptance Criteria
- When the Phase 1 scanner reads a valid student session QR during an active session, the system records attendance and returns a success message in <= 2 seconds.
- When the scanner reads a valid QR outside the session window, the system returns an error and does not record attendance.
- When a student logs in from an unbound device, the system blocks access or requires admin reset.
- When the same QR is scanned twice in the same session, the second scan is rejected and logged.
- When the same client_scan_id is sent twice, the server returns a duplicate response without creating a new record.
- Admin edits create an audit record with user, time, and reason.
- Reports export successfully in CSV format.

## Grace Period Policy
- Default grace period is 5 minutes.
- Grace period is set per schedule rule and copied to each session at creation.
- Admins can override the grace period for a specific session.
- Trainers cannot change grace periods.

## Use Cases
- Scanner device marks attendance for an active session.
- Scanner device retries scans after error feedback.
- Admin creates a batch and schedule.
- Admin imports students and generates QR codes.
- Admin reviews and corrects attendance records.
- Student views attendance history.

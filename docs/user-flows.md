# User Flows

## Trainer: Scan Attendance
1. Trainer logs in.
2. Trainer selects active batch/session.
3. Trainer scans student QR codes one by one.
4. System validates session time and batch.
5. System marks Present (or Late) and shows confirmation.
6. Trainer reviews scanned list and ends session.

## Trainer: Handle Scan Error
1. Scan fails (invalid QR, wrong batch, or duplicate).
2. System shows error and reason.
3. Trainer retries scan or skips student.
4. Trainer flags issue for admin review if needed.

## Admin: Setup Batch and Schedule
1. Admin logs in.
2. Admin creates batch and assigns trainer.
3. Admin defines schedule (days, start/end times).
4. Admin saves and publishes schedule.

## Admin: Onboard Students
1. Admin imports or creates student records.
2. System generates unique QR tokens.
3. Admin prints or distributes QR codes to students.

## Admin: Review and Edit Attendance
1. Admin opens attendance report for a session.
2. Admin verifies flagged issues or missing scans.
3. Admin applies corrections with reason.
4. System logs edits in audit trail.

## Student: View Attendance
1. Student logs in to portal.
2. Student views attendance percentage and history.
3. Student raises a correction request if record is wrong.

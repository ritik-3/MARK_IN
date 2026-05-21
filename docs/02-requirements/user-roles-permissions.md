# User Roles and Permissions

## Roles
- Super Admin: Full system access and configuration.
- Admin: Manages students, batches, schedules, and reports.
- Trainer/Scanner (Phase 1): Uses a scanner device to mark attendance for assigned batches and sessions.
- Student: Views own attendance and profile details.

## Permissions Matrix

### Super Admin
- Create and manage all users and roles.
- Configure system-wide settings.
- Access and edit all attendance records.
- View audit logs and system metrics.

### Admin
- Create, edit, and deactivate students.
- Create and manage batches, schedules, and sessions.
- View and edit attendance records with audit logging.
- Generate and export reports.

### Trainer/Scanner (Phase 1)
- View assigned batches and sessions.
- Scan student short-lived session QR codes for active sessions.
- View live attendance list for the session.
- Request or perform corrections for own sessions (as allowed by policy).

### Student
- View personal attendance history and percentage.
- View assigned batch and schedule summary.
- Generate short-lived session QR for attendance on a bound device.

## Enforcement Rules
- All actions require authenticated users.
- Trainers/scanners can access only assigned batches.
- Attendance edits require audit logs and timestamps.
- Students can access only their own data.

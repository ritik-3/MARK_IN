# Operational SOPs

## Scanner SOP (Phase 1)
1. Log in to the scanner app before class.
2. Select the correct batch and session.
3. Scan student short-lived session QR codes and confirm names.
4. Handle scan errors by retrying or flagging.
5. End the session and review missing students.

## Admin SOP
1. Import or create student records.
2. Ensure students can log in and bind their device.
3. Create batches and schedules.
4. Monitor attendance reports daily.
5. Correct errors with audit reasons.

## Edge Cases
- Lost phone: reset device binding and re-bind on next login.
- Late arrival: mark as Late if beyond grace period.
- No device: manual entry by admin.

## Advanced Scenarios

### Student Lost Phone
1. Verify identity.
2. Admin resets device binding.
3. Student logs in and re-binds on the new device.

### Batch Schedule Changed Mid-Semester
1. Update Schedule rules with new effective_from.
2. Review auto-generated sessions for the next 7 days.
3. Manually cancel or adjust sessions created under old rules if needed.

### Bulk Attendance Corrections
1. Filter attendance logs for the affected sessions.
2. Apply corrections in batches with a shared reason.
3. Verify audit logs were created for each change.

### Offline Sync Conflicts
1. Check conflict list in admin portal.
2. Resolve duplicates by keeping the earliest valid scan.
3. Mark records as resolved with a short reason.

### Scan Timeouts or Slow API
1. Check /healthz and scan latency dashboards.
2. Verify Redis and Celery queues are healthy.
3. Restart workers if backlog grows unexpectedly.

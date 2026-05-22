# Security and Privacy

## Data Classification
- Attendance records are personal data (student identity + timestamp).
- QR payloads must not contain personal data; use opaque tokens.

## Consent and Transparency
- Obtain consent for attendance tracking during admission.
- For minors, obtain guardian consent and document data usage.

## Authentication
- Role-based login for students, trainers/scanners, and admins.
- Strong password policy and short session TTLs.
- MFA for admin accounts if possible.
- Device binding via WebCrypto key pairs stored on the student device.

## Authorization
- Trainers/scanners can access only their assigned batches and sessions.
- Admin edits require audit logging and justification.

## Encryption
- TLS for all network traffic.
- Encrypt sensitive fields at rest in the database.
- Encrypt offline cache on scanner devices.

## Logging and Auditing
- Immutable audit log for scans, edits, and overrides.
- Track user, device, timestamp, and action.
- Retain logs for compliance and investigations.

## Data Retention
- Retain attendance records for 5 years.
- Retain audit logs for 5 years.
- Archive or anonymize data for inactive students after retention.

## Data Retention and Deletion Workflow
1. Identify records past the retention window (attendance and audit logs).
2. Export required reports for compliance hold (if any).
3. Archive records to cold storage or anonymize student identifiers.
4. Delete expired data from primary database.
5. Log all deletion or anonymization actions in audit logs.

## Data Anonymization Process
1. Replace student_id with a SHA-256 hash.
2. Remove name, phone, and email fields.
3. Keep attendance status and session_id for analytics.
4. Archive anonymized records to cold storage.
5. Log the anonymization event in the audit log.

## Incident Response
- Define response steps for suspected breaches or anomalies.
- Monitor for abnormal patterns (duplicate scans, bulk edits).
- See [incident-response.md](../08-operations/incident-response.md) for playbooks.

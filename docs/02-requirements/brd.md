# Business Requirements Document (BRD)

## Background
A mid-size Indian training institute (single branch, ~500 students) uses manual, trainer-led attendance. The process is slow, error-prone, and open to proxy attendance. The goal is a product-grade QR attendance system that improves accuracy and reduces effort, with an eye toward future SaaS use.

## Goals
- Reduce trainer time spent on attendance.
- Improve attendance accuracy and reduce fraud.
- Provide real-time visibility and reporting for admins and owners.
- Keep the system SaaS-ready for potential future rollout.
- Lower operational cost by cutting manual reconciliation.

## Stakeholders
- Students: present QR for check-in; expect confirmation and fairness.
- Trainers/Scanners: use a scanner device in Phase 1 pilot.
- Admins: manage batches, schedules, students, and reports.
- Owners/Management: track KPIs, ROI, and readiness for scale.

## Scope
In-scope:
- QR-based check-in for classes.
- Student registry, batch scheduling, and session validation.
- Student app for short-lived session QR.
- Scanner app (Phase 1) on trainer/secondary phones.
- Admin dashboards and reports.
- Audit trail for corrections.

Out-of-scope (initial):
- Biometrics and face recognition.
- Full ERP or billing features.
- Complex leave management.

## Business Requirements
- Short-lived session QR per student (displayed in app).
- Session-aware validation (time window and correct batch).
- Scanner workflow: select session, scan students, view success/errors.
- Device binding: one student account per device, admin reset for replacements.
- Admin workflow: manage users/batches/schedules, correct attendance.
- Reports: daily, batch-wise, and student-wise; exportable.
- Basic anti-fraud controls (duplicate scan blocking, device binding).
- Offline capture with later sync.
- Integration/export options for existing student data systems.

## Constraints
- MVP launch target: 1 month.
- Limited internal resources; lean build preferred.
- Reliance on trainer devices (Android phones/tablets).
- Scale: ~500 students and 10-15 concurrent classes.

## Assumptions
- Most students can carry a QR (phone or printed card).
- Trainers have camera-capable devices.
- Internet can be unreliable; offline mode needed.
- Classes follow a predictable timetable.

## Risks
- Adoption resistance from trainers or students.
- Scanner reliability issues or poor connectivity.
- Proxy attendance via shared QR.
- Offline sync conflicts or duplicate records.
- Privacy concerns if data is mishandled.

## Success Metrics
- Attendance accuracy: MVP >= 95%; long-term >= 99%.
- Attendance time per class reduced by at least 50%.
- Adoption in >= 90% of classes within 3 months.
- Error/correction rate < 1% per term.
- Zero confirmed proxy attendance incidents.

## Success Metrics Traceability

| Metric | Data Source | Primary Fields |
|--------|-------------|----------------|
| Attendance accuracy | Reports API | Attendance.status, Session.id |
| Adoption rate | Reports API | Session.id, Attendance.id |
| Error/correction rate | Audit logs API | AuditLog.action, AuditLog.created_at |
| Time saved per class | Reports API | Session.start_time, Attendance.created_at |

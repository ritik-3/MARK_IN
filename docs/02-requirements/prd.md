# Product Requirements Document (PRD)

## Problem Statement
Manual attendance is slow, inaccurate, and vulnerable to proxy scanning. Trainers spend class time on roll calls, admins reconcile errors, and students dispute records. A QR-based system should make check-in fast, accurate, and auditable.

## Personas
- Trainer: needs fast, low-friction scanning with clear feedback.
- Student: expects quick confirmation and fair records.
- Admin: needs scheduling control, edits, and reporting.
- Owner/Management: wants operational efficiency and scalability.

## MVP Scope (Must-Have)
- Student app shows short-lived session QR.
- Trainer/secondary phone scanner app (mobile/web) for Phase 1 pilot.
- Device binding for student accounts (one account per device).
- Session scheduling and validation.
- Attendance recording with status (Present/Late).
- Admin portal with reports and export.
- Basic anti-fraud (duplicate scan prevention, device binding).
- Secure authentication for students/admins.

## Out of Scope (MVP)
- Door IoT device rollout (Phase 2).
- Facial recognition or biometrics (Phase 3).
- Geofencing or GPS checks.
- Parent/student mobile app beyond basic view.
- Full ERP, billing, or LMS features.

## Functional Requirements (Prioritized)
1. Student app generates short-lived session QR for active sessions. (High)
2. Scanner device reads QR to mark attendance for the active session. (High)
3. Admin portal to manage students, batches, and schedules. (High)
4. Device binding: one student account per device, with admin reset flow. (High)
5. Attendance logs with edit audit trail. (Medium)
6. Reports and export (CSV/PDF). (High)
7. Late detection with configurable grace period. (Medium)
8. Student portal view of attendance history. (Medium)
9. Offline scan queue with sync and dedup. (Medium)

## Non-Functional Expectations
- Scan feedback in <= 1 second.
- Dashboard load <= 2 seconds under typical load.
- Uptime target >= 99%.
- Data encrypted in transit; tokens not guessable.
- Usable with minimal training.
- Scales to 500 students with room to grow.

## Dependencies
- Student data source (CSV import or existing system).
- Accurate batch schedules.
- Student phones for QR display.
- Trainer/secondary phones as scanner devices (Phase 1).
- Reliable hosting and database.

## Rollout Plan
- Week 1: Pilot one batch with trainer/secondary phone scanning.
- Week 2: Fix UX issues and validate scan accuracy.
- Week 3: Train admins and finalize reporting.
- Week 4: Full rollout across batches.
- Phase 2: Introduce door IoT devices after MVP stability.
- Phase 3: Add optional face scan confirmation if required.

## Analytics KPIs
- Attendance rate per session and batch.
- On-time scan rate.
- Error/correction count per week (see [user-roles-permissions.md](./user-roles-permissions.md)).
- Adoption rate (classes using QR vs total).
- Estimated time saved per class.
- Duplicate scan attempts (proxy risk indicator).

## Competitive Notes
Comparable systems in India typically offer QR scanning, admin dashboards, and reports. The MVP targets these core capabilities with a faster trainer experience and SaaS-ready architecture.

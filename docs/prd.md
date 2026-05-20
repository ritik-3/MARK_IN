# Product Requirements Document (PRD)

## Problem Statement
Manual attendance is slow, inaccurate, and vulnerable to proxy scanning. Trainers spend class time on roll calls, admins reconcile errors, and students dispute records. A QR-based system should make check-in fast, accurate, and auditable.

## Personas
- Trainer: needs fast, low-friction scanning with clear feedback.
- Student: expects quick confirmation and fair records.
- Admin: needs scheduling control, edits, and reporting.
- Owner/Management: wants operational efficiency and scalability.

## MVP Scope (Must-Have)
- Student QR ID (static token per student).
- Trainer scanner app (mobile/web).
- Session scheduling and validation.
- Attendance recording with status (Present/Late).
- Admin portal with reports and export.
- Basic anti-fraud (duplicate scan prevention, optional photo preview).
- Secure authentication for trainers/admins.

## Out of Scope (MVP)
- Facial recognition or biometrics.
- Geofencing or GPS checks.
- Parent/student mobile app beyond basic view.
- Full ERP, billing, or LMS features.

## Functional Requirements (Prioritized)
1. Scan QR to mark attendance for the active session. (High)
2. Validate session time and batch before marking present. (High)
3. Admin portal to manage students, batches, and schedules. (High)
4. Attendance logs with edit audit trail. (Medium)
5. Reports and export (CSV/PDF). (High)
6. Late detection with configurable grace period. (Medium)
7. Student portal view of attendance history. (Medium)
8. Offline scan queue with sync and dedup. (Medium)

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
- Trainer devices with cameras.
- Reliable hosting and database.

## Rollout Plan
- Week 1: Pilot one batch and 1-2 trainers.
- Week 2: Fix UX issues and validate scan accuracy.
- Week 3: Train admins and finalize reporting.
- Week 4: Full rollout across batches.
- Month 2: Monitor KPIs and refine rules.

## Analytics KPIs
- Attendance rate per session and batch.
- On-time scan rate.
- Error/correction count per week.
- Adoption rate (classes using QR vs total).
- Estimated time saved per class.
- Duplicate scan attempts (proxy risk indicator).

## Competitive Notes
Comparable systems in India typically offer QR scanning, admin dashboards, and reports. The MVP targets these core capabilities with a faster trainer experience and SaaS-ready architecture.

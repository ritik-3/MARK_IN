# NFR, Security, Privacy & Threat Model (Research Compilation)

> **⚠️ RESEARCH COMPILATION** — This document was generated during the initial research phase and consolidates early findings. For the **current, authoritative specifications**, refer to:
> - Requirements: [prd.md](../02-requirements/prd.md), [brd.md](../02-requirements/brd.md), [frd.md](../02-requirements/frd.md)
> - NFR: [non-functional-requirements.md](../02-requirements/non-functional-requirements.md)
> - Security: [security-privacy.md](./security-privacy.md), [threat-model.md](./threat-model.md)
> - Device Binding: [device-binding-protocol.md](./device-binding-protocol.md)
> - QR Lifecycle: [qr-token-lifecycle.md](../03-flows/qr-token-lifecycle.md)
>
> Key design changes since this document was written:
> - **QR type:** The active design uses **short-lived session QR tokens** (30s lifetime, per-student, per-session), not static "personal QR" codes. References to "static QR" or "personal QR" below reflect early thinking.
> - **Accuracy target:** MVP target is **≥95%**; long-term target is ≥99%.

---

# Business Requirements (BRD)

- **Background:** DDA (education/training institute) uses manual roll-call (paper or Excel) for ~500 students, causing delays, errors, and no transparency. Management wants a modern, QR‑code‑based attendance system to reduce manual effort, prevent fraud, and later commercialize it as SaaS. Current pain points: “roll-call” takes ~10–15min per class【21L89L98】, errors (~1–3% mistakes【24L167L175】), no real-time data or parent alerts, and easy proxy (“buddy punch”) opportunities.  
- **Goals:** Automate check-in (QR scan) with class-schedule validation; eliminate manual errors; save faculty time; deter proxy attendance; provide real-time dashboards/reports; enable parent/student visibility (web/mobile). Key metrics: attendance error rate, student adoption rate, report accuracy, admin time saved.  
- **Stakeholders:** Students, Trainers (faculty), Admin/Managers, Parents, IT staff. In future: SaaS customers (other institutes).  
- **Scope (In-Scope):** Develop a QR-based check-in app (mobile/web) where trainers scan student QR codes; offline (local) mode with sync; web portal for dashboards; admin panel for scheduling, corrections, reports; mobile student portal (view attendance).  
- **Scope (Out-of-Scope):** Biometric/face recognition; full ERP modules (fees, exams) at launch; hardware card printers (optional later); multinational/multi-branch (initially single branch); voice/SMS integration (later).  
- **Business Requirements:**  
  - **Attendance Entry:** Trainers scan each student’s personal QR (ID), marking attendance only if a class is active. System prevents duplicate scans per session and marks “Present” or “Late” based on time rules.  
  - **Schedule Awareness:** The system knows batch/class schedules. Scans outside scheduled slots show “No Active Class”【15L102L107】 and do not record attendance.  
  - **Student Profiles:** Maintain student data (ID, name, batch, contact). Generate unique static QR (embedded with student ID/token). Optionally print on ID cards.  
  - **Session-Based Tracking:** Attendance tied to session records (date/time/class), not just daily register【15L102L107】. Support multiple batches/shifts.  
  - **Student App/Portal:** Students see their own QR (and a dashboard of % present, attendance history, absences). Optional push notifications (e.g. low attendance alert).  
  - **Trainer App:** Simple scanner UI: login, select batch, scan QR → immediate confirmation. Allow manual override/corrections and late-logging.  
  - **Admin Dashboard:** Manage students, batches, schedules; view/edit attendance; generate reports (daily/weekly/monthly, defaulter lists, patterns). Export CSV/Excel.  
  - **Integration:** API to export attendance data to existing MIS/ERP if needed.  
- **Constraints:**  
  - **Budget/Time:** 1month MVP launch, limited development resources. Likely build on mobile-web tech (PWA) rather than native initially.  
  - **Tech:** Must work offline (trainer’s device may go offline) with later sync; minimal infrastructure cost (cloud-hosting). Support common mobile devices (iOS/Android) and PCs.  
  - **Policy:** Comply with Indian data/privacy laws (DPDP Act); parental consent for minors; data retention per regulations.  
  - **User Constraints:** Many students may use smartphones or can carry QRID cards; trainers expected to have a scanning device.  
- **Assumptions:**  
  - Each student has a unique QR (digital or printed) on a smartphone app/ID card.  
  - Trainers will use institute-provided tablets/phones to scan (not students scanning a classroom QR). This avoids screen-sharing fraud.  
  - Internet may be intermittent in classrooms; offline storage with later sync is acceptable.  
  - Students and parents want attendance visibility (per Vidyalaya reports)【28L351L359】.  
- **Risks:**  
  - **Abuse/Fraud:** Students sharing QR codes with friends (“proxy”)【32L126L134】. Trainers logging faulty attendance.  
  - **Technical:** Offline sync conflicts (duplicate/missed records); clock skew.  
  - **Adoption:** Resistance to new workflow; training needed.  
  - **Privacy:** Handling student personal data (identities, times, possibly location).  
- **Success Metrics:**  
  - **Adoption Rate:** % of classes using QR system vs. manual.  
  - **Time Saved:** Reduction in minutes per class (target: from ~10 min to <1 min【21 L89 L98】).  
  - **Error Rate:** Attendance record error or adjustment rate (aim <<1%).  
  - **Accuracy:** Match between recorded and actual attendance (MVP target ≥95%; long-term target ≥99%【24 L167 L175】).  
  - **Admin Effort:** Reduction in time spent reconciling/filing attendance (target ~80% drop【24 L139 L147】).  

# Product Requirements (PRD)

- **Problem Statement:** Manual attendance (sheet/book) is slow, error prone, unscalable and opaque. A digital QR system should make check-in immediate and accurate, enforce schedule rules, deter fraud, and give all stakeholders real-time visibility.  
- **Personas:**  
  - *Teacher/Trainer:* Wants quick attendance marking without disrupting class. Frustrated by long roll-calls and correcting errors. Needs simple UI (camera scan) and ability to fix mistakes.  
  - *Student:* Wants transparent record of attendance %. Concerned about getting marked present/absent fairly. May carry smartphone or ID card.  
  - *Admin:* Needs reliable reports, less manual work, integration with fee/ERP. Concerned about compliance, data integrity, and policy enforcement.  
  - *Parent:* (if integrated) Wants to see child’s attendance; receive alerts on absence.  
- **MVP Scope:**  
  - Trainer app (mobile/Web) to scan student QR → mark session attendance (Present/Late). Show “no class” message if invalid timing.  
  - Admin web portal: upload student list (with QR tokens), define batches/timings, override attendance, download reports.  
  - Basic student portal: view own attendance history/% (optional for MVP).  
  - Offline support: allow scanning without internet; auto-sync when back online【34L158L166】.  
- **Out-of-Scope:** Biometric/facial attendance, online video classes tracking (only in-person for now), fee management, or external integrations beyond basic CSV/API.  
- **Functional Requirements (Pri):**  
  1. **QR Check-in (High):** Unique static QR per student; trainer scans via app. If session is active (by schedule and trainer’s batch), mark attendance. Reject if outside time or wrong batch (show “No active class”)【15L102L107】.  
  2. **Schedule Engine (High):** Configurable timetable (batches, subjects, days, time windows). Validate scans against it (auto-mark late if after threshold). Prevent multi-batch scans (batches chosen in app).  
  3. **Offline Mode (High):** Local encrypted storage of scans when offline. On reconnect, auto-sync entries. Prevent duplicates on sync【34L162L170】.  
  4. **Duplicate/Proxy Prevention (High):** Block scanning same QR twice in same session. Optionally, enforce “scan-in only once per device” or IMEI check【32L126L134】.  
  5. **Admin Portal (High):** CRUD students, batches, schedules; view/edit attendance records; export reports (CSV/PDF).  
  6. **Student Dashboard (Med):** Show attendance %, history. (Push notifications if low attendance).  
  7. **Authentication (High):** Role-based login (trainer vs. admin). Secure session handling.  
  8. **Reporting (Med):** Daily/weekly/monthly attendance summaries, defaulter lists. Custom filters (by batch, date). Real-time updates for admin【6L72L80】.  
  9. **Integrations (Low):** REST API to push/pull attendance to other systems (ERP).  
- **Non-Functional Requirements (High Level):**  
  - **Performance:** Scan-to-record latency <1sec; report generation <2sec.  
  - **Availability:** 99.5% uptime (cloud-hosted service). Offline fallback ensures 100% “local” availability.  
  - **Reliability:** Atomic attendance transactions; backups (daily DB snapshots). Offline entries stored reliably until synced【34L122L130】.  
  - **Scalability:** Support 500 students, 10 that in future. Cloud autoscale for peak loads (e.g., start of day).  
  - **Usability:** Minimal training; single-tap scan interface. Mobile-responsive web UI.  Accessibility (large buttons/clear text).  
  - **Observability:** Log all scans, edits, and sync events with timestamps. Monitor error rates, sync failures, and latency metrics. Audit trail for attendance changes.  
- **Dependencies:** Smartphone/tablet devices for trainers; optional ID cards. Internet for initial setup and periodic sync. Student mobile/web portal optional. SMS/Internet gateway for notifications.  
- **Rollout Plan:**  
  - *Phase 1 (Weeks 1–2):* Core system – student data import, schedule setup, QR generation, trainer scan app, admin portal (attendance entry + edit).  
  - *Phase 2 (Weeks 3–4):* Offline sync, reporting/dashboard, student portal, user training. Pilot with one batch, then full branch.  
- **Analytics/KPIs:** Attendance accuracy (% of scans vs. actual count), system uptime, sync lag, time per class (before/after), user satisfaction (trainer & student surveys), reduction in admin rework hours.  

# Market & Competitor Context

- **Scanix (India):** Education-focused QR/RFID attendance system. Teacher generates QR each lecture; students scan via app【6L39L41】. Features: real-time tracking, dashboards, push notices, API integration. Pricing example: ~1,800/month for up to 500 students (Standard plan)【7L94L102】. Highlights: multi-branch support, no special hardware needed.  
- **Camu (USA/India):** “Smart Attendance” platform. QR attendance: faculty shows unique QR per session; students scan via mobile【22L131L139】. Also offers face-recognition and geofencing to prevent proxy【22L198L202】. Emphasizes compliance (UGC/AICTE) and analytics. No published pricing (enterprise deals).  
- **Clappia (India):** No-code app builder. Example use-case: professional training institutes using time-limited session QR codes to avoid cross-batch scans, offline marking with sync, SMS alerts for absentees【15L102L107】. Also suggests anti-proxy measures: dynamic QR refresh, location checks, photo verification【15L109L113】. (Not a direct product license – it’s a platform approach.)  
- **QualCampus (India):** Full-campus ERP (student info, attendance, fees, etc.). Recent addition: QR-based attendance (presumably via student app). Pricing is custom/SaaS per seat. Provides holistic solution but higher cost and complexity.  
- **Generic Apps:** Several generic QR check-in apps exist (ScanMe, AttenQR, ubiAttendance), often free or freemium【26L65L73】. These target events or employee time-tracking. Features include QR generation, location stamping, selfies, exportable reports【26L69L77】. However, they lack education-specific scheduling and compliance features.  
- **Pricing Patterns:** India market uses either per-student/year (~200–400) or flat monthly SaaS (~1,500–2,500 for ~500 students)【7L94L102】. Bundles may include ID cards (RFID) or multi-branch licensing. Custom enterprise deals (with analytics, integration) also common.  

# NFR: Performance & Scalability

- **Latency:** Attendance scan  confirmation under 1–2 seconds. Real-time sync when online (background upload).  
- **Throughput:** Support peaks (e.g. 500 students arriving in 15min at batch start). The system should handle ~50 scans/minute without lag.  
- **Uptime:** Target 99.5% cloud availability. Allow offline mode (scans queue locally) if connectivity drops【34L122L130】. Sync backlog tolerance: ideally a day’s worth without data loss.  
- **Reliability:** Use ACID database (e.g. Postgres) to avoid duplicate records. Regular backups; dual-region hosting to prevent data loss. Offline data stored encrypted on device (per Clappia offline docs)【34L122L130】. Ensure de-duplication logic on sync【34L162L170】.  
- **Scalability:** Must scale beyond initial 500 students (future SaaS customers). Design for horizontal scaling (stateless API servers) and elastic DB (read replicas).  
- **Usability:** Simple workflows: scanner app with one-tap scan, clear status (“marked present/late/invalid”)【45L125L134】. Admin UI responsive on desktop/mobile. Low training overhead.  
- **Observability:** Logging of all events (scan success/fail, sync errors, admin edits). Dashboard for sysadmins: error rates, failed syncs, device offline time. Alerts on anomalies (e.g. drops in activity, sync backlog). Audit logs for compliance (see Threat Model).  

# Security & Privacy

- **Data Classification:** Attendance data is “personal data” under India’s DPDP Act (identifiable student info plus timestamps). If capturing biometrics or health, that would be “sensitive personal data.” Many students are minors (coaching for school kids), so consider DPDP’s children’s data rules.  
- **Consent:** Obtain consent at admission for storing attendance. For minors, get verifiable parental consent【38L111L119】 (DPDP requires guardian consent for children’s data). Explain use of QR attendance in student/parent handbook.  
- **Authentication:** Role-based access (students see only their records; trainers see batch only; admins see all). Use strong auth (email/mobile OTP or SSO) and enforce password policies. Prefer token-based sessions (JWT) with short TTL.  
- **Authorization:** Strict server-side checks: trainers can only mark/edit attendance for their assigned batches and time windows. APIs verify user roles. Any edit action logged.  
- **Encryption:** TLS (HTTPS) for all network communication (scanner app ↔ backend). Encrypt sensitive fields (student IDs, timestamps) at rest in DB (AES-256)【38L178L182】. Local offline cache: encrypt with device key (Clappia notes “local encryption” of offline data)【34L122L130】.  
- **Data Retention:** Keep attendance records for statutory period (e.g. 5–7 years, per educational regulations). After student departs, archive or anonymize old data. Define and document retention policy.  
- **Logging & Auditing:** Maintain immutable audit trail: user, action (scan/mark/edit), timestamp, device ID, IP. These logs should be tamper-evident (write-once storage or append-only logs). Retain logs per compliance (e.g. 3–5 years)【38L178L182】.  
- **Access Control:** Principle of least privilege for admin tools. Multi-factor auth for admin accounts. Periodic review of user roles.  
- **Incident Response:** Prepare IR plan: notification procedures, data backup checks, forensic logging. Train admins to detect anomalies (e.g. abnormal attendance patterns or repeated scan errors).  
- **Privacy:** No sensitive info stored in QR code itself (only a GUID). Do not log or display student location unnecessarily. Disclose privacy policy: only use data for attendance. Comply with DPDP’s transparency requirements.  

# Threat Model

- **Assets:** Student identities; attendance records; schedules; reports; student QR tokens; backup data; admin credentials.  
- **Attackers:**  
  - *Student/Insider Attacker:* A student or colluding trainer trying to mark false attendance. They have valid QR or device access.  
  - *External Hacker:* Seeks to breach data (PII, attendance logs) or disrupt service (DoS).  
  - *Rogue Trainer/Admin:* Authorized user misusing access (altering attendance, leaking data).  
  - *Device Thief:* Someone steals a trainer’s device with cached data.  
- **Threats/Vectors:**  
  - **Proxy/QR Sharing:** Student gives their QR code (image or ID card) to another to scan. *Mitigation:* Dynamic session codes or time-limit windows; bind QR check to geofence (campus GPS) or device IMEI【32L126L134】. Use single-scan tokens per session. Monitor unusual patterns (e.g., same QR at two places).  
  - **Replay Attack:** Attacker reuses old QR data or network message. *Mitigation:* Sign QR data with timestamp; use one-time tokens (change per session) or session-specific secret; verify timestamp freshness. TLS prevents replay of network packets.  
  - **Clock Tampering (Offline):** Trainer changes device clock to avoid late marking. *Mitigation:* On sync, compare device timestamp with server time; flag anomalies. Store both device and server timestamps.  
  - **Duplicate Entries:** Offline cache syncing twice. *Mitigation:* Each attendance record has unique ID (student+session); on sync check DB for existing entry (clash detection). Clappia’s “duplicate prevention during sync” as best practice【34L162L170】.  
  - **Unauthorized Access:** Weak auth allows attacker to alter records. *Mitigation:* Strong auth, MFA, least privilege, session timeouts. Audit all edits.  
  - **Data Breach:** PII leak via insecure storage/API. *Mitigation:* Encrypt at rest, use HTTPS, pen-test API, apply input validation (prevent SQLi, etc.).  
  - **Denial of Service:** Attackers flood scan API or server. *Mitigation:* Rate-limit scan requests; offline mode absorbs user-side issues. Cloud hosting with DDoS protection.  
- **Risk Rating (Qualitative):**  
  - *Proxy attendance:* High likelihood & impact (cheating incidence common) – requires strong mitigation.  
  - *Data leakage:* Medium likelihood (targetable) & high impact (PII breach).  
  - *Admin misuse:* Low-medium likelihood, high impact on trust.  
  - *System downtime:* Low likelihood (with cloud infra), medium impact (operation halt).  
- **Mitigations:** As above plus: audit alerts for >X% attendance anomalies; periodic pen-testing; security reviews.  
- **Residual Risks:**  
  - Some buddy-punching may still occur if QR or device is shared in person. (Dynamic QR minimizes, but static student QR means trusting physical presence.)  
  - Offline data on stolen device (if not returned before sync) – mitigated by device PIN/encryption.  
  - Admin social engineering (phishing login) – partly mitigated by MFA/user training.  

**Sources:** Market and feature info from scanix, Camu, Clappia, and industry blogs【6L39L41】【7L94L102】【22L131L139】【15L102L107】; benefits of digital attendance and manual-cost data【21L89L98】【24L139L147】; fraud-mitigation research【32L126L134】; DPDP compliance notes【38L111L119】【38L178L182】; Clappia offline guide【34L122L130】【34L162L170】. All claims above are grounded in these references.  

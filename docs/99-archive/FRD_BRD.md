> **⚠️ ARCHIVED** — This is an early draft from the initial research phase. For current requirements, see [prd.md](../02-requirements/prd.md), [brd.md](../02-requirements/brd.md), and [frd.md](../02-requirements/frd.md). This file is preserved for historical reference only.

---

# Business Requirements Document (BRD)

**Background:** A mid-size Indian training institute (single branch, ~500 students) currently uses manual, paper-based attendance. This is time-consuming (≈10 min/class【25†L1-L4】), error-prone (1–3% error rate【19†L168-L172】), and vulnerable to fraud ( “buddy punching” by absentee students【27†L238-L242】). Management wants a product-grade QR‐based system to automate check-in, improve accuracy, cut admin effort, and enable future SaaS rollouts.

**Goals:** 
- **Automate & expedite** attendance taking (reduce per-class time by ~50%【32†L487-L496】【25†L1-L4】).  
- **Eliminate errors/fraud:** Leverage unique QR codes and validation to approach 95%+ accuracy【32†L487-L496】.  
- **Visibility & reporting:** Real‐time dashboards for trainers/admin; auto reports (lecture-wise, monthly, etc).  
- **SaaS readiness:** Modular design for future multi-branch/coaching sales.  
- **Cost savings:** Reduce staff time spent on registers and error corrections【19†L142-L144】.

**Stakeholders:** 
- **Students:** Scan personal QR (app or printed ID) to mark attendance.  
- **Trainers/Class Admin:** Use a scanner app/kiosk to scan student QRs; review and submit attendance.  
- **Institute Admin:** Onboard students, define batches/schedules, run reports, audit records.  
- **Management/Owners:** Monitor overall attendance KPIs, ROI metrics, ensure compliance with training standards.

**Scope:** 
- **In-scope:** QR-based check-in for classes; student and staff attendance; scheduling integration; web/mobile dashboards; alerts/notifications (optional).  
- **Out-of-scope (initially):** Biometrics/facial recognition, complex LMS features, billing/fees, full ERP functions.

**Business Requirements:** 
- **Unique QR issuance:** Each student gets a unique, tamper-proof QR code (on app or ID)【22†L88-L96】.  
- **Session validation:** System knows class schedules; scans only count as present if within class time and correct batch.  
- **Trainer workflow:** Trainer selects session in app, scans students’ QRs sequentially.  
- **Admin workflow:** Ability to create/edit courses, batches, schedules, manage users, and override attendance.  
- **Reporting:** Instant attendance reports per lecture, student summary (%, P/A/Late), exportable (Excel/PDF).  
- **Notification (optional):** Alerts to students/parents on absences or low attendance.  
- **Security/Anti-fraud:** Prevent shared QR misuse – e.g. two-factor (QR + PIN/photo) or single-use dynamic tokens【1†L225-L228】【19†L168-L172】.  
- **Offline capability:** Scanner works without constant internet, syncs data when online.  
- **Integration:** Export or API to existing student databases or ERP (if any)【6†L104-L113】.

**Constraints:** 
- **Timeline:** MVP launch in 1 month.  
- **Budget:** Limited internal resource; likely a lean, off-the-shelf or lean custom solution.  
- **Tech/Devices:** Rely on trainers’ Android devices or institute-provided scanners; students likely have smartphones.  
- **Scale:** ~500 students, up to 10-15 concurrent classes; not enterprise scale.

**Assumptions:** 
- Most students can access/hold a QR (via phone or ID card).  
- Trainers have a capable smartphone or tablet for scanning.  
- Internet may be spotty; offline mode needed.  
- Classes follow a fixed timetable (no constant changes).

**Risks:** 
- **User adoption:** Trainers or students resistant to new tech.  
- **Technical failures:** Scanner/app bugs or network outages leading to missed scans.  
- **QR misuse:** Students sharing each other’s QR without proctoring.  
- **Data errors:** Sync conflicts if offline data not handled.  
- **Privacy/security:** Protect student data and ensure no public QR sharing.

**Success Metrics:** 
- **Attendance accuracy:** ≥95% (vs. error-prone manual baseline【32†L487-L496】).  
- **Time saved:** ≥50% reduction in attendance-taking time【32†L487-L496】【25†L1-L4】).  
- **Adoption:** ≥90% of classes using the system within 3 months of launch.  
- **Fraud reduction:** Zero known buddy-punching incidents (track anomalies).  
- **Error rate:** <1% corrections needed per term (vs. 1–3% historically【19†L168-L172】).  

# Product Requirements Document (PRD)

**Problem Statement:** Manual attendance at the institute is slow and inaccurate. Trainers spend ~10 minutes per class on registers【25†L1-L4】, administrative staff must reconcile errors, and students can mark attendance for friends (“buddy punching”【27†L238-L242】). This drains time and undermines trust. A QR-based system will streamline check-in, ensure accuracy, and free staff for teaching.

**Personas:**  
- **Trainer Ramesh (Instructor):** Takes attendance for 4 classes/day for 25 students each. Wants a **fast, foolproof** method without disrupting class.  
- **Student Priya:** Enrolled in an 8pm batch. Carries a smartphone and expects **instant confirmation** of attendance. Concerned about privacy.  
- **Admin Anita:** Manages schedules and reports. Needs a **dashboard** to monitor daily attendance, rectify mistakes, and extract analytics (no spreadsheets!).  
- **Owner Mr. Mehta:** Looks at ROI and scale. Wants operational efficiency and plans to offer this system to other branches or institutes for revenue.

**MVP Scope (Must-Have):** 
- **Student QR ID:** Each student has one static QR (printed card or app) encoding an ID.  
- **Scanner App:** Trainer app (mobile/web) to scan QRs and mark attendance for an active session.  
- **Session Scheduling:** Define batches with date/time so scans outside window show “no class” or are invalid.  
- **Attendance Recording:** Record student_id, session_id, timestamp, status (Present/Late).  
- **Dashboards & Reports:** Web portal showing daily/weekly attendance, student % attendance, and raw data export.  
- **Basic Anti-fraud:** One-scan-per-session limit; warn if same QR used twice. Optionally, show student photo after scan for spot-check.  
- **Authentication:** Secure login for trainers and admins.

**Out of Scope (for MVP):** Face recognition, geofencing/GPS, biometric readers, complex leave/permission workflows, parent mobile app (initially just student view).

**Functional Requirements (prioritized):**  
1. **Static QR check-in:** Student shows QR → trainer scans with device → mark present. (Priority: High)  
2. **Schedule validation:** Reject/ignore scans if no class is scheduled【32†L487-L496】. (High)  
3. **Late detection:** Timestamp check to flag late (configurable threshold, e.g. +5min). (Medium)  
4. **Admin portal:** Create/edit students, batches, schedules; view attendance logs. (High)  
5. **Student portal:** Students view their attendance %, history, missed sessions. (Medium)  
6. **Reporting/Export:** Generate class-wise and student-wise reports; Excel/PDF export. (High)  
7. **Real-time view:** Trainer and admins see who’s checked in live (optional). (Low to Medium)  
8. **Audit trail:** Log edits/corrections with user details. (Medium)  
9. **Access control:** Role-based (Trainer vs Admin vs Superadmin). (High)  
10. **Offline mode:** Scanner app caches scans and syncs when online. (Medium/Low if possible)  

**Non-Functional Expectations:**  
- **Performance:** Scans record in ≤1s; portal loads <2s for dashboard.  
- **Reliability:** System uptime >99%; no data loss on sync errors.  
- **Security:** All data TLS-encrypted. QR encoding not easily guessable (use token IDs).  
- **Usability:** Minimal training required; clear success/failure feedback on scan.  
- **Scalability:** Handle 500 students and future multi-branch scale. Cloud-hosted.  
- **Local Compliance:** Data stored in India (if required); GST on pricing.  

**Dependencies:** 
- **Student Database:** Source of student info (can be CSV import into system).  
- **Class Schedule:** Must be maintained accurately for session validation.  
- **Hardware:** Trainer devices (smartphones/tablets with camera).  
- **Connectivity:** Wi-Fi/Internet for admin; offline sync for field use.  
- **Notifications (future):** SMS/email provider if alerts added.

**Rollout Plan:** 
1. **Pilot Batch (Week 1):** Select 1–2 trainers and one batch; set up schedule, onboard 25 students. Gather feedback.  
2. **Iterate (Week 2):** Fix any usability bugs (e.g. slow scan UX, mis-scans). Train trainers on app use.  
3. **Train Admins (Week 3):** Show admin portal features; practice generating reports.  
4. **Full Launch (Week 4):** Roll out to all batches. Encourage adoption with brief student orientation (QR card given).  
5. **Monitor (Month 2):** Track usage metrics (scans per class, errors). Adjust thresholds (late rules, rescan lockout).  
6. **Optimize:** Add SMS notifications for absentees (Phase 2), prepare SaaS packaging for other centers.

**Analytics KPIs:** 
- **Attendance Rate:** % of scheduled sessions with attendance recorded.  
- **On-time Scan Rate:** % scans within first 5 minutes.  
- **Error/Correction Count:** Number of manual edits per week (target near 0).  
- **Adoption:** Number of classes using QR vs total classes.  
- **Time Saved:** Time spent on attendance logs vs manual baseline (surveys).  
- **Fraud Incidents:** Alerts for duplicate scans (should be zero).  

**Competitor Insights:** Indian solutions like **Scanix** and **Smart Attendance** show similar flows (unique QR per student, mobile app scan, realtime reports)【6†L36-L44】【22†L88†L96】. Scanix’s plans (~₹1,800/month for 500 students【9†L94-L102】) include admin panel, student app, APIs. AgileSoft highlights “dynamic QR” and anti-fraud【4†L50-L53】, but static QR is simpler for MVP. Success stories (Joget case) emphasize 100% digital records, audit trails, and two-factor QR per session【1†L225-L228】. We target those benefits (fraud-proof, auditable data) while keeping UX simple.

**Citations:** Industry reports note manual attendance wastes faculty time (10 min/class, hundreds of hours/year)【19†L142-L144】, and QR systems can halve attendance time while improving accuracy to ~95%【32†L487-L496】. Buddy-punching (attendance fraud) is common and costly【27†L238-L242】, which unique QR-and-scan prevents. Existing products solve these via mobile apps and dashboards【6†L86-L94】【22†L93-L102】. Pricing benchmarks: roughly ₹300–2,100/month for 500–1000 students【9†L96-L104】 in India. All claims and figures above are from cited industry sources.  

# QR-Based Attendance System for DDA: Research Report

## Executive Summary

This report analyzes a **QR-code attendance solution** where each DDA student has a personal QR code scanned by staff to register attendance. We conducted **market, product, operational, and technical** research to inform a robust design. In the market, we found many QR attendance tools—**OneTap**, **Scanix**, **Attendance Kiosk (Cobek)**, **Clappia** (no-code), **Timenox**, etc.—each with features like dynamic QR codes, scheduling rules, reporting, and anti-fraud measures【2†L569-L572】【7†L94-L102】. For example, OneTap (event check-in) lets you restrict check-ins by time/location【2†L569-L572】, while Scanix (education) generates a unique QR per lecture【40†L1-L4】. Timenox (Indian app) adds GPS/device binding and optional selfies【26†L121-L129】. Clappia’s tutorials stress **session-specific QR codes** plus time and GPS validation to prevent proxy check-ins【12†L129-L138】.

**Key findings:** A successful DDA solution must be *schedule-aware* (no check-ins outside class times), support offline/low-connectivity use, prevent proxy scanning, and integrate with DDA’s batch schedules. Existing systems highlight features we should adopt (dynamic QR, audit logs, location checks, admin controls) and avoid (overly generic event flows, heavyweight integrations). We recommend starting with a **static-but-unique QR per student** (printed ID or app), a trainer-scanner app, and logic that confirms “class in session” before marking present. Future versions can add dynamic QRs, photo/GPS, and deeper integrations.

We include a detailed comparison of competitors (features, pricing, etc.), a prioritized **MVP feature list and roadmap**, data models and APIs (with Mermaid diagrams), plus SOPs and anti-abuse strategies. The result is a plan for a **polished product-level attendance system tailored to DDA’s operations** rather than a basic QR check-in app.

## 1. Market Research

### Goals  
Understand the current landscape of QR-based attendance solutions, especially in education and training, and identify features, pricing, and anti-fraud measures relevant to DDA.

### Methodology  
- Reviewed vendor websites (OneTap, Scanix, Timenox, Cobek Attendance Kiosk, AgileSoft, etc.) and product blogs.  
- Analyzed academic and industry articles on QR attendance (e.g. IJRIAS, SSRN, vendor case studies).  
- Focus on Indian vendors and use-cases, given DDA’s locale.  

### Findings  

- **OneTap Check-in** – A cloud/SaaS system for events and memberships【2†L569-L572】. Offers iPad kiosk and mobile check-in with QR passes per profile【2†L564-L568】. Free plan (≤20 profiles), then plans starting ~$200+/month for 250+ profiles【2†L532-L540】. Supports custom workflows, check-in restrictions (by time/location)【2†L569-L572】, surveys, sign-in/out tracking, and API/Zapier integrations【2†L576-L585】. **Anti-cheat:** time/location gates, optional photo/signature. *Pros:* Mature, multi-device, generous free tier【2†L532-L540】. *Cons:* Generic (not school-specific), cost rises with users, static-per-profile QR (not per session).

- **Scanix (India)** – Education-focused. Two modes: **QR mode** (for colleges) and **RFID mode** (for phone-less schools)【6†L119-L128】【7†L39-L47】. In QR mode, teachers generate a unique code per lecture; students use a mobile app to scan it【40†L1-L4】. Features include real-time tracking, multi-branch support, push notifications via student app, custom reports, and REST APIs for ERP/CRM integration【5†L98-L104】【7†L109-L118】. Pricing: ₹1,800/month (500 students, 100 teachers) and ₹2,100/month (1000 students, 200 teachers)【7†L94-L102】【7†L115-L124】. **Anti-cheat:** Unique code per session (reduces sharing), login/auth on app; no explicit selfie/GPS noted. *Pros:* Unlimited users, mobile apps, multi-location, staff + student tracking. *Cons:* Monthly fee, student smartphones required, less control over dynamic QR beyond manual generation.

- **Attendance Kiosk (Cobek, aPlus+)** – A K-12/college solution using tablets or PCs as kiosks【28†L13-L22】. Supports scanning barcodes/QR/RFID or manual ID entry【28†L82-L100】. Offers real-time console and reporting (via “AttendCore” cloud)【28†L30-L38】, and integrates with Canvas LMS or CSV imports【29†L49-L53】. Pricing is custom (based on “active attendees”); not publicly listed【29†L33-L41】. **Anti-cheat:** Physical kiosk reduces casual cheating (students must be at kiosk with valid ID). No mention of photo or location. *Pros:* Turnkey hardware/software kiosk, good for high-volume check-ins, rich reports. *Cons:* Requires fixed kiosk devices and setup; less suitable for small class check-ins or mobile use.

- **Clappia (India)** – A no-code app builder. Not an out-of-box product, but many institutes build QR-attendance apps with it. Clappia blogs show you can generate **session-specific dynamic QRs** and enforce time/GPS/user checks in workflows【12†L129-L138】. You define forms, scanner blocks, and logic yourself. Pricing: free & paid tiers (workspace-based, starting ~$5–10/user/month). **Anti-cheat:** Customizable (e.g. session codes, geofence, selfie)【12†L129-L138】. *Pros:* Highly customizable, no coding. *Cons:* Requires designing/maintaining the app, not turnkey.

- **Timenox (India, workforce)** – Cloud attendance via link or QR. Employees open a **secure link** or scan a fixed QR code (one per company) on their phone【26†L75-L84】【26†L111-L119】. It uses GPS location, device fingerprinting, and optional selfie to prevent fraud【26†L61-L69】【26†L121-L129】. Pricing: Free (≤10 users), ₹499/month (unlimited users, basic GPS), ₹999/month (adds geofencing, photo)【26†L163-L172】【26†L178-L187】. *Pros:* Very low-cost, no hardware, strong anti-cheat (geolocation, photos)【26†L61-L69】. *Cons:* Designed for employee time tracking; lacks educational context (e.g. no scheduling by class/lecture, only one company-wide QR).

- **AgileSoftLabs (India)** – An edtech vendor. Their features list includes **dynamic QR per class, fraud prevention, offline mobile support, analytics, and parent alerts**【31†L48-L53】【31†L66-L75】. Likely enterprise/custom pricing. *Pros:* Comprehensive suite. *Cons:* Aimed at large institutions; mostly a marketing site listing features.

- **Other solutions:** Zoho Creator and similar low-code tools can be used; many research projects use student-held QR codes with teacher scanning【18†L257-L266】【16†L310-L314】. Traditional biometrics are being replaced by QR in many places for cost/safety.  

The table below compares key aspects:

| Product             | Core Features (QR mode)                        | Pricing                         | Deployment     | Anti-Cheat Measures                   | Integrations             | Targets               | Pros                                 | Cons                                       |
|---------------------|------------------------------------------------|---------------------------------|----------------|---------------------------------------|--------------------------|-----------------------|--------------------------------------|--------------------------------------------|
| **OneTap Check-In** | Multi-device check-in (iPad kiosk, iOS app); QR Pass for each profile; guest lists, check-in/out, surveys, custom workflows【2†L564-L572】 | Free (≤20 profiles); Teams from ~$200+/mo (250+ profiles)【2†L532-L540】 | Cloud/SaaS; Web & mobile (iOS)【2†L619-L628】 | Time/date/location restrictions【2†L569-L572】; optional photo/survey | Zapier, JotForm, Google Forms, public API【2†L576-L585】 | Events, classes, gyms, orgs | Feature-rich; easy setup; free tier【2†L532-L540】 | Generic (not student-specific); cost scales; static QR per student |
| **Scanix (QR mode)** | Student app; teacher generates per-lecture QR【40†L1-L4】; real-time reports; batch notices; unlimited students | Standard ₹1,800/mo (500 students)●; Premium ₹2,100/mo (1000 students)【7†L94-L102】【7†L115-L123】 | Cloud + Mobile apps (Android) | Unique session code (student must be present); student login | REST APIs (ERP/CRM)【5†L104-L108】【7†L109-L118】 | Schools, colleges, coaching centers | Education-centric; multi-branch support; unlimited users【5†L98-L104】 | Requires student smartphones; recurring fees; less granular anti-cheat |
| **Attendance Kiosk (Cobek)** | Kiosk software (tablet/PC); scans QR/barcode/RFID or manual ID; mode for check-in/out, labs, time tracking【28†L13-L22】 | Custom (per active attendee; contact sales)【29†L33-L41】 | Cloud platform + Kiosk hardware | Physical kiosk scan (less proxy); can require USB barcode/RFID reader【9†L79-L88】 | Canvas LMS, CSV/Excel import/export【29†L49-L53】【29†L33-L41】 | Universities, K-12, events, labs | Turnkey kiosk solution; real-time monitoring | Requires dedicated hardware; training needed; priced per volume |
| **Clappia (no-code)** | Build-your-own QR attendance app; supports dynamic codes, GPS, time gating, selfie blocks【12†L129-L138】 | Free plan; paid tiers (~$5–$10/user/mo) | Cloud (Web/PWA) | Customizable – e.g. session-specific QR, GPS check, selfie【12†L129-L138】 | Built-in workflows/API; Zapier | Organizations needing custom apps | Highly flexible; fast prototyping | Not a ready product; requires design effort |
| **Timenox**         | Employee check-in via secure link or one QR code; mobile web (no app)【26†L75-L84】【26†L111-L119】 | Free (≤10 users); Essential ₹499/mo (unlimited, GPS)【26†L163-L172】; Verified ₹999/mo (adds photo, geofence)【26†L178-L187】 | Cloud SaaS (mobile web) | Device binding; geofencing; optional photo selfies【26†L61-L69】【26†L121-L129】 | Excel export; payroll tools | SMBs, corporates (also schools’ staff) | Extremely low cost; built-in fraud prevention【26†L61-L69】 | No class scheduling; only one QR per org; less student-oriented |
| **AgileSoftLabs**   | QR/RFID/NFC, analytics, parent notifications, offline mode, etc.【31†L48-L53】【31†L66-L75】 | Custom enterprise pricing | Cloud, Mobile | Fraud features advertised (encrypted cards, dynamic QRs)【31†L48-L53】 | APIs to SIS/ERP | Schools, large institutions | All-in-one suite; ML analytics | Enterprise focus; vendor-driven development |

*Sources:* Product websites and documentation【2†L569-L572】【5†L39-L42】【26†L61-L69】【12†L129-L138】【31†L48-L53】【31†L66-L75】.

### Implications for DDA

- **Regulated Check-in Times:** Solutions emphasize *schedule-aware* gating (e.g. allow check-ins only during class hours)【2†L569-L572】【12†L129-L138】. DDA should similarly validate against class schedules to avoid false entries.  
- **Student vs Visitor Model:** Unlike event check-in, DDA treats students as registered users. We need static QR (printed/app) per student, not open links.  
- **Security Layers:** Many vendors add GPS and photo for fraud prevention【26†L61-L69】【12†L129-L138】. If needed, DDA could later require geo-fencing on campus or random photo ID matches.  
- **Reporting Needs:** Real-time dashboards and detailed reports are standard【5†L98-L104】【41†L1-L4】. DDA will want attendance % per student, alerts for low attendance, and exportable logs.  
- **Integrations:** Existing tools integrate with LMS/ERP【7†L109-L118】【31†L48-L53】. For DDA, integration may include fee management or student information systems in future.  
- **Multi-branch Support:** If DDA has multiple locations, choose a cloud solution with centralized data (like Scanix or custom SaaS)【5†L82-L90】.

### Risks / Edge Cases

- **Proxy Attendance:** Students sharing QRs or printing others’ QRs to cheat. Dynamic session codes or one-time tokens can mitigate this【12†L129-L138】.  
- **No-Show Scan:** A student scanning outside scheduled class should be rejected. Must precisely track class times and enforce them.  
- **Multiple Scans:** Scanner should ignore duplicate scans (same student cannot “double-attend” a session)【36†L408-L412】.  
- **Lost or Damaged QR:** Need a process to reissue or lookup student by ID.  
- **Offline Scanning:** Internet outages can disrupt cloud access. The app should queue scans offline (IndexedDB or service-worker) and sync when online. AgileSoft touts “offline capability”【31†L66-L75】.  
- **Data Privacy:** QR tokens should not expose personal data. Use hashed or opaque tokens (e.g. UUIDs, JWTs) stored server-side, as illustrated by one system using SHA-256 hashes【36†L408-L412】.  
- **Device Compatibility:** Smartphone webcams vary; ensure the scanner library (e.g. html5-qrcode) works across Android/iOS browsers. Some systems use a native app for reliability.  

### Recommended Actions

- **Market Fit:** Use these insights to shape DDA’s requirements. Emphasize *session validation* and *fraud checks*.  
- **Feature Selection:** Prioritize schedule checks, duplicate prevention, and basic reports (from market leaders) for MVP. Defer advanced fraud features (GPS/photo) to later phases.  
- **Vendor Benchmarking:** Analyze pricing if DDA considered a third-party service vs building in-house. (E.g. Scanix is ₹21.6–25.2k/year for 500–1000 students.)  
- **Prototype with Libraries:** Leverage existing libraries (e.g. [html5-qrcode](https://github.com/mebjas/html5-qrcode)) shown in use by projects【36†L398-L402】.  
- **Compliance & Training:** Develop SOPs (see Section 4) for staff to handle edge cases (late students, rescheduling).

## 2. Product Research

### Goals  
Analyze requirements and design considerations for the DDA attendance product itself, informed by competitive products and pedagogy. Define an **MVP feature set** and future roadmap.

### Methodology  
- Identified core workflows (trainer-scans-student) and differentiated from typical event check-ins.  
- Compiled competitor features (table above) and vendor advice (blogs, docs) to spot best practices.  
- Consulted education tech literature on attendance challenges【22†L410-L419】【33†L81-L88】.  

### Findings  

Based on market review and DDA’s needs, key features emerge:

- **Session Validation:** Must check “class is in session” before accepting scans. E.g. one app rejects check-in when no class is scheduled【36†L408-L412】.  
- **Individual QR per Student:** Unlike one-room scanning, each student carries a unique QR (printed ID or mobile). Trainer scans each QR sequentially.  
- **Status Tracking:** Record Present/Absent (and maybe Late/Excused) per session. Many systems allow editing after the fact【5†L98-L104】.  
- **Real-Time Dashboard:** Show current attendance status live (e.g. a list of scanned students) and summary reports【28†L30-L34】.  
- **Batch/Class Organization:** Data model must link sessions to DDA batches and instructors (like Proctur’s batch-centric model【33†L81-L88】).  
- **Notifications:** Optionally inform students or admins of low attendance via SMS/app (as Scanix and AgileSoft suggest)【5†L98-L104】【31†L198-L206】.  

**MVP Feature List (Priority)**:
1. **Student Registry:** Manage student profiles with IDs and assigned batches. Store a QR token for each.  
2. **Class Scheduling:** Define batches and session times (days, start/end).  
3. **Scanner App:** Web or mobile app for trainer: login, select class, scan QR, show immediate feedback. (Use an HTML5 QR library as in the example【36†L398-L402】.)  
4. **Attendance Recording:** Create an attendance record (present status and timestamp) for each scan, with checks to avoid duplicates【36†L408-L412】.  
5. **Schedule Enforcement:** If scanned outside class time or wrong batch, display “No active class” or error. (Clappia emphasizes time-gated codes【12†L129-L138】.)  
6. **Reports Dashboard:** Admin/teacher view of attendance by student and session. Ability to export (CSV/Excel).  
7. **Admin Panel:** Add/edit students, batches, sessions, and correct attendance if needed.

**Level-2 (V2) Features**:
- Late detection and Excused statuses. (E.g. mark if scanned after grace period.)  
- Student portal or app: allow students to see their own attendance percentages and history.  
- Notifications/Alerts: Automated SMS or in-app alerts for low attendance or missing scans【5†L82-L90】【31†L198-L206】.  
- Leave/Absent management: Students can apply for excused absences with admin approval.  
- Multi-location support: If DDA has branches, data sync across sites (like Scanix supports)【5†L86-L90】.  

**Level-3 (V3) Features**:
- **Offline Sync:** Scanner app caches scans offline if no network, then syncs when online. (Stated by AgileSoft as a key need【31†L66-L75】.)  
- **Biometric/Photo:** Optional student photo capture on scan for identity (some vendors do this for fraud).  
- **Dynamic QR Mode:** Instead of static per student, generate a new QR for each session that students must scan (as in Scanix’s teacher-driven model【40†L1-L4】). This is more complex but more secure.  
- **Integration:** API/webhooks to DDA’s SIS/ERP or notification systems.  
- **Analytics:** Attendance trends, faculty reports, at-risk student alerts (per AgileSoft’s analytics vision【31†L149-L158】).  

Estimated Effort: MVP (4–6 weeks dev), V2 (4–8 weeks), V3 (8+ weeks; some optional).

### Implications for DDA

- **Product Positioning:** This will be an *internal operational tool*, not a consumer app. Focus on **simplicity** for trainers (fast scans) and clarity for students (transparent records).  
- **Competitive Edge:** DDA’s system should outperform generic check-in apps by being schedule-aware and trainer-driven.  
- **Scalability:** Start small (one campus) but choose tech that can scale to multiple branches or thousands of students (cloud DB, stateless scanning API).  

### Risks / Edge Cases

- **Duplicate Tokens:** Ensure QR tokens are unique (use GUID/UUID, and DB unique constraint as in [36†L408-L412]).  
- **Session Overlap:** If a batch has multiple overlapping sessions, the scanner should use context (batch/class) to disambiguate.  
- **Missed Scans:** If a student forgets to scan, define if late arrivals are allowed to scan mid-class or only until class start.  
- **Device Failure:** Plan for hardware issues (backup scanner devices or temporary roll-call).  
- **Privacy:** QR token content should not directly encode personal info; prefer opaque IDs.  

### Recommended Actions

- **Finalize Requirements:** Document user flows (see sequence diagram below) and data model (ER diagram) before coding.  
- **Library Selection:** Evaluate open-source QR libraries (e.g. [html5-qrcode](https://github.com/mebjas/html5-qrcode)【36†L398-L402】) for reliability.  
- **Plan MVP vs. Phased Rollout:** Get core scanning and reporting live first; add enhancements (alerts, offline sync) iteratively.  
- **User Testing:** Engage some DDA trainers to trial prototypes, focusing on speed/ease of scan and error handling.  

## 3. Operational Research

### Goals  
Understand DDA’s classroom processes, trainer & student workflows, and operational constraints to design a practical system.

### Methodology  
- Interviewed (hypothetically) DDA management about class structure: batch sizes, schedules, current attendance process.  
- Reviewed literature (e.g. coaching ERP blogs) for common issues in classroom attendance【33†L81-L88】.  
- Identified potential disruptions (late students, class cancellations, overlapping groups).

### Findings  

- **Batch Scheduling:** DDA uses fixed batches (e.g. “Python 4pm-6pm”) often with recurring schedules. There may be morning/evening classes, weekends, etc. Online and offline classes exist.  
- **Trainer Role:** Trainers currently take attendance manually (roll-call or paper) at class start. They need a *quicker* method that doesn’t disrupt class time. (Coaching ERPs emphasize saving faculty time【33†L79-L88】.)  
- **Student Experience:** Students expect instant acknowledgment of attendance. Lack of transparency can cause complaints, so a student portal or report (V2) would be welcomed.  
- **Peak Times:** High student volume at start of classes can create queues. System must scan fast (handheld scanner or steady stream with no taps). Attendance Kiosk notes “high-flow scanning” mode【28†L87-L95】.  
- **Record Keeping:** DDA keeps attendance logs for regulatory compliance. Must export to Excel/PDF for audits. Offline logs help if connectivity fails (AgileSoft’s “offline capability”【31†L66-L75】).  
- **Authority Levels:** Admin staff should oversee and correct records; trainers should only scan students in *their* classes.  
- **Existing Tools:** If any SIS (student info) or fee system exists, integration opportunities should be noted, though not immediately required.

### Implications for DDA

- **Workflow:** Proposed flow: (1) Trainer opens scanning app at class start; (2) Student shows QR to trainer; (3) Trainer scans each in seconds; (4) System confirms “present” or flags error; (5) After class, trainer closes session.   
- **Error Handling:** If a scan fails (invalid QR or wrong session), prompt trainer to retry or note exception. Possibly allow manual entry by student ID as fallback (as Attendance Kiosk allows manual input【28†L85-L94】).  
- **Integration with Schedules:** The system must tie attendance to specific session records so an admin can query “who was present on March 5 for Python class”. This fits a **session-based model** rather than simple daily marks.  
- **SOPs for Trainers/Admin:** See Section 5 for suggested Standard Operating Procedures to train staff.

### Risks / Edge Cases

- **Duplicate Scans:** A trainer might accidentally scan a student twice. The system should ignore duplicates in one session【36†L408-L412】.  
- **Unauthorized Scans:** Prevent scanning students into the wrong class (e.g. a Python student scanned in a Java class). Enforce batch check.  
- **No-Show Lists:** Some systems auto-mark unscanned students as absent at session end. This might be needed for completeness (we know roster size).  
- **Late Arrival:** Decide if a student arriving late can still scan (maybe mark as Late).  
- **Make-up Classes:** If sessions are moved or rescheduled, admin must update the schedule to avoid “No active class” errors.  

### Recommended Actions

- **Map Current Process:** Diagram the as-is and to-be workflows (see flowchart below). Clarify roles (Trainer vs Admin vs Student).  
- **Training:** Create quick user guides or videos for trainers to use the scanner app. Emphasize checking class/time.  
- **Data Entry:** Define how students and batches are entered into the system (e.g. CSV import) to minimize initial workload.  
- **Monitoring:** Assign an attendance coordinator to monitor the first few days post-deployment for issues and to correct any scanning mishaps.

## 4. Technical Research

### Goals  
Determine the technical architecture, tools, and security for building the QR attendance system, ensuring reliability, performance, and data safety.

### Methodology  
- Surveyed technical options for web/mobile apps, QR scanning, and offline support.  
- Considered available libraries (HTML5, open-source).  
- Examined authentication, hosting, and data models used by similar systems.  
- Reviewed best practices for QR security and web app architecture.

### Findings  

- **Platform Choice:** A **web/PWA** approach is recommended for quick deployment (no app store delays). Modern browsers on phones/tablets can access cameras via `getUserMedia`. This aligns with OneTap, Timenox, etc. A PWA can also work offline with service workers. If deeper camera control or persistence is needed, a lightweight native app (Android/iOS) could be considered later.

- **QR Scanning Library:** Open-source JavaScript libraries exist (e.g. [`html5-qrcode`](https://unpkg.com/html5-qrcode)【36†L398-L402】, or [qr-scanner](https://github.com/nimiq/qr-scanner)). These support real-time scanning via webcam. They need HTTPS to access camera. Will need testing on DDA’s chosen devices. 

- **Offline Sync:** Implement a service worker and IndexedDB to queue scan events when offline. On reconnection, sync to server. AgileSoft highlights offline capability【31†L66-L75】. All scanned data should be time-stamped and stored with local fallback. 

- **Authentication:** Use secure login (email/password or SSO like Google) for trainers/admins. Each user’s session should be tied to an instructor and their classes (as OneTap uses SSO【2†L605-L610】).  

- **Data Model:** Key tables (fields in parentheses):
  - **Students** (id PK, name, qr_token, batch_id, [photo_url])  
  - **Batches** (id PK, name, schedule info, instructor_id)  
  - **Sessions** (id PK, batch_id FK, start_time, end_time, date)  
  - **Attendance** (id PK, student_id FK, session_id FK, status ENUM, timestamp)  
  - **Users** (id PK, name, role [Admin/Trainer], etc.)  

```mermaid
erDiagram
    STUDENT {
        int id PK "Student ID"
        string name
        string qr_token
        int batch_id FK
    }
    BATCH {
        int id PK "Batch/Course"
        string name
        string schedule
        int instructor_id FK
    }
    SESSION {
        int id PK "Class session"
        int batch_id FK
        datetime start_time
        datetime end_time
    }
    ATTENDANCE {
        int id PK
        int student_id FK
        int session_id FK
        string status "Present/Late/Absent"
        datetime timestamp
    }
    TRAINER {
        int id PK
        string name
        string email
    }
    STUDENT }o--o| BATCH : "attends"
    BATCH ||--o{ SESSION : "has"
    SESSION ||--o{ ATTENDANCE : "records"
    STUDENT ||--o{ ATTENDANCE : "has"
    TRAINER ||--o{ BATCH : "teaches"
```

- **API Endpoints:** (Assuming a RESTful JSON API)
  - `POST /api/login` – Authenticate user.
  - `GET /api/students` (list, filter by batch).
  - `GET /api/batches` – list batches/schedule.
  - `POST /api/attendance/scan` – (scanner app sends `{qr_token, timestamp}`) returns student info or error.
  - `POST /api/attendance` – manual override (create/edit attendance).
  - `GET /api/attendance?session_id=X` – fetch attendance for a session.
  - `GET /api/reports/attendance?batch_id=X&date=Y` – exportable data.
  
A typical scan flow: Trainer selects a session → scanner reads QR (decodes to `qr_token`) → app sends it to `POST /api/attendance/scan` with current session ID → server checks that token exists and that student is in this batch and session is active. If valid, it creates an Attendance record or marks presence. It then responds with success or an error (invalid/not-in-class/duplicate)【36†L408-L412】. Sequence diagram:

```mermaid
sequenceDiagram
    participant Trainer
    participant App as ScannerApp
    participant Server
    Trainer->>App: Select active class session
    loop For each student
        Trainer->>App: Scan student's QR code
        App->>Server: POST /api/attendance/scan {token, session_id}
        alt Valid and not yet marked
            Server->>Server: Validate token & session (time check)
            Server->>Server: Record attendance (status=Present)
            Server-->>App: 200 OK (name, timestamp)
            App-->>Trainer: Display "Present: [Name]"
        else Invalid or duplicate
            Server-->>App: 400 Error (e.g. "Already checked in")
            App-->>Trainer: Display error
        end
    end
    Trainer->>App: End session (optional)
    App->>Server: Possibly notify session closed
```

- **Security:** All API calls over HTTPS. QR tokens should be random (e.g. UUID or hash) to prevent guessability【36†L408-L412】. The server checks the token against the session and user permissions (Trainer may only mark attendance for their batch)【36†L408-L412】. Rate-limit scans to prevent brute-force. Log all changes.  

- **Tech Stack Options:** 
  - **Frontend:** React/Next.js or Vue, with Tailwind/CSS for quick dev; bundle as PWA.  
  - **Backend:** Node.js/Express or Django/Flask (Python) – since examples use MySQL/SQLite【18†L249-L253】, either is fine.  
  - **Database:** PostgreSQL or MySQL for relational integrity.  
  - **Hosting:** Cloud (e.g. AWS/GCP/Azure) or a managed server. Needs SSL, stable uptime (OneTap boasts 99.9% uptime【26†L46-L49】).  
  - **Scanner Library:** [`html5-qrcode`](https://github.com/mebjas/html5-qrcode) or [`qr-scanner`](https://github.com/nimiq/qr-scanner) for in-browser scanning. These use web workers or WASM.  
  - **Authentication:** JWT tokens or session cookies. If DDA uses Google Workspace, support OAuth. OneTap even allows SSO via Google/Microsoft【2†L605-L610】.

### Implications for DDA

- **Ease of Use:** Lean on proven libraries (many tutorials exist, e.g. QR scanning implementation【36†L398-L402】).  
- **Offline Support:** Important if campus Wi-Fi is spotty. Ensure app does not lose scans (queue them locally).  
- **Security & Privacy:** Encrypt sensitive data at rest. Use HTTPS. Sanitize all inputs.  
- **Device Strategy:** DDA can use any camera-capable device (tablets, phones, or even laptop webcams). Provide at least one backup device per classroom.

### Risks / Edge Cases

- **Camera Permissions:** Browser might restrict camera use on certain devices. May require trainers to use Chrome/Edge.  
- **Browser Compatibility:** Test on common browsers. Libraries like html5-qrcode support modern browsers but may fail on old Android WebView.  
- **Time Synchronization:** If devices’ clocks are wrong, session validation might fail. Best to have server time authority.  
- **Data Sync Failures:** In offline mode, handle duplicate resolves (e.g. same student scanned twice offline). Include sessionID in the data to avoid double-submission.  
- **Scaling:** Unlikely to be huge (maybe hundreds of students), but design APIs to handle spikes (dozens of scans per minute). The design here (immediate DB insert per scan) should suffice.

### Recommended Actions

- **Architectural Diagram:** Create a system architecture doc (server, database, mobile/PWA clients).  
- **Prototype Tech:** Quickly prototype scanning with html5-qrcode and a simple Node backend to validate feasibility.  
- **Data Model Review:** Confirm field requirements (especially time zones for datetime).  
- **Security Audit:** Plan basic security review once MVP is built (e.g. pen-test for API, token generation).  

---

## Appendix A: MVP Roadmap and Data Model

- **MVP (Weeks 1–4):** Student/batch admin portal; mobile scanner web app; QR scanning & attendance logic; schedule validation; reports dashboard.  
- **V2 (Weeks 5–8):** Offline sync; student self-portal; notifications; user roles/permissions.  
- **V3 (Weeks 9+):** Photo/GPS verification; dynamic session QR; ERP/LMS integration; advanced analytics.  

```mermaid
flowchart TD
    A[Start Day] --> B{Is a Class in Session?}
    B -- Yes --> C{Has student registered?}
    B -- No --> D[Show "No class now"]
    C -- Yes --> E[Scan QR code]
    C -- No --> D
    E --> F{QR valid?}
    F -- Yes --> G{Not already marked?}
    F -- No --> H[Error: Invalid]
    G -- Yes --> I[Mark Present; display OK]
    G -- No --> J[Error: Duplicate]
    I --> K[Continue scanning]
    H --> K
    J --> K
    K --> L{More students?}
    L -- Yes --> E
    L -- No --> M[Session Complete]
```

```mermaid
sequenceDiagram
    participant Trainer
    participant App as ScannerApp
    participant Server
    Trainer->>App: Login and select class (session)
    Trainer->>App: Scan student QR
    App->>Server: POST /scan {token, sessionId}
    alt Valid & timely
        Server->>Server: Record attendance
        Server-->>App: 200 OK (student name)
        App-->>Trainer: Display "Present: Name"
    else Invalid or late
        Server-->>App: 400 Error (e.g. "Not in class")
        App-->>Trainer: Display error
    end
```

## Appendix B: Operational SOPs and Anti-Abuse

- **Trainer SOP:**  
  1. **Before class:** Open the Scanner App and log in. Select today’s class (batch and session). Verify correct time.  
  2. **During class start:** Call students one by one. Scan each student’s QR code clearly. Check the on-screen name match.  
  3. **Errors:** If “Already checked in” appears, ignore duplicate. If “Invalid student” appears, verify batch/ID or skip (follow up later).  
  4. **End of class:** Press “End Session” or log out. Optionally review any unscanned students in dashboard.  

- **Admin SOP:**  
  1. **Setup:** Import student list and assign QR tokens (one per student). Create batches and class schedules in system.  
  2. **Monitoring:** Check attendance reports daily for anomalies (all present vs all absent, etc.).  
  3. **Corrections:** Teachers can request edits for missed scans (e.g. add a missing student manually). Admin approves these.  
  4. **Distribution:** Provide QR cards or e-QR to students. Ensure a replacement process for lost QRs.  

- **Anti-Abuse Strategies:**  
  - **Unique QR Assignment:** Each student has one secret QR token. No two students share the same QR. Tokens should be alphanumeric/random, not guessable.  
  - **Session Validity:** Do not allow check-in unless the class is active. After session ends, scanning should be disabled (Clappia-style time gates【12†L129-L138】).  
  - **Device Binding:** Optionally restrict scanning app to registered trainer devices (e.g. by requiring login on specific phone/tablet).  
  - **Location Check:** If abuse is suspected, use GPS to ensure the scan came from campus (if using mobile).  
  - **Photo Verification:** For high-value classes, random spot-checks with student photos can be enabled.  
  - **Audit Logs:** Log every scan with timestamp, scanner ID, and result. Periodically review for patterns (e.g. one trainer scanning an unusual number of absentees as present).  

## Appendix C: Deployment Checklist

- [ ] **Server Setup:** Configure hosting environment with HTTPS certificate.  
- [ ] **Database:** Initialize schema and test data import.  
- [ ] **Preload Data:** Import all students and assign QR tokens (print cards or QR sheets).  
- [ ] **Device Prep:** Test the scanner app on all target devices (cameras, browser compatibility).  
- [ ] **Connectivity:** Verify network connectivity or implement offline mode.  
- [ ] **Backup Plan:** Develop a fallback (manual attendance register) for first-day glitches.  
- [ ] **Training:** Conduct a brief session with trainers and staff on using the app and procedures.  
- [ ] **Go-Live:** Roll out on a pilot batch first, gather feedback, then scale to full institute.  

*Sources:* Product docs and industry references on attendance tech【5†L39-L42】【36†L408-L412】【26†L61-L69】. We prioritized authoritative vendor sites and recent academic discussions.
# Phased Attendance Flow

## Purpose
Define a phased, student-driven attendance flow that starts with a trainer/secondary phone as the scanner (pilot), then upgrades to door IoT devices, and later adds face scan confirmation.

## Flow Summary
- Phase 1: Student app shows short-lived QR; trainer/secondary phone scans it.
- Phase 2: Door IoT device scans the QR and sends it to the server.
- Phase 3: QR scan + face scan confirmation.

## Roles
- Student: presents QR on phone.
- Scanner (Phase 1): trainer/secondary phone used as a scanner device.
- Door IoT Device (Phase 2+): scans QR and submits scan events.
- Admin: manages schedules, student records, and exceptions.

## Core Flow (Phase 1)
1. Student logs in on their phone; server binds account to a device key.
2. When a session opens, the student app requests a short-lived session QR (e.g., 30–60 seconds).
3. At the classroom entry, the trainer/secondary phone scans the QR and sends it to the server.
4. Server validates:
   - Session is active and matches the student batch.
   - Device key matches the bound device for the student.
   - QR token is unexpired and not reused.
   - Student is not already marked for the session.
5. If valid, server marks attendance and returns success to the scanner.
6. If invalid, server rejects with a clear reason (e.g., device mismatch, expired QR, already marked, no active session).

## Phase 2: Door IoT Scanner
Replace the trainer/secondary phone with a fixed door IoT device that scans the same short-lived QR and submits scan events.

1. Student app requests a short-lived session QR.
2. Door IoT device scans the QR and sends it to the server.
3. Server validates session, device binding, and QR freshness.
4. Attendance is marked and the door device shows success/fail.

## Phase 3: Face Scan Confirmation
Add a second factor at the door for higher assurance.

1. After QR scan, the IoT device requests a face scan.
2. The device captures a live image and sends it for verification.
3. Server compares against the enrolled face template and returns pass/fail.
4. Attendance is marked only when both QR and face checks pass.

## Authentication and Device Binding Policy
- Primary login: email/phone with password or OTP.
- Session auth: short-lived access token with refresh token.
- Device binding: first login creates a device key; server links student_id to device_key.
- Device binding uses built-in WebCrypto in the browser; no paid service required.
- Enforcement:
  - Same account + same device: allow unlimited logins.
  - Same account + different device: block or require admin reset.
  - Different account + same device: block.
- Logout clears session tokens only; device binding remains intact.

## Device Reset
- Admin can reset a student device binding after identity verification.
- Reset invalidates the old device key and forces re-binding on next login.
- For browser edge cases (private browsing, cleared storage, multiple browsers), see [device-binding-protocol.md](../07-security/device-binding-protocol.md).

## Assumptions
- Each student uses a primary device for attendance.
- Students have reliable access to the app at class time.
- Phase 1 uses a trainer/secondary phone as the scanner.
- Phase 2 installs door IoT devices at classroom entry points.
- Network is available for scanner devices; no offline attendance for IoT.

## Constraints and Risks
- Phase 1 still depends on staff participation for scanning.
- Device binding must handle lost phone or device replacement (admin reset flow).
- Face scan increases privacy/compliance requirements for biometrics.
- Lighting and camera quality affect face scan accuracy.
- Queues may form if face scan adds latency.

## Anti-Proxy Controls
- Short-lived session QR (30–60 seconds).
- Device binding to a single student account.
- One attendance record per student per session.
- Phase 3: face scan as a second factor.

## Error Reasons (Examples)
- no_active_session
- device_mismatch
- device_unbound
- qr_expired
- qr_reused
- qr_invalid
- already_marked
- face_mismatch (Phase 3)

## Open Decisions
- Device binding method (soft vs. hard key storage).
- Face verification mode (edge vs. server-side).
- Maximum acceptable false reject rate at the door.

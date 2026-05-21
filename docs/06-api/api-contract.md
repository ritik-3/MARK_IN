# API Contract

## Auth
- POST /api/token
  - Request: {"email": "", "password": ""}
  - Response: {"access": "", "refresh": "", "role": ""}
- POST /api/token/refresh
  - Request: {"refresh": ""}
  - Response: {"access": ""}
- POST /api/device/bind
  - Request: {"device_public_key": "", "device_id": ""}
  - Response: {"status": "bound"}

Auth header for protected endpoints:
- Authorization: Bearer <access>

## Students
- GET /api/students?batch_id=
- POST /api/students
- PUT /api/students/{id}

## Batches and Sessions
- GET /api/batches
- POST /api/batches
- GET /api/sessions?batch_id=&date=
- POST /api/sessions

## Attendance
- POST /api/attendance/qr
  - Request: {"session_id": "", "device_id": ""}
  - Response: {"qr_token": "", "expires_at": ""}
- POST /api/attendance/scan
  - Request: {"qr_token": "", "session_id": "", "scanned_at": "", "device_id": "", "client_scan_id": ""}
  - Response: {"status": "present|late", "student_name": "", "attendance_id": "", "server_time": ""}
- GET /api/attendance?session_id=
- PUT /api/attendance/{id}

## Reports
- GET /api/reports/attendance?batch_id=&from=&to=

## Errors
Error format:
- {"code": "", "message": "", "details": {}}

Common codes:
- 400 invalid_request
- 401 unauthorized
- 403 forbidden
- 404 not_found
- 409 duplicate_scan
- 409 device_mismatch
- 409 device_unbound
- 422 outside_session
- 422 qr_expired
- 422 qr_invalid

## API Error Catalog (Examples)
- invalid_request
  - Example: {"code": "invalid_request", "message": "Missing session_id", "details": {"field": "session_id"}}
- unauthorized
  - Example: {"code": "unauthorized", "message": "Access token expired", "details": {}}
- forbidden
  - Example: {"code": "forbidden", "message": "Trainer not assigned to batch", "details": {"batch_id": ""}}
- duplicate_scan
  - Example: {"code": "duplicate_scan", "message": "Attendance already recorded", "details": {"attendance_id": ""}}
- outside_session
  - Example: {"code": "outside_session", "message": "No active session", "details": {"session_id": ""}}
- device_mismatch
  - Example: {"code": "device_mismatch", "message": "Device not bound to student", "details": {"device_id": ""}}
- device_unbound
  - Example: {"code": "device_unbound", "message": "No device bound for student", "details": {"student_id": ""}}
- qr_expired
  - Example: {"code": "qr_expired", "message": "QR token expired", "details": {"expires_at": ""}}
- qr_invalid
  - Example: {"code": "qr_invalid", "message": "QR token invalid", "details": {"qr_token": ""}}

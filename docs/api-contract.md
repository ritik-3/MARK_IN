# API Contract

## Auth
- POST /api/login
  - Request: {"email": "", "password": ""}
  - Response: {"token": "", "role": ""}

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
- POST /api/attendance/scan
  - Request: {"qr_token": "", "session_id": "", "scanned_at": ""}
  - Response: {"status": "present|late", "student_name": ""}
- GET /api/attendance?session_id=
- PUT /api/attendance/{id}

## Reports
- GET /api/reports/attendance?batch_id=&from=&to=

## Errors
- 400 invalid_request
- 401 unauthorized
- 403 forbidden
- 404 not_found
- 409 duplicate_scan
- 422 outside_session

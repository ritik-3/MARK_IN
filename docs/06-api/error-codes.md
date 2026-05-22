# API Error Codes

All error responses follow this format:

```json
{
  "code": "",
  "message": "",
  "details": {}
}
```

| Code | HTTP | Meaning | User Action |
|------|------|---------|-------------|
| invalid_request | 400 | Missing or malformed fields | Fix request and retry |
| unauthorized | 401 | Missing or invalid token | Re-authenticate |
| forbidden | 403 | Insufficient permissions | Use correct role |
| not_found | 404 | Resource not found | Check IDs |
| duplicate_scan | 409 | Attendance already recorded | No action needed |
| device_mismatch | 409 | QR issued from a different device | Contact admin for reset |
| device_unbound | 409 | No device bound for student | Bind device or request reset |
| already_bound | 409 | Device already bound | Use existing device |
| outside_session | 422 | Session not active | Wait for session start |
| qr_expired | 422 | QR token expired | Refresh QR |
| qr_used | 422 | QR already used | Refresh QR |
| qr_invalid | 422 | QR token invalid | Refresh QR |
| not_enrolled | 422 | Student not enrolled in batch | Contact admin |
| session_not_active | 422 | Session status not active | Wait for session |
| rate_limited | 429 | Too many requests | Retry later |

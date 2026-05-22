# API Rate Limiting

## Goals
- Protect critical endpoints from abuse.
- Keep scan and QR issuance responsive during peak hours.

## Keying Rules
- Auth endpoints: per IP.
- Scan and QR issuance: per user.
- Admin exports: per user.
- Health checks: per IP.

## Headers
- `X-RateLimit-Limit`: max requests in window.
- `X-RateLimit-Remaining`: remaining requests in window.
- `X-RateLimit-Reset`: epoch seconds when window resets.

## Default Limits
| Endpoint Group | Limit | Window |
|---------------|-------|--------|
| Auth (token, forgot-password) | 10/min | Per IP |
| Device bind | 5/min | Per user |
| QR issuance | 30/min | Per user |
| Scan | 120/min | Per user |
| Student import | 2/min | Per user |
| Report export | 5/min | Per user |
| All other endpoints | 60/min | Per user |
| Health check | 60/min | Per IP |

## Admin Overrides
- Super Admin can request temporary limit increases.
- Overrides are logged in AuditLog with reason and expiry.

## Abuse Handling
- Repeated violations trigger temporary lockout (15 minutes).
- Lockouts are reported in admin alerts.

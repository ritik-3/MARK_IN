# Device Binding Protocol

## Purpose

Bind each student's account to a single physical device so that QR tokens can only be generated from that device. This prevents proxy attendance by QR sharing — even if someone obtains a QR image, the server can verify it was issued from the bound device.

---

## Overview

```mermaid
sequenceDiagram
    participant Student as Student App
    participant Server as API Server

    Note over Student, Server: First Login (Binding)
    Student->>Student: Generate ECDSA P-256 keypair (WebCrypto)
    Student->>Student: Store private key in IndexedDB (non-extractable)
    Student->>Server: POST /api/v1/device/bind {device_public_key, device_id}
    Server->>Server: Store binding (student_id → public_key, device_id)
    Server-->>Student: 200 {status: "bound"}

    Note over Student, Server: Subsequent Logins (Verification)
    Student->>Server: POST /api/v1/device/challenge {student_id}
    Server->>Server: Generate random nonce (32 bytes, hex)
    Server-->>Student: {challenge: "<nonce>", expires_in: 30}
    Student->>Student: Sign nonce with private key
    Student->>Server: POST /api/v1/device/verify {challenge, signature, student_id}
    Server->>Server: Verify signature against stored public_key
    Server-->>Student: 200 {status: "verified"}
```

---

## Key Algorithm

| Parameter | Value |
|-----------|-------|
| Algorithm | ECDSA |
| Curve | P-256 (NIST) |
| Hash | SHA-256 |
| Key format (public) | JWK (JSON Web Key) |
| Key storage (private) | IndexedDB via `CryptoKey` object, `extractable: false` |
| API | Web Crypto API (`window.crypto.subtle`) |

### Why ECDSA P-256?

- Natively supported in all modern browsers via WebCrypto (no dependencies)
- Small key size (256-bit) — efficient to store and transmit
- Sufficient security for device binding (not protecting long-lived secrets)
- Widely used in WebAuthn/FIDO2, well-tested

---

## Binding Flow (First Login)

1. Student logs in with email + password (receives JWT access token).
2. Client checks IndexedDB for an existing keypair.
3. **If no keypair exists** (first time on this device):
   a. Generate ECDSA P-256 keypair using WebCrypto:
      ```javascript
      const keyPair = await crypto.subtle.generateKey(
        { name: "ECDSA", namedCurve: "P-256" },
        false,  // non-extractable
        ["sign", "verify"]
      );
      ```
   b. Export the public key as JWK:
      ```javascript
      const publicKeyJwk = await crypto.subtle.exportKey("jwk", keyPair.publicKey);
      ```
   c. Store the `CryptoKey` objects in IndexedDB (not the raw key material).
   d. Generate a `device_id` (fingerprint from `navigator.userAgent` + random salt, hashed).
   e. Send `POST /api/v1/device/bind` with `{device_public_key: publicKeyJwk, device_id}`.
4. Server stores the binding: `DeviceBinding(student_id, device_id, device_public_key, status=active)`.
5. Server responds with `{"status": "bound"}`.

### If a binding already exists:
- Server returns `409 already_bound`. The client should proceed to the verification flow.
- If the student has an `active` binding but is on a different device, they are blocked and must contact admin for a reset.

---

## Verification Flow (Subsequent Logins)

1. After successful password auth, client checks IndexedDB for a keypair.
2. **If keypair exists**, client requests a challenge:
   - `POST /api/v1/device/challenge {student_id}`
   - Server generates a 32-byte random nonce (hex-encoded), stores it with a 30-second TTL (Redis).
   - Returns `{challenge: "<nonce>", expires_in: 30}`.
3. Client signs the challenge with the stored private key:
   ```javascript
   const signature = await crypto.subtle.sign(
     { name: "ECDSA", hash: "SHA-256" },
     privateKey,
     new TextEncoder().encode(challenge)
   );
   ```
4. Client sends `POST /api/v1/device/verify {challenge, signature (base64), student_id}`.
5. Server:
   a. Retrieves the stored challenge from Redis and verifies it hasn't expired.
   b. Retrieves the student's active `DeviceBinding.device_public_key`.
   c. Verifies the signature against the public key.
   d. If valid → responds with `{"status": "verified"}`.
   e. If invalid → responds with `403 device_mismatch`.
   f. Deletes the challenge from Redis (one-time use).

---

## Device Reset (Admin)

When a student loses their phone or gets a new device:

1. Admin calls `POST /api/v1/device/reset {student_id, reason}`.
2. Server:
   a. Sets the active `DeviceBinding.status = revoked` and `revoked_at = now`.
   b. Creates an `AuditLog` entry with `action = "device.reset"`.
   c. Returns `{"status": "reset"}`.
3. On next login, the student's app finds no keypair in IndexedDB → triggers the binding flow again.

---

## Edge Cases

### Browser clears storage / IndexedDB wiped
- Treated as "new device" — student is blocked because the keypair is gone.
- Student contacts admin for a device reset.
- **Mitigation for accidental clears:** Consider showing a warning in the app: "Do not clear browser data or you will lose your device binding."

### Incognito / private browsing
- IndexedDB is available in incognito but **data is lost when the window closes**.
- The app should detect private browsing and show a warning: "Private browsing is not supported for attendance."

### Multiple browsers on the same phone
- Each browser has its own IndexedDB → each is treated as a different device.
- Only one binding can be active at a time. Logging in from a second browser will fail.
- Recommendation: Students should use only one browser (the app should guide this).

### WebCrypto not available
- Very old browsers or WebView without HTTPS may not support WebCrypto.
- The app should show: "Your browser does not support secure device binding. Please use Chrome or Safari."
- Minimum browser versions: Chrome 37+, Safari 11+, Firefox 34+, Edge 12+.

---

## Printed QR Fallback

For students without smartphones:

1. Admin generates a **session-scoped, single-use QR token** on behalf of the student via the admin portal.
2. Token is printed and handed to the student before class.
3. The QR encodes the same `SessionQrToken.token` as the app would.
4. Scanner scans it normally; server validates as usual but **skips device binding verification** for admin-issued tokens (flagged with `source = "admin_issued"` in `SessionQrToken`).
5. These tokens are logged separately in audit logs for accountability.

See [api-contract.md](../06-api/api-contract.md) for the admin override endpoint.

---

## Security Considerations

- **Private key never leaves the device** (`extractable: false` in WebCrypto).
- **Challenge nonces are single-use** (deleted from Redis after verification attempt).
- **Nonce TTL is short** (30 seconds) to prevent replay.
- **Public keys are stored server-side** — if the database is compromised, attackers cannot sign challenges (they don't have private keys).
- **Device binding does NOT replace authentication** — it's an additional factor layered on top of JWT-based login.

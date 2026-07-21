# Koobrain — Authentication API

**Base URL:** `/api/v1/auth`

---

## POST /auth/register

Create a new tenant + admin user.

```
Request:
{
    "email": "rajesh@krtraders.com",
    "password": "SecurePass123!",
    "first_name": "Rajesh",
    "last_name": "Kumar",
    "company_name": "KR Traders",
    "industry": "wholesale",
    "phone": "+919876543210"
}

Response: 201
{
    "user": { "id": "uuid", "email": "...", "role": "tenant_admin" },
    "tenant": { "id": "uuid", "name": "KR Traders", "slug": "kr-traders" },
    "access_token": "eyJ...",
    "refresh_token": "eyJ..."
}

Errors: 409 (email exists), 422 (validation)
```

---

## POST /auth/login

```
Request:
{
    "email": "rajesh@krtraders.com",
    "password": "SecurePass123!"
}

Response: 200
{
    "user": { "id": "uuid", "email": "...", "first_name": "Rajesh", "role": "tenant_admin", "tenant_id": "uuid" },
    "access_token": "eyJ...",
    "refresh_token": "eyJ...",
    "expires_in": 3600,
    "mfa_required": false
}

Errors: 401 (invalid credentials), 403 (account locked), 423 (MFA required)
```

---

## POST /auth/refresh

```
Request:
{ "refresh_token": "eyJ..." }

Response: 200
{ "access_token": "eyJ...", "refresh_token": "eyJ...", "expires_in": 3600 }

Errors: 401 (invalid/expired token)
```

---

## POST /auth/logout

```
Headers: Authorization: Bearer {token}

Response: 200
{ "message": "Logged out successfully" }
```

---

## POST /auth/forgot-password

```
Request:
{ "email": "rajesh@krtraders.com" }

Response: 200
{ "message": "Password reset email sent" }
```

---

## POST /auth/reset-password

```
Request:
{ "token": "reset_token_from_email", "password": "NewSecurePass456!" }

Response: 200
{ "message": "Password reset successful" }

Errors: 400 (invalid/expired token), 422 (weak password)
```

---

## POST /auth/mfa/setup

```
Headers: Authorization: Bearer {token}

Response: 200
{ "secret": "JBSWY3DPEHPK3PXP", "qr_code_url": "data:image/png;base64,..." }
```

---

## POST /auth/mfa/verify

```
Request:
{ "code": "123456" }

Response: 200
{ "access_token": "eyJ...", "refresh_token": "eyJ..." }

Errors: 401 (invalid code)
```

---

## GET /auth/sessions

List active sessions for current user.

```
Response: 200
{
    "sessions": [
        { "id": "uuid", "device": "Chrome on Windows", "ip": "192.168.1.1", "location": "Chennai", "created_at": "...", "is_current": true }
    ]
}
```

---

## DELETE /auth/sessions/{session_id}

Revoke a specific session.

```
Response: 200
{ "message": "Session revoked" }
```

---

## POST /auth/invite

Invite a new user (Tenant Admin only).

```
Request:
{ "email": "priya@krtraders.com", "role_id": "uuid", "department_id": "uuid" }

Response: 201
{ "invitation_id": "uuid", "email": "priya@krtraders.com", "expires_at": "..." }

Errors: 403 (not admin), 409 (user exists)
```

---

## POST /auth/accept-invite

```
Request:
{ "token": "invite_token", "password": "NewPass123!", "first_name": "Priya", "last_name": "Sharma" }

Response: 200
{ "user": { "id": "uuid", ... }, "access_token": "eyJ..." }
```

---

## Authentication Headers

All authenticated endpoints require:
```
Authorization: Bearer {access_token}
X-Tenant-ID: {tenant_uuid}
X-Correlation-ID: {correlation_uuid}  (auto-generated if not provided)
```

## Rate Limits

| Endpoint | Limit |
|---|---|
| /auth/login | 10/minute per IP |
| /auth/register | 5/minute per IP |
| /auth/forgot-password | 3/minute per email |
| All other auth | 30/minute per user |

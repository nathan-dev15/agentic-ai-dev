# Koobrain — Authentication Flow

**Version:** 1.0 | **Date:** July 20, 2026

---

## 1. JWT Token Architecture

```
ACCESS TOKEN (short-lived):
  ├── Lifetime: 1 hour
  ├── Payload: { user_id, tenant_id, role, permissions[] }
  ├── Signed: HS256 with secret key
  ├── Used: Authorization header on every request
  └── Storage: Memory (not localStorage)

REFRESH TOKEN (long-lived):
  ├── Lifetime: 30 days
  ├── Payload: { user_id, session_id }
  ├── Stored: HttpOnly cookie (secure, SameSite=strict)
  ├── Used: POST /auth/refresh to get new access token
  └── Revocable: delete from sessions table
```

---

## 2. Login Flow

```
User enters email + password
    │
    ▼
Browser: POST /api/v1/auth/login { email, password }
    │
    ▼
Server validates:
  1. Email exists? → 401 if not
  2. Account locked? → 403 if locked (5+ failed attempts)
  3. Password matches hash? → 401 if not
  4. Tenant active? → 403 if suspended
  5. MFA enabled?
     ├── YES → Return 423 { mfa_required: true, temp_token }
     └── NO  → Continue
    │
    ▼
Server creates:
  1. Session record (sessions table)
  2. Access token (JWT, 1 hour)
  3. Refresh token (JWT, 30 days)
  4. Login log entry (login_logs table)
    │
    ▼
Response: 200
{
    "user": { id, email, name, role, tenant_id },
    "access_token": "eyJ...",
    "refresh_token": "eyJ...",  // also set as HttpOnly cookie
    "expires_in": 3600
}
    │
    ▼
Browser stores access_token in memory
Browser auto-receives refresh_token as cookie
```

---

## 3. Token Refresh Flow

```
Access token expires (1 hour)
    │
    ▼
API call returns 401
    │
    ▼
Frontend interceptor catches 401
    │
    ▼
POST /api/v1/auth/refresh
  Cookie: refresh_token=eyJ...
    │
    ▼
Server validates:
  1. Refresh token valid and not expired?
  2. Session still active in DB?
  3. Tenant still active?
    │
    ├── VALID → Issue new access_token + new refresh_token
    │           (rotate refresh token for security)
    │
    └── INVALID → Return 401
                  Frontend redirects to /login
```

---

## 4. Registration Flow

```
New user fills registration form
    │
    ▼
POST /api/v1/auth/register
{
    email, password, first_name, last_name,
    company_name, industry, phone
}
    │
    ▼
Server:
  1. Validate input (Pydantic)
  2. Check email not taken (→ 409 if exists)
  3. Hash password (bcrypt, cost=12)
  4. Create tenant record
  5. Create company record
  6. Create default roles + permissions
  7. Create user with tenant_admin role
  8. Create default settings
  9. Create default expense categories + tax rates
  10. Send welcome email (async via RabbitMQ)
  11. Issue tokens
    │
    ▼
Response: 201
{
    "user": { ... },
    "tenant": { id, name, slug },
    "access_token": "eyJ...",
    "refresh_token": "eyJ..."
}
    │
    ▼
Redirect to onboarding wizard
```

---

## 5. MFA Flow

```
User enables MFA:
  1. POST /auth/mfa/setup
  2. Server generates TOTP secret
  3. Returns QR code (for Google Authenticator / Authy)
  4. User scans QR, enters 6-digit code
  5. POST /auth/mfa/verify { code: "123456" }
  6. Server verifies code against secret
  7. MFA enabled on account

Login with MFA:
  1. POST /auth/login { email, password }
  2. Server returns 423 { mfa_required: true, temp_token: "..." }
  3. User enters 6-digit code from authenticator app
  4. POST /auth/mfa/verify { temp_token: "...", code: "123456" }
  5. Server verifies → issues full access_token + refresh_token
```

---

## 6. Invitation Flow

```
Admin invites team member:
  1. POST /auth/invite { email, role_id, department_id }
  2. Server creates invitation record with token (expires 7 days)
  3. Sends invitation email with link

New user accepts:
  1. Clicks link → /accept-invite?token=xxx
  2. Frontend shows registration form (email pre-filled)
  3. POST /auth/accept-invite { token, password, first_name, last_name }
  4. Server creates user in same tenant with assigned role
  5. Issues tokens → user logged in
```

---

## 7. Password Security

```
HASHING:
  Algorithm: bcrypt
  Cost factor: 12 (≈250ms per hash)
  Salt: auto-generated per password

PASSWORD RULES:
  Minimum: 8 characters
  Must contain: 1 uppercase, 1 lowercase, 1 number
  Optional: 1 special character
  Blocked: common passwords list (top 10,000)
  
RESET FLOW:
  1. POST /auth/forgot-password { email }
  2. Generate random token (32 bytes, URL-safe)
  3. Store hashed token in password_resets (expires 1 hour)
  4. Send email with reset link
  5. User clicks link → POST /auth/reset-password { token, new_password }
  6. Validate token, hash new password, update user
  7. Invalidate all existing sessions (security)
```

---

## 8. Session Management

```
ACTIVE SESSIONS:
  Each login creates a session record
  User can see: device, browser, IP, location, time
  User can: revoke any session (instant logout on that device)
  Admin can: revoke all sessions for a user

AUTO-EXPIRY:
  Access token: 1 hour
  Refresh token: 30 days
  Session: 30 days (matches refresh)
  Idle timeout: 24 hours without activity (future)

SECURITY EVENTS:
  Password change → revoke all other sessions
  MFA enable/disable → revoke all other sessions
  Account lock → revoke all sessions
  Tenant suspension → revoke all tenant sessions
```

---

## 9. RBAC Permission Check

```
REQUEST → Extract user from JWT → Load role → Load permissions

Permission format: {module}.{action}
Examples:
  crm.create        → Can create customers/leads
  crm.read          → Can view customers/leads
  sales.approve     → Can approve discounts
  ai.configure      → Can enable/disable AI employees
  admin.manage_users → Can invite/deactivate users

Check in code:
  @require_permission("sales", "create")
  async def create_quotation(...):
      ...

ROLE → PERMISSION MAPPING:
  tenant_admin: ALL permissions
  manager: crm.*, sales.*, inventory.read, reports.read, ai.chat
  employee: crm.create/read, sales.create/read, ai.chat
  viewer: *.read only
```

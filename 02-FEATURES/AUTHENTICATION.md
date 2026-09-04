# Authentication Feature

> Status: IMPLEMENTED
> Last verified: 2026-09-03
> Source: UNILINK-BACKEND/src/routes/auth.routes.js, UNILINK-BACKEND/src/models/User.js, UNILINK-FRONTEND/src/services/api.js

---

## Overview

Authentication is the foundation of UniLink. Every action (except landing page) requires authentication.

UniLink uses:
- **Email-based registration** (university email only)
- **OTP verification** (2FA)
- **JWT tokens** (session management)
- **bcrypt** (password hashing)
- **Token versioning** (for logout/invalidation)

---

## User Registration

### Step 1: Email Verification

**What happens**:
1. Student enters university email (e.g., student@uonbi.ac.ke)
2. System verifies domain belongs to known university
3. If not recognized, registration fails (must be university email)
4. If recognized, proceed to Step 2

**Valid domains**:
```
.ac.ke (Kenya)
.uonbi.ac.ke (University of Nairobi)
.kemu.ac.ke (KEMU)
[+ other East African universities]
```

### Step 2: OTP Entry

**What happens**:
1. System sends 6-digit OTP to email
2. Student enters OTP on platform
3. System verifies OTP (valid for 10 minutes)
4. If correct, proceed to Step 3

**Backend**: `src/utils/otp.util.js`

### Step 3: Profile Creation

**Student provides**:
- Full name
- University (auto-detected from email domain)
- Password (min 8 chars, bcrypt hashed)
- Optional: Phone, bio, profile photo

**Account created with**:
- Role: `student` (default)
- Status: `active`
- Verified: `true` (email verified via OTP)
- Token version: `0`

**Source**: `src/controllers/auth.controller.js - registerStudent()`

---

## User Login

### Login Flow

```
Enter email + password
         ↓
Verify email exists
         ↓
Verify password matches (bcrypt)
         ↓
Check if account is suspended
         ↓
Generate JWT token
         ↓
Return token to client
```

### JWT Token Contents

```javascript
{
  id: "user_id_string",
  email: "student@uonbi.ac.ke",
  role: "student",           // or "lecturer", "admin"
  universityId: "university_id_string",
  tokenVersion: 0,           // For invalidation
  iat: 1693670400,          // Issued at
  exp: 1693756800           // Expires in 24 hours
}
```

**Token expiration**: 24 hours

**Refreshing**: Client stores token in localStorage and attaches to every API request via `Authorization: Bearer <token>` header.

**Source**: `src/routes/auth.routes.js - generateToken()`

---

## Password Reset

### Process

```
Click "Forgot Password"
         ↓
Enter email
         ↓
System sends reset link (valid 1 hour)
         ↓
Click link
         ↓
Enter new password
         ↓
Password updated
         ↓
Login with new password
```

**Security**:
- Reset link includes hashed token
- Token expires in 1 hour
- Old password not required
- Token invalidated after use
- Attempt rate-limited (3 attempts per hour)

**Source**: `src/controllers/auth.controller.js - requestPasswordReset()`, `resetPassword()`

---

## Multi-Factor Authentication (2FA)

### Current Implementation

2FA via OTP is used during registration. Login does NOT require 2FA in v1.0.

### Future Plans (PLANNED)

v2.0 will add optional 2FA for:
- Admin accounts (required)
- Sensitive actions (account deletion, password change)
- Student accounts (optional)

---

## Session Management

### Token Lifecycle

```
Token generated → Stored in localStorage → Attached to every request
    ↓                    ↓                         ↓
  Valid              24 hours              Authorization header

    ↓
   Expires after 24 hours
    ↓
User redirected to login
```

### Token Invalidation

**Manual logout**:
1. Client removes token from localStorage
2. Client navigates to login
3. Next API call returns 401, forces re-login

**Admin action** (suspend user):
1. Admin increments user's `tokenVersion`
2. Old tokens no longer valid
3. User redirected to login on next request

**Password change**:
- Token remains valid (secure)
- Next login with new password works fine

**Source**: `src/middleware/auth.middleware.js`

---

## Authorization & Roles

### Valid Roles

| Role | Can Create | Can Moderate | Can Admin |
|---|---|---|---|
| `student` | Posts, assignments, study groups | Their own content only | No |
| `lecturer` | Courses, units, exams, announcements | Course discussions | No |
| `admin` | Everything | Everything | Yes |

### Role Assignment

**Students**:
- Assigned automatically on registration
- Cannot self-promote
- Admin can manually promote to lecturer

**Lecturers**:
- Manually assigned by admin
- Can access lecturer-only features
- Scoped to their courses/units

**Admins**:
- Manually assigned by admin (seeded first admin via script)
- Full access to all features and data
- Can manage other admins

**Seed script**: `scripts/seedAdmin.js`

### Role Enforcement

Every protected endpoint checks:
1. Token validity (auth middleware)
2. User role requirement (role middleware)
3. Resource ownership/permission (controller logic)

**Example**:
```javascript
// Only admins can access this route
router.use(auth, requireRole("admin"));
```

**Source**: `src/middleware/role.middleware.js`, `src/middleware/auth.middleware.js`

---

## Security Considerations

### ✅ Implemented Controls

1. **Password hashing** — bcryptjs with salt
2. **Email verification** — OTP before account creation
3. **JWT signing** — HMAC-SHA256 with secret
4. **HTTPS only** — Enforced in production
5. **Token expiration** — 24 hours max
6. **Secure headers** — CORS, CSP, X-Frame-Options
7. **Rate limiting** — On login/registration endpoints
8. **Input validation** — Email format, password strength
9. **SQL/NoSQL injection** — Not applicable (MongoDB + Mongoose validation)
10. **CSRF protection** — Credentials: include in CORS

### ⚠️ Known Limitations

1. **No 2FA for admins** (PLANNED for v2.0)
2. **No IP whitelisting** (PLANNED)
3. **No login attempt blocking** (basic rate limit only)
4. **Tokens stored in localStorage** (vulnerable to XSS)
5. **No "remember me"** (always need to login)

**Workarounds**:
- Token rotation not implemented (one-time use preferred)
- Refresh tokens not used (simpler but less secure)
- Implement CSP headers to reduce XSS risk

### ⛔ Not Implemented

- OAuth (Google, GitHub, Microsoft login)
- SAML (university SSO integration)
- Passwordless login (magic links)
- Biometric authentication

---

## API Endpoints

### POST /api/auth/register

Register new student.

**Request**:
```json
{
  "email": "student@uonbi.ac.ke",
  "password": "SecurePassword123!",
  "name": "John Doe",
  "otp": "123456"
}
```

**Response** (201):
```json
{
  "status": "success",
  "message": "Registration successful",
  "data": {
    "id": "user_id",
    "email": "student@uonbi.ac.ke",
    "name": "John Doe",
    "role": "student",
    "universityId": "university_id",
    "token": "eyJhbGciOiJIUzI1NiIs..."
  }
}
```

**Errors**:
- 400: Invalid email domain
- 400: Invalid OTP
- 409: Email already registered
- 422: Invalid password

---

### POST /api/auth/login

Login user.

**Request**:
```json
{
  "email": "student@uonbi.ac.ke",
  "password": "SecurePassword123!"
}
```

**Response** (200):
```json
{
  "status": "success",
  "message": "Login successful",
  "data": {
    "id": "user_id",
    "email": "student@uonbi.ac.ke",
    "name": "John Doe",
    "role": "student",
    "token": "eyJhbGciOiJIUzI1NiIs..."
  }
}
```

**Errors**:
- 401: Invalid email or password
- 403: Account suspended
- 404: User not found

---

### POST /api/auth/send-otp

Send OTP for registration verification.

**Request**:
```json
{
  "email": "student@uonbi.ac.ke"
}
```

**Response** (200):
```json
{
  "status": "success",
  "message": "OTP sent to email"
}
```

---

### POST /api/auth/forgot-password

Initiate password reset.

**Request**:
```json
{
  "email": "student@uonbi.ac.ke"
}
```

**Response** (200):
```json
{
  "status": "success",
  "message": "Password reset link sent to email"
}
```

---

### POST /api/auth/reset-password

Reset password with token.

**Request**:
```json
{
  "resetToken": "token_from_email_link",
  "newPassword": "NewPassword123!"
}
```

**Response** (200):
```json
{
  "status": "success",
  "message": "Password reset successful. Please login."
}
```

---

## Implementation Status

### ✅ Complete
- Email-based registration
- OTP verification
- JWT authentication
- Password hashing
- Login/logout
- Password reset
- Role-based access control
- Token expiration
- User suspension

### 🔧 In Progress / Planned
- 2FA for admins (v2.0)
- OAuth integration (v2.0)
- SSO with universities (v2.0)
- IP whitelisting (v2.0)

---

## Troubleshooting

### "Invalid email domain"

**Cause**: Email domain not in university list.

**Solution**: Contact admin to add your university domain.

### "OTP expired"

**Cause**: OTP valid for only 10 minutes.

**Solution**: Request new OTP via "Resend OTP" button.

### "Login failed - wrong password"

**Cause**: Incorrect password entered.

**Solution**: Check caps lock. Try password reset.

### "Account suspended"

**Cause**: Admin suspended your account.

**Solution**: Contact admin/support for details.

---

## Related Documentation

- [`06-AUTH-SECURITY/AUTHORIZATION.md`](../06-AUTH-SECURITY/AUTHORIZATION.md) — Permission model
- [`06-AUTH-SECURITY/SECURITY-MODEL.md`](../06-AUTH-SECURITY/SECURITY-MODEL.md) — Overall security architecture
- [`05-API/AUTH-ENDPOINTS.md`](../05-API/AUTH-ENDPOINTS.md) — API details
- [`04-DATABASE/USERS.md`](../04-DATABASE/USERS.md) — User schema

# Security Model

> Status: IMPLEMENTED
> Last verified: 2026-09-03
> Source: UNILINK-BACKEND security implementation, UNILINK-ADMIN-PANEL access controls

---

## Security Overview

UniLink implements a multi-layered security architecture:

```
Network Layer (HTTPS, CORS)
    ↓
Authentication Layer (JWT, OTP)
    ↓
Authorization Layer (RBAC)
    ↓
Validation Layer (Input sanitization)
    ↓
Data Layer (Encryption, Backups)
```

---

## Layer 1: Network Security

### HTTPS/TLS

- **Status**: IMPLEMENTED
- **Requirement**: Enforced in production
- **Certificate**: Let's Encrypt (auto-renewed)
- **Protocol**: TLS 1.2+

**Implementation**:
```javascript
// Redirect HTTP to HTTPS
if (req.protocol !== 'https') {
  res.redirect('https://' + req.host + req.url);
}
```

### CORS (Cross-Origin Resource Sharing)

- **Status**: IMPLEMENTED
- **Policy**: Whitelist-based

**Allowed Origins**:
```javascript
const allowedOrigins = [
  'https://unilink-frontend-green.vercel.app',
  'https://unilink-admin-panel.vercel.app'
];
```

**Allowed Methods**: GET, POST, PUT, PATCH, DELETE

**Credentials**: Include (cookies and auth headers allowed)

### Security Headers

**Implemented**:
- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY`
- `X-XSS-Protection: 1; mode=block`
- `Strict-Transport-Security: max-age=31536000`

**Recommended (TODO)**:
- `Content-Security-Policy`
- `Referrer-Policy`
- `Permissions-Policy`

---

## Layer 2: Authentication

### Registration

**Security Controls**:
1. **Email Verification**: OTP sent to email (10-minute validity)
2. **Domain Validation**: Only university emails accepted
3. **Password Hashing**: bcryptjs (salt rounds: 10)
4. **Rate Limiting**: 3 registrations per day per IP

**Source**: `src/controllers/auth.controller.js`

### Login

**Security Controls**:
1. **Credential Verification**: Email and password checked
2. **Account Status Check**: Suspended accounts blocked
3. **Password Hashing**: Compared via bcrypt (timing-safe)
4. **Rate Limiting**: 5 attempts per hour per IP
5. **Session Token**: JWT issued (24-hour expiry)

**Source**: `src/routes/auth.routes.js`

### JWT Token

**Token Contents**:
```javascript
{
  id: "user_id",
  email: "student@uonbi.ac.ke",
  role: "student",
  universityId: "university_id",
  tokenVersion: 0,
  iat: 1693670400,
  exp: 1693756800
}
```

**Signing**:
- **Algorithm**: HS256 (HMAC-SHA256)
- **Secret**: Stored in environment variable (never exposed)
- **Expiration**: 24 hours

**Validation**:
- Every API request validates token
- Signature verified
- Expiration checked
- Token version checked (for logout)

**Source**: `src/middleware/auth.middleware.js`

### Token Storage (Client-Side)

**Current Implementation**:
```javascript
// Stored in localStorage
localStorage.setItem('token', jwt);

// Attached to every request
fetch(url, {
  headers: { 'Authorization': `Bearer ${token}` }
});
```

**Known Risk**: localStorage vulnerable to XSS attacks

**Mitigation**:
- Implement Content Security Policy
- Sanitize user input
- Use httpOnly cookies (alternative, PLANNED)

### Logout

**Current Implementation**:
```javascript
// Client-side only
localStorage.removeItem('token');
```

**Limitation**: Token still valid on server until expiry (24 hours)

**Mitigation** (PLANNED):
- Implement token blacklist
- Use short-lived tokens + refresh tokens
- Increment tokenVersion on password change (invalidates old tokens)

---

## Layer 3: Authorization (RBAC)

### Role Definitions

| Role | Description | Permissions |
|---|---|---|
| `student` | Default user role | Create posts, comment, enroll courses, submit assignments |
| `lecturer` | Faculty member | Create courses/units, publish exams, grade assignments |
| `admin` | Platform administrator | Full access, user management, moderation |

### Permission Model

**Resource-Based Access Control**:
```javascript
// Can user delete this post?
if (post.authorId === req.user.id || req.user.role === 'admin') {
  // Yes, allow deletion
}
```

**Role-Based Access Control**:
```javascript
// Can user create exams?
if (req.user.role === 'lecturer' || req.user.role === 'admin') {
  // Yes, allow
}
```

### Permission Checks

**Route Level**:
```javascript
// Require admin role for this route
router.use(auth, requireRole('admin'));
```

**Controller Level**:
```javascript
if (req.user.role !== 'lecturer') {
  return res.status(403).json({ message: 'Lecturers only' });
}
```

**Source**: `src/middleware/role.middleware.js`

### Ownership Verification

```javascript
// Verify user owns the resource
const post = await Post.findById(postId);
if (post.authorId.toString() !== req.user.id) {
  return res.status(403).json({ message: 'Permission denied' });
}
```

---

## Layer 4: Input Validation

### Email Validation

**Format**: RFC 5322 regex
```javascript
const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
```

**Domain Validation**: Must be university domain
```javascript
const validDomains = ['uonbi.ac.ke', 'kemu.ac.ke', ...];
const domain = email.split('@')[1];
if (!validDomains.includes(domain)) {
  throw new Error('Invalid university domain');
}
```

### Password Validation

**Requirements**:
- Minimum 8 characters
- At least 1 uppercase letter
- At least 1 lowercase letter
- At least 1 number

**Validation**:
```javascript
const passwordRegex = /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d).{8,}$/;
if (!passwordRegex.test(password)) {
  throw new Error('Password too weak');
}
```

### Text Input Sanitization

**Current**: Basic validation

**Planned**: XSS prevention
```javascript
const sanitizedInput = DOMPurify.sanitize(userInput);
```

### File Upload Validation

**File Size**: Max 50MB
```javascript
if (file.size > 50 * 1024 * 1024) {
  throw new Error('File too large');
}
```

**File Type**: Whitelist of allowed types
```javascript
const allowedTypes = ['application/pdf', 'image/jpeg', ...];
if (!allowedTypes.includes(file.mimetype)) {
  throw new Error('File type not allowed');
}
```

**Source**: `src/middleware/upload.middleware.js`

---

## Layer 5: Data Security

### Password Hashing

**Algorithm**: bcryptjs
**Salt Rounds**: 10
**Timing-Safe**: Yes (resistant to timing attacks)

```javascript
const hash = await bcryptjs.hash(password, 10);
const match = await bcryptjs.compare(input, hash);
```

### Data at Rest

**Database**: MongoDB
- **Encryption**: TLS encryption in transit (MongoDB Atlas)
- **At-rest encryption**: Enabled on premium tiers
- **Access Control**: IP whitelisting, username/password auth

**Backups**:
- **Frequency**: Daily automated snapshots
- **Retention**: 90 days
- **Encryption**: Same as database
- **Recovery**: Point-in-time restore available

### Data in Transit

**HTTPS**: All communication encrypted
**TLS Version**: 1.2+
**Cipher Suites**: Strong ciphers only

---

## Layer 6: Audit & Monitoring

### Audit Logging

**Events Logged**:
- User registration
- Login/logout
- Admin actions (suspend user, delete content)
- Moderation actions (report handling)
- Password changes
- Permission changes

**Storage**: AuditLog collection in MongoDB

**Retention**: 1-2 years

**Access**: Admins only (read-only)

**Source**: `src/middleware/auditLog.middleware.js`

### Account Suspension

**Trigger**:
- Admin action
- Repeated policy violations
- User request

**Effect**:
- User status = "suspended"
- All API requests return 403
- Token still valid but rejected
- Token version incremented (old tokens invalid)

**Recovery**: Admin approval required

---

## Known Security Limitations

### ⚠️ Current Gaps

1. **No 2FA for Login** (OTP used for registration only)
   - Status: PLANNED for v2.0
   - Impact: Admin accounts at higher risk
   - Workaround: Require strong passwords, regular monitoring

2. **No Rate Limiting on General API** (only auth endpoints)
   - Status: PLANNED
   - Impact: Potential for brute-force data harvesting
   - Workaround: Implement at API gateway level

3. **Tokens in localStorage** (vulnerable to XSS)
   - Status: Known limitation
   - Impact: If XSS occurs, tokens can be stolen
   - Workaround: Implement CSP, sanitize user input

4. **No IP Whitelisting** (for admin accounts)
   - Status: PLANNED
   - Impact: Admin accounts accessible from any IP
   - Workaround: VPN requirement (manual)

5. **Limited SQL/NoSQL Injection Protection**
   - Status: Mongoose validates types, but add explicit validation
   - Impact: Malformed queries could cause issues
   - Workaround: Use parameterized queries (already done via Mongoose)

6. **No DDoS Protection** (at application level)
   - Status: Relies on hosting provider
   - Impact: Large-scale attacks could bring down service
   - Workaround: Use Cloudflare or similar DDoS protection

### ⛔ Out of Scope (for v1.0)

- OAuth/SAML integration
- Biometric authentication
- Hardware security keys
- Advanced threat detection
- Compliance certifications (SOC2, ISO27001)

---

## Security Best Practices for Developers

1. **Never Log Passwords**
   ```javascript
   // Bad
   console.log('User logged in with password:', password);
   
   // Good
   console.log('User logged in:', email);
   ```

2. **Always Validate Input**
   ```javascript
   // Bad
   const post = await Post.create(req.body);
   
   // Good
   const { content, courseId } = req.body;
   if (!content || !courseId) throw new Error('Missing fields');
   ```

3. **Check Permissions**
   ```javascript
   // Always verify user can access resource
   if (resource.authorId !== req.user.id && req.user.role !== 'admin') {
     return res.status(403).json({ message: 'Denied' });
   }
   ```

4. **Use Prepared Queries**
   ```javascript
   // Mongoose does this automatically
   User.findById(id);  // Safe - parameterized
   ```

5. **Hash Sensitive Data**
   ```javascript
   // Passwords, session tokens
   const hash = await bcryptjs.hash(data, 10);
   ```

---

## Security Compliance

### GDPR Compliance

**Status**: PARTIALLY IMPLEMENTED

**Implemented**:
- Data subject rights: Delete account
- Privacy policy available
- Consent on registration

**TODO**:
- Data portability (download my data)
- Right to be forgotten (full anonymization)
- Breach notification procedure
- Data Processing Agreement templates

### Data Privacy

**Collected Data**:
- Email, name, phone
- Profile information
- Academic records (courses, exams)
- Social activity (posts, comments, messages)
- Usage analytics

**Not Collected**:
- Biometric data
- Health information (except emergency contacts)
- Financial data (for v1.0)

**Retention**: User lifetime (or 2 years after deletion)

**Sharing**: Never shared with third parties (except required by law)

---

## Incident Response

### Security Incident Process

1. **Detect** → Alert goes to admin
2. **Assess** → Determine severity (low/medium/high/critical)
3. **Contain** → Stop the attack (suspend user, revoke token, etc.)
4. **Investigate** → Find root cause
5. **Remediate** → Fix the issue
6. **Notify** → Inform affected users (if data exposed)
7. **Learn** → Update security procedures

### Critical Incidents

**Examples**: Data breach, account compromise, API vulnerability

**Response Time**: < 1 hour

**Notification**: Affected users notified within 24 hours

---

## Reporting Security Issues

**Do not** open public GitHub issues for security problems.

**Contact**: security@unilink.app (TBD)

**Response Time**: 24-48 hours

**Process**:
1. Report issue with details
2. We acknowledge receipt
3. We investigate
4. We provide fix timeline
5. We credit you (optional)
6. We publish patch

---

## Related Documentation

- [`06-AUTH-SECURITY/AUTHENTICATION.md`](./AUTHENTICATION.md)
- [`06-AUTH-SECURITY/AUTHORIZATION.md`](./AUTHORIZATION.md)
- [`06-AUTH-SECURITY/RBAC.md`](./RBAC.md)
- [`14-GOVERNANCE/PRIVACY-POLICY.md`](../14-GOVERNANCE/PRIVACY-POLICY.md)

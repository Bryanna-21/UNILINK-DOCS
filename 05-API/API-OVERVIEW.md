# API Overview

> Status: IMPLEMENTED
> Last verified: 2026-09-03
> Source: UNILINK-BACKEND/src/routes/*.js, src/controllers/*.js

---

## API Base Information

**Base URL (Development)**:
```
http://localhost:5000/api
```

**Base URL (Production)**:
```
https://api.unilink.app/api  (TBD - subject to change)
```

**Protocol**: HTTP/REST

**Response Format**: JSON

**Authentication**: JWT Bearer token in `Authorization` header

---

## Route Groups

The API is organized into 14 route groups:

| Group | Base Path | Purpose | Auth Required |
|---|---|---|---|
| Authentication | `/api/auth` | Register, login, password reset | No |
| Posts | `/api/posts` | Feed, posts, comments, likes | Yes |
| Courses | `/api/courses` | Courses, units, enrollment | Yes |
| Exams | `/api/exams` | Exams, submissions, results | Yes |
| Community | `/api/community` | Clubs, study groups, discussions | Yes |
| Events | `/api/events` | Events, RSVPs, check-in | Yes |
| Messages | `/api/messages` | Direct and group messaging | Yes |
| Marketplace | `/api/marketplace` | Listings, jobs, buy/sell | Yes |
| Lost & Found | `/api/lost-and-found` | Lost/found item reports | Yes |
| Library | `/api/library` | Books, digital resources, loans | Yes |
| Profile | `/api/profile` | User profiles, portfolios, achievements | Yes |
| Admin | `/api/admin` | Admin dashboard, moderation | Yes (Admin only) |
| AI | `/api/ai` | AI study assistant | Yes |
| Emergency | `/api/emergency` | Emergency resources | Yes |

**Health Check**: `GET /api/health` (no auth)

---

## Authentication

### Bearer Token

Every authenticated request must include JWT token:

```
GET /api/posts HTTP/1.1
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Token Format**: 
```
Bearer <token>
```

**Where to get token**:
```
POST /api/auth/login
{
  "email": "student@uonbi.ac.ke",
  "password": "password"
}

Response:
{
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIs..."
  }
}
```

### Token Expiration

- **Valid for**: 24 hours
- **Refresh**: Must re-login to get new token
- **Expired**: Returns 401 Unauthorized

---

## Response Format

### Success Response (200, 201, etc.)

```json
{
  "status": "success",
  "message": "Operation completed",
  "data": {
    // Response payload
  }
}
```

### Error Response (400, 401, 403, 500, etc.)

```json
{
  "status": "error",
  "message": "Descriptive error message",
  "code": "ERROR_CODE"
}
```

### Paginated Response

```json
{
  "status": "success",
  "data": [
    { ... },
    { ... }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 150,
    "pages": 8
  }
}
```

---

## Common Status Codes

| Code | Meaning | Example |
|---|---|---|
| 200 | OK - Request succeeded | GET request successful |
| 201 | Created - Resource created | POST /posts (new post created) |
| 204 | No Content - Success but no data | DELETE successful |
| 400 | Bad Request - Invalid input | Missing required field |
| 401 | Unauthorized - No/invalid token | Missing Authorization header |
| 403 | Forbidden - No permission | User tries to delete other's post |
| 404 | Not Found - Resource doesn't exist | POST ID doesn't exist |
| 409 | Conflict - Resource already exists | Email already registered |
| 422 | Unprocessable Entity - Validation failed | Password too weak |
| 429 | Too Many Requests - Rate limited | Too many login attempts |
| 500 | Server Error - Unexpected error | Database connection failed |
| 503 | Service Unavailable - Server down | Maintenance |

---

## Common Error Codes

```
AUTH_INVALID_CREDENTIALS     - Wrong email or password
AUTH_INVALID_TOKEN           - Token is invalid or expired
AUTH_ACCOUNT_SUSPENDED       - Account has been suspended
AUTH_EMAIL_NOT_VERIFIED      - Email not verified yet

VALIDATION_REQUIRED_FIELD    - Required field missing
VALIDATION_INVALID_EMAIL     - Email format invalid
VALIDATION_INVALID_DOMAIN    - Email domain not recognized
VALIDATION_PASSWORD_WEAK     - Password doesn't meet requirements

PERMISSION_DENIED            - User lacks permission
PERMISSION_ROLE_REQUIRED     - Admin/Lecturer role required

NOT_FOUND                    - Resource doesn't exist
ALREADY_EXISTS               - Resource already exists

SERVER_ERROR                 - Unexpected server error
DATABASE_ERROR               - Database operation failed
```

---

## Request/Response Examples

### Example 1: Create a Post

**Request**:
```bash
POST /api/posts HTTP/1.1
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
Content-Type: application/json

{
  "content": "Just passed my exam!",
  "courseId": "64a5f1c2b3d4e5f6g7h8i9j2",
  "visibility": "course"
}
```

**Response** (201):
```json
{
  "status": "success",
  "message": "Post created successfully",
  "data": {
    "_id": "64a5f1c2b3d4e5f6g7h8i9j7",
    "authorId": "64a5f1c2b3d4e5f6g7h8i9j0",
    "content": "Just passed my exam!",
    "courseId": "64a5f1c2b3d4e5f6g7h8i9j2",
    "visibility": "course",
    "likeCount": 0,
    "commentCount": 0,
    "createdAt": "2026-09-04T12:00:00Z"
  }
}
```

### Example 2: Get Feed

**Request**:
```bash
GET /api/posts?page=1&limit=20 HTTP/1.1
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

**Response** (200):
```json
{
  "status": "success",
  "data": [
    {
      "_id": "64a5f1c2b3d4e5f6g7h8i9j6",
      "authorId": "64a5f1c2b3d4e5f6g7h8i9j0",
      "content": "Study tips for exams",
      "likeCount": 15,
      "commentCount": 3,
      "createdAt": "2026-09-03T10:00:00Z"
    },
    {
      "_id": "64a5f1c2b3d4e5f6g7h8i9j7",
      "content": "Just passed my exam!",
      "likeCount": 0,
      "createdAt": "2026-09-04T12:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 250,
    "pages": 13
  }
}
```

### Example 3: Error Response

**Request**:
```bash
POST /api/auth/login HTTP/1.1
Content-Type: application/json

{
  "email": "student@uonbi.ac.ke",
  "password": "wrongpassword"
}
```

**Response** (401):
```json
{
  "status": "error",
  "message": "Invalid email or password",
  "code": "AUTH_INVALID_CREDENTIALS"
}
```

---

## Rate Limiting

### Current Implementation

- **Login attempts**: 5 per hour per IP
- **Registration**: 3 per day per IP
- **Password reset**: 3 per hour per email
- **AI assistant**: 10 per day per user
- **General API**: No limit (TBD)

### Headers

Rate limit info returned in response headers:
```
X-RateLimit-Limit: 10
X-RateLimit-Remaining: 5
X-RateLimit-Reset: 1693756800
```

**When limit exceeded**: Returns 429 Too Many Requests

---

## Pagination

### Query Parameters

```
GET /api/posts?page=1&limit=20

page   - Page number (default: 1)
limit  - Items per page (default: 20, max: 100)
```

### Response

```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 250,
    "pages": 13
  }
}
```

---

## Sorting

### Query Parameters

```
GET /api/posts?sort=createdAt&order=desc

sort   - Field to sort by (default: createdAt)
order  - asc or desc (default: desc)
```

### Supported Sort Fields

- `createdAt` — By creation date
- `updatedAt` — By last update
- `likeCount` — By number of likes
- `title` — Alphabetically

---

## Filtering

### Query Parameters

```
GET /api/courses?universityId=64a5f1c2b3d4e5f6g7h8i9j1
GET /api/marketplace/listings?category=books&status=available
GET /api/exams?status=published
```

### Supported Filters (by endpoint)

See individual endpoint documentation for supported filters.

---

## File Uploads

### Multipart Form Data

```bash
POST /api/posts HTTP/1.1
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
Content-Type: multipart/form-data; boundary=----

------
Content-Disposition: form-data; name="content"

Here's my study notes
------
Content-Disposition: form-data; name="file"; filename="notes.pdf"
Content-Type: application/pdf

[binary file data]
------
```

### File Size Limits

- **Images**: 10MB max (via Cloudinary)
- **Documents**: 50MB max
- **Total payload**: 1MB JSON + files

### Supported File Types

- **Images**: JPG, PNG, WebP, GIF
- **Documents**: PDF, DOC, DOCX, XLS, XLSX, TXT
- **Videos**: (PLANNED) MP4, WebM

### Cloudinary Integration

Files are uploaded to Cloudinary (CDN). Response includes:
```json
{
  "imageUrl": "https://res.cloudinary.com/...",
  "publicId": "unilink/..."
}
```

---

## CORS

### Allowed Origins

**Development**:
- `http://localhost:3000` (frontend)
- `http://localhost:3001` (admin)
- `*` (localhost only)

**Production**:
- `https://unilink-frontend-green.vercel.app`
- `https://unilink-admin-panel.vercel.app`
- (Add more as needed)

### Allowed Methods

- GET, POST, PUT, PATCH, DELETE, OPTIONS

### Allowed Headers

- `Content-Type`
- `Authorization`
- `X-Requested-With`

---

## Versioning

**Current Version**: v1 (implicit, all routes are `/api/...`)

**Future Versioning** (PLANNED v2):
```
/api/v1/posts  (legacy)
/api/v2/posts  (new)
```

For now, breaking changes will require all clients to update.

---

## Best Practices

### 1. Always Include Error Handling

```javascript
try {
  const response = await fetch('/api/posts', {
    headers: { 'Authorization': `Bearer ${token}` }
  });
  const json = await response.json();
  if (!response.ok) {
    console.error(json.message);
  }
} catch (error) {
  console.error('Network error:', error);
}
```

### 2. Handle Token Expiration

```javascript
if (response.status === 401) {
  // Token expired, redirect to login
  window.location.href = '/login';
}
```

### 3. Use Pagination for Lists

```javascript
// Get first 20 posts
GET /api/posts?page=1&limit=20

// Then fetch next page as needed
GET /api/posts?page=2&limit=20
```

### 4. Respect Rate Limits

```javascript
// Check X-RateLimit-Remaining header
if (remaining === 0) {
  // Wait before making more requests
  await sleep(60000);
}
```

---

## API Documentation by Route

- [`AUTH-ENDPOINTS.md`](./AUTH-ENDPOINTS.md) — `/api/auth`
- [`POST-ENDPOINTS.md`](./POST-ENDPOINTS.md) — `/api/posts`
- [`COURSE-ENDPOINTS.md`](./COURSE-ENDPOINTS.md) — `/api/courses`
- [`EXAM-ENDPOINTS.md`](./EXAM-ENDPOINTS.md) — `/api/exams`
- [`ADMIN-ENDPOINTS.md`](./ADMIN-ENDPOINTS.md) — `/api/admin`

---

## Related Documentation

- [`03-ARCHITECTURE/SYSTEM-ARCHITECTURE.md`](../03-ARCHITECTURE/SYSTEM-ARCHITECTURE.md)
- [`06-AUTH-SECURITY/SECURITY-MODEL.md`](../06-AUTH-SECURITY/SECURITY-MODEL.md)
- [`04-DATABASE/DATABASE-SCHEMA.md`](../04-DATABASE/DATABASE-SCHEMA.md)

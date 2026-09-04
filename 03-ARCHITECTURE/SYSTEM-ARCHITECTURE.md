# System Architecture

> Status: IMPLEMENTED
> Last verified: 2026-09-03
> Source: UNILINK-FRONTEND, UNILINK-BACKEND, UNILINK-ADMIN-PANEL repositories

---

## High-Level System Diagram

```mermaid
flowchart TD
    subgraph Client["Client Layer"]
        Web["Web App<br/>(React 18)"]        
        Mobile["Mobile<br/>(Responsive)"]
        Admin["Admin Panel<br/>(Next.js)"]
    end

    subgraph Network["Network"]
        CDN["Cloudinary<br/>(File Storage)"]
        Email["Email Services<br/>(Nodemailer, Resend, Sendinblue)"]
    end

    subgraph API["API Layer"]
        Gateway["Express.js Server"]
        Auth["Authentication"]
        Routes["API Routes<br/>(12 route groups)"]
    end

    subgraph RealTime["Real-Time"]
        Socket["Socket.io"]
    end

    subgraph Data["Data Layer"]
        DB[("MongoDB<br/>(Primary)")]
        Cache["Cache<br/>(Redis - Optional)"]
    end

    Web -->|HTTP/REST| Gateway
    Mobile -->|HTTP/REST| Gateway
    Admin -->|HTTP/REST| Gateway
    
    Gateway -->|Authentication| Auth
    Gateway -->|Routes| Routes
    Gateway -->|Real-time| Socket
    
    Routes -->|Query/Write| DB
    Routes -->|Files| CDN
    Routes -->|Email| Email
    Socket -->|Broadcast| DB
    
    Web -->|WebSocket| Socket
    Mobile -->|WebSocket| Socket
    Admin -->|WebSocket| Socket
```

---

## Architecture Layers

### 1. Client Layer

#### Web Frontend (UNILINK-FRONTEND)
- **Framework**: React 18 with React Router v6
- **Styling**: Tailwind CSS
- **HTTP Client**: Axios with interceptors for auth
- **Real-time**: Socket.io-client
- **State**: Context API + localStorage
- **Build**: React Scripts
- **Hosting**: Vercel

**Responsibilities**:
- Render UI
- Collect user input
- Handle client-side validation
- Attach JWT token to requests
- Handle 401 redirects to login
- Listen for real-time updates

**URL**: https://unilink-frontend-green.vercel.app

#### Admin Panel (UNILINK-ADMIN-PANEL)
- **Framework**: Next.js 15 with TypeScript
- **Styling**: Tailwind CSS
- **HTTP Client**: Axios
- **State Management**: Zustand
- **Data Fetching**: TanStack React Query
- **Charts**: Recharts
- **Hosting**: Vercel

**Responsibilities**:
- Admin dashboard
- User management
- Content moderation
- Analytics visualization
- System health monitoring

**URL**: https://unilink-admin-panel.vercel.app

#### Mobile Web
- Same web app, responsive design
- Breakpoints: 320px (mobile), 768px (tablet), 1024px (desktop)
- No native mobile app yet (PLANNED v2.0)

---

### 2. API Gateway & Middleware

#### Express.js Server (UNILINK-BACKEND)
- **Runtime**: Node.js v18+
- **Framework**: Express.js
- **Port**: 5000 (development), TBD (production)

**Middleware Stack**:
```javascript
CORS() 
  → Body Parser (JSON, URL-encoded)
  → Request Logging
  → Authentication (JWT)
  → Role-based Authorization
  → Error Handling
```

**Key Features**:
- Request/response logging
- Error centralization
- CORS configuration
- Body size limits (1MB)
- JSON parsing

---

### 3. Route Groups

Backend organizes 12 route groups:

| Route | Purpose | Auth | Role |
|---|---|---|---|
| `/api/auth` | Registration, login, password reset | No | All |
| `/api/posts` | Feed, posts, comments, likes | Yes | Student+ |
| `/api/courses` | Courses, units, enrollment | Yes | Student+ |
| `/api/exams` | Exams, submissions, results | Yes | All |
| `/api/community` | Clubs, groups, discussions, polls | Yes | Student+ |
| `/api/events` | Events, RSVPs, check-in | Yes | Student+ |
| `/api/messages` | Direct messaging, group chat | Yes | Student+ |
| `/api/marketplace` | Listings, jobs, buy/sell | Yes | Student+ |
| `/api/lost-and-found` | Lost/found item reports | Yes | Student+ |
| `/api/library` | Books, digital resources, loans | Yes | Student+ |
| `/api/profile` | User profiles, portfolios, achievements | Yes | Student+ |
| `/api/admin` | Admin dashboard, moderation | Yes | Admin only |
| `/api/ai` | AI study assistant | Yes | Student+ |
| `/api/emergency` | Emergency resources | Yes | All |

**Health Check**: `GET /api/health` (no auth required)

---

### 4. Authentication Layer

**Components**:
- **auth.middleware.js** — Verifies JWT token validity
- **role.middleware.js** — Checks user role requirements
- **auth.routes.js** — Registration, login, password reset
- **User model** — Stores user data and password hashes

**Token Flow**:
```
1. Client sends credentials to /api/auth/login
2. Server verifies password (bcryptjs)
3. Server generates JWT token
4. Client stores token in localStorage
5. Client attaches token to every request: Authorization: Bearer <token>
6. Server validates token in auth middleware
7. If valid, req.user is populated
8. If invalid or expired, 401 response
```

**Source**: `src/middleware/auth.middleware.js`, `src/routes/auth.routes.js`

---

### 5. Business Logic Layer

Controllers handle the core logic:
- **post.controller.js** — Create, read, like, delete posts
- **course.controller.js** — Manage courses and units
- **exam.controller.js** — Create, publish, submit exams
- **marketplace.controller.js** — Listings and jobs
- **message.controller.js** — Messaging and conversations
- **admin.controller.js** — Admin operations
- **profile.controller.js** — User profiles and portfolios

Each controller:
- Validates input
- Enforces permissions
- Queries database
- Handles errors
- Returns JSON response

**Pattern**:
```javascript
exports.createPost = async (req, res) => {
  try {
    // 1. Validate
    // 2. Check permissions
    // 3. Query DB
    // 4. Return success
  } catch (error) {
    // Handle error
  }
};
```

---

### 6. Data Access Layer

**ORM**: Mongoose (MongoDB object modeling)

**Models** (schemas):
- User
- University
- Faculty
- Course
- Unit
- Post
- Comment
- Exam
- ExamSubmission
- Assignment
- AssignmentSubmission
- Event
- Club
- StudyGroup
- Message
- Conversation
- Listing
- JobListing
- Book
- BookLoan
- DigitalResource
- Portfolio
- Achievement
- AuditLog
- And 10+ more...

**Database Operations**:
```javascript
// Create
await User.create({ email, name, ... });

// Read
await Post.find({ courseId });
await Post.findById(id);

// Update
await User.updateOne({ _id: id }, { status: "suspended" });

// Delete
await Post.deleteOne({ _id: id });
```

**Relationships**:
- Users belong to Universities
- Courses belong to Faculties
- Units belong to Courses
- Posts reference Users and Courses
- Comments reference Posts and Users
- Exams reference Courses
- ExamSubmissions reference Exams and Users

---

### 7. Database Layer

**Database**: MongoDB
- **Type**: NoSQL, document-oriented
- **Version**: 4.4+
- **Hosting**: Atlas (cloud) or self-hosted
- **Collections**: ~30 collections (one per model)

**Indexes**:
- User emails (unique)
- University names (unique, case-insensitive)
- Course IDs by faculty
- Posts by course and date
- Messages by conversation ID

**Backup**: Database-dependent (should be automated)

**Performance**:
- No joins (document-oriented)
- Embedding for common relationships
- Indexing on frequently queried fields

---

### 8. External Services

#### File Storage: Cloudinary
- Stores images and documents
- Automatic optimization (compression, resizing)
- CDN delivery
- Signed URLs for security
- Upload limits: 50MB max per file

**Integration**: `src/middleware/upload.middleware.js`

#### Email Services
1. **Nodemailer** — SMTP for transactional emails
2. **Sendinblue (Brevo)** — Marketing emails and API
3. **Resend** — Async email delivery

**Use cases**:
- Registration OTP
- Password reset links
- Assignment deadlines
- Exam announcements
- Report notifications

**Source**: `src/utils/otp.util.js`, controllers

#### Real-Time Communication: Socket.io
- Websocket protocol
- Namespace-based organization
- Event-driven messaging
- Broadcasting to rooms

**Events**:
- `newMessage` — Direct message
- `newComment` — Comment on post
- `newNotification` — System notification
- `userOnline` / `userOffline` — Status
- `courseUpdate` — Course announcement

---

### 9. Admin Panel Specifics

**Dashboard Features**:
- Real-time analytics (TanStack React Query)
- User management (CRUD)
- Content moderation (reporting interface)
- Audit logs viewer
- System health checks
- University management
- Course/unit management

**Architecture**:
```
Next.js Pages
  → API Routes (proxy to backend)
  → Zustand Store (state management)
  → React Components
  → Recharts (visualizations)
```

**Authentication**:
- Same JWT as web app
- Role-based access (admin check)
- Audit logging of admin actions

---

## Data Flow Examples

### Example 1: Create a Post

```
1. User enters post content in React component
2. Component collects: text, images, course ID
3. onSubmit sends POST /api/posts with JWT token
4. auth.middleware verifies token
5. post.controller validates input
6. Controller queries User and Course collections
7. Controller creates Post document in MongoDB
8. Controller returns post ID and timestamp
9. React component receives response
10. Feed is updated with new post (real-time via Socket.io)
11. Other students see new post in their feed
```

### Example 2: Take an Exam

```
1. Student sees exam in courses list
2. Clicks "Take Exam"
3. exam.controller checks if exam is open
4. Returns exam questions (answers hidden)
5. Student answers questions in UI
6. Student clicks "Submit"
7. POST /api/exams/:id/submit with answers
8. exam.controller scores answers
9. Creates ExamSubmission document
10. Increments user's totalExamsTaken
11. Returns score (if showResultsImmediately = true)
12. Lecturer can view all submissions in their course
```

### Example 3: Send a Direct Message

```
1. Student clicks on another student's profile
2. Clicks "Send Message"
3. message.controller creates Conversation if needed
4. POST /api/messages/:conversationId/messages
5. Message document created in MongoDB
6. Socket.io broadcasts 'newMessage' event to recipient
7. Recipient's client receives event in real-time
8. Message appears in recipient's chat window instantly
9. Both users have full message history (persistent)
```

---

## Deployment Architecture

```
┌─────────────────────────────────────────────────────────────┐
│ Internet / DNS                                              │
└─────────────────┬──────────────────────────────────────────┘
                  │
      ┌───────────┼───────────┐
      │           │           │
  Vercel      Vercel       TBD
  (Frontend)  (Admin)    (Backend)
  CDN served  CDN served  Node.js
     │           │           │
     └───────────┼───────────┘
                 │
        ┌────────┴────────┐
        │                 │
    MongoDB           Cloudinary
    (Data)            (Files)
```

### Frontend (Vercel)
- **Auto-scaling**: Yes
- **HTTPS**: Yes
- **CDN**: Global
- **Environment**: Node.js 18
- **Build**: `npm run build` → static files
- **Deploy**: Automatic on git push

### Admin Panel (Vercel)
- **Auto-scaling**: Yes
- **HTTPS**: Yes
- **CDN**: Global
- **Environment**: Node.js 18
- **Build**: `npm run build` → optimized production bundle

### Backend (TBD - Render, Railway, AWS, etc.)
- **Auto-scaling**: Depends on provider
- **HTTPS**: Required
- **Environment**: Node.js 18+
- **Process**: `node src/server.js`
- **Environment Variables**: `.env` file (secrets)

### Database (MongoDB Atlas)
- **Cluster**: M0 (free) or higher
- **Backup**: Automatic daily
- **Redundancy**: 3-node replica set
- **Connection**: Pooling via Mongoose

---

## Environment Separation

### Development
- Local MongoDB (or MongoDB Atlas sandbox)
- Cloudinary test account
- Test email credentials
- Frontend: localhost:3000
- Backend: localhost:5000
- Admin: localhost:3001

### Staging (PLANNED)
- Staging MongoDB
- Cloudinary staging account
- Staging email service
- Real HTTPS certificates
- Full data sync from production (anonymized)

### Production
- Production MongoDB Atlas
- Production Cloudinary account
- Production email services
- Full HTTPS
- Real domains
- Monitoring and alerting

---

## Performance Considerations

### Frontend Optimizations
- Lazy loading routes (React.lazy)
- Image optimization via Cloudinary
- Minification and bundling
- Gzip compression
- Browser caching

### Backend Optimizations
- Database indexing
- Query optimization (select specific fields)
- Pagination on list endpoints (limit 20-50 items)
- Response compression
- Caching (Redis optional)

### Database Optimizations
- Proper indexing strategy
- Connection pooling
- Read replicas (if needed)
- Sharding (if >1GB data)

---

## Monitoring & Observability

### Logging
- Server logs: Express middleware logs to console
- Error tracking: (TBD - Sentry, LogRocket, etc.)
- Audit logs: Stored in AuditLog collection

### Monitoring
- Uptime monitoring: (TBD)
- Performance monitoring: (TBD)
- Database monitoring: MongoDB Atlas charts
- Error rate: (TBD)

### Health Checks
- `/api/health` endpoint returns status
- MongoDB connectivity check
- Service dependencies check

---

## Security Architecture

**See**: [`06-AUTH-SECURITY/SECURITY-MODEL.md`](../06-AUTH-SECURITY/SECURITY-MODEL.md)

Key controls:
- HTTPS everywhere
- JWT authentication
- Role-based access control
- Input validation
- Rate limiting
- CORS configuration
- Secure headers
- Password hashing (bcryptjs)
- OTP for registration

---

## Scalability Considerations

### Current Capacity
- Estimated: 10,000-50,000 concurrent users
- Per Vercel: Automatic scaling
- Per MongoDB Atlas: Depends on tier
- Per Cloudinary: Pay-as-you-go

### Scaling Strategies (When Needed)
1. **Database**: Increase MongoDB tier, add read replicas, shard data
2. **Backend**: Horizontal scaling (multiple instances behind load balancer)
3. **Frontend**: Already CDN-distributed (Vercel)
4. **Files**: Cloudinary handles scaling automatically
5. **Cache**: Add Redis layer for frequently accessed data

---

## Related Documentation

- [`03-ARCHITECTURE/BACKEND-ARCHITECTURE.md`](./BACKEND-ARCHITECTURE.md)
- [`03-ARCHITECTURE/FRONTEND-ARCHITECTURE.md`](./FRONTEND-ARCHITECTURE.md)
- [`03-ARCHITECTURE/DATABASE-ARCHITECTURE.md`](./DATABASE-ARCHITECTURE.md)
- [`04-DATABASE/DATABASE-SCHEMA.md`](../04-DATABASE/DATABASE-SCHEMA.md)
- [`05-API/API-OVERVIEW.md`](../05-API/API-OVERVIEW.md)

# Admin Panel

> Status: IMPLEMENTED
> Last verified: 2026-09-03
> Source: UNILINK-ADMIN-PANEL repository (Next.js, TypeScript)

---

## Admin Panel Overview

**URL**: https://unilink-admin-panel.vercel.app

**Access**: Admin role only (enforced on both frontend and backend)

**Technology**:
- Framework: Next.js 15
- Language: TypeScript
- State: Zustand
- Data Fetching: TanStack React Query
- Charts: Recharts
- Styling: Tailwind CSS

---

## Dashboard Layout

### Main Dashboard

**URL**: `/dashboard`

**Widgets**:
1. **User Statistics**
   - Total users
   - Active users (last 7 days)
   - New users (today)
   - Growth trend (chart)

2. **University Statistics**
   - Total universities
   - Verified universities
   - Unverified universities
   - Request to verify count

3. **Course Statistics**
   - Total courses
   - Total units
   - Enrollment rate
   - Lecturer count

4. **System Health**
   - API status (green/yellow/red)
   - Database status
   - Last backup time
   - Response time (ms)

5. **Recent Activity**
   - Recent posts (sample)
   - Recent users (sample)
   - Recent reports (sample)

---

## User Management

### Users List

**URL**: `/users`

**Features**:
- View all users with filters
- Filter by: role, status, university, registration date
- Search by: email, name
- Sorting: by name, email, registration date, last login

**Columns**:
- Name
- Email
- University
- Role
- Status (active/suspended/deleted)
- Last Login
- Actions

### User Details

**URL**: `/users/:id`

**Information**:
- Profile: name, email, phone, university
- Account: role, status, joined date, last login, token version
- Activity: posts count, comments count, exams taken
- Courses: enrolled courses, teaching courses (if lecturer)

**Actions**:
- Promote to lecturer
- Demote to student
- Suspend account
- Delete account
- Reset password (send link)
- View activity log

---

## Content Moderation

### Reports Dashboard

**URL**: `/reports`

**Types of Reports**:
1. Harassment/bullying
2. Spam
3. Inappropriate content
4. Misinformation
5. Copyright violation
6. Other

**Report Status**:
- New (unreviewed)
- Under Review
- Resolved (action taken)
- Dismissed (not a violation)

**Columns**:
- Report ID
- Type
- Reported By
- Reported Content
- Date
- Status
- Priority (low/medium/high)

### Report Details

**URL**: `/reports/:id`

**Information**:
- Report type and reason
- Reported by (with link to user)
- Reported content (post, comment, etc.)
- Context (thread, replies, etc.)
- Reporter notes

**Actions**:
- View reported content in context
- View reporter profile
- View reported user profile
- Dismiss report
- Take action (see below)

### Moderation Actions

**Available Actions**:
1. **Warn User** - Send formal warning
2. **Remove Content** - Delete post/comment
3. **Suspend Temporarily** - 24 hours to 30 days
4. **Suspend Indefinitely** - Until manual review
5. **Terminate Account** - Permanent deletion

**Each Action**:
- Requires reason
- Automatically notifies user
- Logged in audit log
- Can be appealed by user (PLANNED)

---

## University Management

### Universities List

**URL**: `/universities`

**Columns**:
- Name
- Country
- Domain Code
- Verified Status
- User Count
- Actions

**Filters**:
- Verified/Unverified
- Country
- User count range

### Add University

**URL**: `/universities/new`

**Form**:
- Name (required)
- Country (required)
- Domain Code (e.g., uonbi.ac.ke)
- Verify Immediately (checkbox)

**Post-Creation**:
- Can send verification email to university admin
- Can auto-verify for trusted institutions

### Verify University

**Process**:
1. Admin reviews new university registration
2. Checks if legitimate
3. Clicks "Verify" button
4. University domain is approved for registration
5. Can now accept students from that domain

---

## Course & Unit Management

### Courses List

**URL**: `/courses`

**Columns**:
- Name
- Faculty
- University
- Coordinator
- Enrolled Students
- Actions

**Filters**:
- University
- Faculty
- Coordinator

### Create Course

**URL**: `/courses/new`

**Form**:
- Name (required)
- Description
- Faculty (select from dropdown)
- University (auto-filled if admin-scoped)
- Coordinator (select lecturer)

### Units List

**URL**: `/units`

**Columns**:
- Code
- Name
- Course
- Lecturer
- Students Enrolled
- Credits
- Actions

---

## Analytics

### User Growth

**URL**: `/analytics/users`

**Charts**:
- Line chart: New users per day (last 30 days)
- Bar chart: Users by university
- Pie chart: Users by role (student/lecturer/admin)
- Table: Signup trend

**Metrics**:
- Total users
- Users this month
- Average daily signups
- Month-over-month growth %

### University Growth

**URL**: `/analytics/universities`

**Charts**:
- Timeline: New universities registered
- Map: Universities by location (PLANNED)
- Table: University user counts

### Course Analytics

**URL**: `/analytics/courses` (PLANNED)

**Metrics**:
- Most popular courses
- Average enrollment per course
- Course completion rates
- Student performance by course

---

## System Monitoring

### System Health

**URL**: `/system/health`

**Status Indicators**:
- API Server: green/yellow/red
- Database: green/yellow/red
- Cloudinary: green/yellow/red
- Email Service: green/yellow/red

**Metrics**:
- API Response Time (ms)
- Database Query Time (ms)
- Error Rate (last 24h)
- Uptime %
- Last Backup Time

**Logs**:
- Recent errors (latest 50)
- Warning events
- System messages

### Audit Logs

**URL**: `/admin/audit-logs`

**Events Tracked**:
- User suspension/deletion
- Content removal
- Report actions
- University verification
- Admin role changes
- Course/unit modifications

**Columns**:
- Timestamp
- Admin (who performed action)
- Action (what was done)
- Target (who/what was affected)
- Details
- Result (success/failure)

**Filters**:
- Admin user
- Action type
- Date range
- Result (success/failure)

**Read-Only**: No edits allowed (audit trail integrity)

---

## Notifications

### Admin Notifications

**Types**:
1. New report filed
2. Multiple reports on same user
3. System error
4. Database backup failure
5. API error rate spike
6. University verification request

**Notification Center**: `/notifications`

**Features**:
- List of all notifications
- Mark as read/unread
- Delete
- Filter by type
- Priority indicator (high/medium/low)

---

## Access Control

### Admin Roles (PLANNED v2.0)

Current: Single admin role with full access

Planned tiers:
- **Super Admin** — All permissions
- **Moderator** — Content moderation, user suspension
- **Manager** — University/course management
- **Analyst** — View-only analytics

### Permission Enforcement

**Backend Checks**:
```javascript
// Every admin endpoint requires admin role
router.use(auth, requireRole('admin'));
```

**Frontend Checks**:
```javascript
// Routes guarded by ProtectedRoute
<ProtectedRoute role="admin">
  <AdminDashboard />
</ProtectedRoute>
```

**Audit Logging**:
Every admin action logged with:
- Admin ID
- Admin email
- Action type
- Target user/content
- Timestamp
- Result

---

## Performance Considerations

### Lazy Loading
- Pages load on-demand
- Large tables paginated (20-50 rows per page)
- Charts load separately

### Caching
- User list cached (5-minute TTL)
- University list cached (1-hour TTL)
- Analytics refreshed on manual request

### Real-Time Updates
- Notifications update every 30 seconds
- System health refreshes every 60 seconds
- (Socket.io integration PLANNED)

---

## Mobile Responsiveness

**Desktop** (1920px+)
- Full sidebar
- Multi-column tables
- Side-by-side charts

**Tablet** (768px-1024px)
- Collapsible sidebar
- Responsive tables
- Stacked charts

**Mobile** (320px-767px)
- Hidden sidebar (hamburger menu)
- Simplified tables (scroll horizontally)
- Full-width charts

---

## Security

### Authentication
- Same JWT as web app
- Requires admin role (verified on backend)
- Token expires after 24 hours

### Authorization
- Every route checks admin role
- Every action checks resource ownership
- No cross-admin visibility (admin A can't see admin B's private data)

### Audit Trail
- All admin actions logged
- Immutable audit logs
- Accessible only to admins

### Rate Limiting
- No special rate limits (trusted admin)
- Standard API rate limits apply

---

## Related Documentation

- [`07-ADMIN/MODERATION.md`](./MODERATION.md)
- [`07-ADMIN/USER-MANAGEMENT.md`](./USER-MANAGEMENT.md)
- [`06-AUTH-SECURITY/SECURITY-MODEL.md`](../06-AUTH-SECURITY/SECURITY-MODEL.md)

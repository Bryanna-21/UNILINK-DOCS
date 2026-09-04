# UniLink Product Overview

> Status: IMPLEMENTED
> Last verified: 2026-09-03
> Source: UNILINK-FRONTEND, UNILINK-BACKEND, UNILINK-ADMIN-PANEL repositories

---

## What is UniLink? (Plain Language)

UniLink is an all-in-one platform for university students to connect, share, study, and succeed together.

Think of it as a combination of:
- **Discord** (for real-time chat and community)
- **Instagram** (for feed and sharing)
- **Google Drive** (for file storage and sharing)
- **Slack** (for organized course communications)
- **LinkedIn** (for professional profiles and job discovery)
- **Marketplace** (for buying/selling items and services)

But designed specifically for universities, with built-in safety, moderation, and academic structure.

---

## Core User Types and Responsibilities

### 1. Students (Primary Users)

**What they can do**:
- Register with university email
- Create profile with portfolio
- Join courses and units
- Post, comment, like content
- Upload notes, assignments, study materials
- Join study groups and clubs
- Message peers and instructors
- Take exams and view results
- Browse marketplace (buy/sell items, find jobs)
- RSVP to events
- Report problematic content
- Access emergency resources

**What they cannot do**:
- Create courses (lecturers/admins only)
- Publish announcements (lecturers/admins only)
- Suspend other users (admins only)
- Access moderator dashboard (admins only)

### 2. Lecturers/Instructors (Secondary Users)

**What they can do**:
- Create courses and units
- Publish announcements
- Create assignments
- Create and publish exams
- View student submissions
- Publish results
- Create CATs (Continuous Assessment Tests)
- Publish past papers
- Create study materials
- Post course-specific announcements
- Moderate their own course discussions

**What they cannot do**:
- Suspend users (admins only)
- Delete other lecturers' content (admins only)
- Access moderation dashboard (admins only)

### 3. Administrators (Tertiary Users)

**What they can do**:
- Manage universities
- Create and delete courses and units
- Manage users (suspend, delete, change roles)
- View all content and moderate
- Handle reports and abuse
- View analytics and dashboards
- View audit logs
- Manage admin roles

**What they cannot do**:
- Create student accounts manually (students self-register)
- Modify student academic records (system-of-record is separate SIS)

---

## Academic Hierarchy

UniLink uses a four-level academic structure:

```
University
    ↓
Faculty (e.g., "Faculty of Science")
    ↓
Course (e.g., "Computer Science", "Engineering")
    ↓
Unit (e.g., "CS101: Intro to Programming", "CS201: Data Structures")
```

### How This Affects UniLink

**Search & Discovery**
- Students find units by browsing: University → Faculty → Course → Unit
- Announcements can be university-wide, faculty-wide, course-wide, or unit-specific
- Posts can be tagged to units for context

**Permissions**
- Access to unit materials requires enrollment in that unit
- Lecturers can only post in their own courses/units
- Admins can manage any university/faculty/course/unit

**Content Organization**
- Notes, assignments, past papers organized by unit
- Discussions scoped to courses or units
- Timetables specific to courses/units

**Recommendations**
- "Students in your unit also studied these notes"
- "Students taking CS201 also took CS101"

---

## Core Features

### 1. Authentication & Registration

**Status**: IMPLEMENTED

Students register using university email (.ac.ke, .uonbi.ac.ke, etc.). The system:
- Verifies email domain belongs to a known university
- Sends OTP (One-Time Password) for 2FA
- Creates account with verified status
- Issues JWT token for API access

Lecturers and admins are manually created or promoted.

**See also**: [`06-AUTH-SECURITY/AUTHENTICATION.md`](../06-AUTH-SECURITY/AUTHENTICATION.md)

---

### 2. Feed & Posts

**Status**: IMPLEMENTED

The feed is the heart of UniLink. Students can:
- Create posts (text, images, files)
- Comment on posts
- Like posts and comments
- Share posts
- Delete their own posts

Posts can be:
- Public (visible to all students at the university)
- Course-specific (visible only to students in that course)
- Private (visible only to specific people)

Posts can include:
- Text content
- Images (via Cloudinary)
- Files (PDF, Word, etc.)
- Links

**See also**: [`02-FEATURES/FEED.md`](../02-FEATURES/FEED.md)

---

### 3. Courses & Units

**Status**: IMPLEMENTED

Courses and units organize all academic content. Students:
- Browse available courses
- Enroll in courses (auto-enroll via domain, or manually)
- View unit syllabus
- Access unit announcements
- Submit assignments
- View timetable
- Join unit study groups

Lecturers:
- Create courses and units
- Publish announcements
- Set unit information
- View enrolled students

**See also**: [`02-FEATURES/COURSES.md`](../02-FEATURES/COURSES.md)

---

### 4. Assignments & Exams

**Status**: IMPLEMENTED (Assignments: basic, Exams: advanced)

**Assignments**:
- Created by lecturers
- Students submit files
- Lecturers grade and provide feedback
- Visible to enrolled students only

**Exams** (advanced):
- Lecturers create exams with multiple question types
- Students take exams online
- Automatic or manual grading
- Results published by lecturer
- Support for retakes

**CATs (Continuous Assessment Tests)**:
- Quick assessments during course
- Auto-graded
- Results instant or delayed based on lecturer settings

**See also**: [`02-FEATURES/ASSIGNMENTS.md`](../02-FEATURES/ASSIGNMENTS.md), [`02-FEATURES/EXAMS.md`](../02-FEATURES/EXAMS.md)

---

### 5. Notes & Study Materials

**Status**: IMPLEMENTED

Students can upload:
- Class notes (PDF, images)
- Study guides
- Past papers (with marking schemes)
- Summaries

All organized by course/unit and searchable.

Lecturers can publish:
- Official lecture notes
- Reading lists
- Past papers

**See also**: [`02-FEATURES/NOTES.md`](../02-FEATURES/NOTES.md)

---

### 6. Messaging & Chat

**Status**: IMPLEMENTED

Real-time messaging powered by Socket.io:
- Direct messages (1-to-1)
- Group chats (study groups, clubs)
- Course-wide discussions
- Unit-specific discussions

All searchable and persistent.

**See also**: [`02-FEATURES/MESSAGES.md`](../02-FEATURES/MESSAGES.md)

---

### 7. Study Groups & Clubs

**Status**: IMPLEMENTED

**Study Groups**:
- Student-created
- Focused on specific courses/units
- Members collaborate on assignments
- Schedule meeting times
- Private by default

**Clubs**:
- Interest-based (coding, photography, sports, etc.)
- Open membership
- Schedule events
- Post discussions

**See also**: [`02-FEATURES/STUDY-GROUPS.md`](../02-FEATURES/STUDY-GROUPS.md)

---

### 8. Events & Calendar

**Status**: IMPLEMENTED

Students can:
- Create events (lectures, meetups, social events)
- RSVP to events
- Check in with QR code
- View event timetable
- Get notifications for upcoming events

**See also**: [`02-FEATURES/EVENTS.md`](../02-FEATURES/EVENTS.md)

---

### 9. Marketplace

**Status**: IMPLEMENTED

**Listings** (Buy/Sell):
- Books, laptops, hostels, tutoring services, second-hand items
- Upload images
- Set prices
- Message sellers
- Mark items as sold

**Job Postings**:
- Internships and full-time jobs
- Posted by employers or students
- Application links
- Filter by type, location, company

**See also**: [`02-FEATURES/MARKETPLACE.md`](../02-FEATURES/MARKETPLACE.md)

---

### 10. Lost & Found

**Status**: IMPLEMENTED

Students can:
- Report lost items
- Report found items
- Post images and descriptions
- Contact reporters
- Mark items as resolved

**See also**: [`02-FEATURES/LOST-AND-FOUND.md`](../02-FEATURES/LOST-AND-FOUND.md)

---

### 11. Library System

**Status**: IMPLEMENTED

**Physical Library**:
- Browse physical books
- Borrow books
- View loan status
- Return books
- Place holds on checked-out books

**Digital Library**:
- Browse digital resources (research papers, articles, books)
- Download resources
- View reading list by course

**See also**: [`02-FEATURES/LIBRARY.md`](../02-FEATURES/LIBRARY.md)

---

### 12. Profile & Portfolio

**Status**: IMPLEMENTED

Students can create detailed profiles with:
- Bio and photo
- Skills
- Certifications and awards
- Projects
- Volunteer hours
- Languages spoken
- Resume upload
- Achievements/badges

**See also**: [`02-FEATURES/PROFILE.md`](../02-FEATURES/PROFILE.md)

---

### 13. Notifications

**Status**: IMPLEMENTED

Real-time notifications for:
- New messages
- Mentions
- Likes and comments
- Assignment deadlines
- Exam results
- Event reminders
- Announcements

**See also**: [`02-FEATURES/NOTIFICATIONS.md`](../02-FEATURES/NOTIFICATIONS.md)

---

### 14. Emergency Resources

**Status**: IMPLEMENTED

Students can access crisis resources:
- Mental health hotlines
- Counseling services
- Academic support
- Financial aid
- Medical services
- Sexual harassment support

All university-specific and curated.

**See also**: [`02-FEATURES/EMERGENCY.md`](../02-FEATURES/EMERGENCY.md)

---

### 15. Admin Dashboard

**Status**: IMPLEMENTED

Admins can:
- View user analytics (signups, active users, retention)
- Manage universities, faculties, courses, units
- Manage users (view, suspend, delete)
- Review reports and handle moderation
- View audit logs
- View system health

**See also**: [`07-ADMIN/ADMIN-PANEL.md`](../07-ADMIN/ADMIN-PANEL.md)

---

### 16. AI Study Assistant

**Status**: IMPLEMENTED (Basic, rate-limited)

Students can:
- Ask study questions
- Get explanations
- Get homework help
- Limited to 10 requests per day (rate-limited per user)
- Powered by external AI API

**See also**: [`02-FEATURES/AI-ASSISTANT.md`](../02-FEATURES/AI-ASSISTANT.md)

---

## Technology Stack

### Frontend
- **Framework**: React 18
- **Routing**: React Router v6
- **HTTP**: Axios
- **Styling**: Tailwind CSS
- **Real-time**: Socket.io client
- **Hosting**: Vercel

**Repository**: [UNILINK-FRONTEND](https://github.com/Bryanna-21/UNILINK-FRONTEND)

### Admin Panel
- **Framework**: Next.js 15
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **State**: Zustand
- **Data Fetching**: TanStack React Query
- **Charts**: Recharts
- **Hosting**: Vercel

**Repository**: [UNILINK-ADMIN-PANEL](https://github.com/Bryanna-21/UNILINK-ADMIN-PANEL)

### Backend
- **Runtime**: Node.js (v18+)
- **Framework**: Express.js
- **Language**: JavaScript
- **Database**: MongoDB
- **Real-time**: Socket.io
- **Authentication**: JWT + bcrypt
- **File Storage**: Cloudinary
- **Email**: Nodemailer + Sendinblue + Resend
- **Hosting**: (TBD)

**Repository**: [UNILINK-BACKEND](https://github.com/Bryanna-21/UNILINK-BACKEND)

---

## Design Philosophy

### 1. User-Centric
- Every feature exists to solve a real student problem
- Design for 80% of users, not edge cases
- Simplicity over features

### 2. Safety First
- Moderation built-in from day one
- Anonymous reporting encouraged
- Swift response to harassment
- No tolerance for hate speech or abuse

### 3. University Integration
- Respect the university hierarchy
- Work with existing systems (not against them)
- Admins must feel in control
- Transparency in moderation

### 4. Accessibility
- Responsive design (mobile, tablet, desktop)
- Clear error messages
- Keyboard navigation
- Color contrast compliance

### 5. Performance
- Fast loading (< 3 seconds)
- Real-time updates
- Offline support where possible
- Progressive image loading

---

## Success Stories (Real Usage)

### Student Scenario 1: Exam Prep

James is taking a Calculus final.
1. He searches UniLink for "Calculus notes"
2. Finds past papers from last semester
3. Joins the "Calculus Study Group"
4. Shares his practice problems in the group
5. Gets feedback from peers
6. Uses the AI study assistant to understand difficult concepts
7. Passes the exam

### Student Scenario 2: Lost Item

Amanda lost her ID card.
1. She posts in Lost & Found
2. A student who found it sees the post
3. They message to arrange pickup
4. Issue resolved in 2 hours

### Admin Scenario 1: Harassment Report

1. A student reports harassment in comments
2. Admin sees report in dashboard
3. Admin reviews the content
4. Admin suspends the offending user
5. User receives notification of suspension
6. Community feels safer

---

## What's Next?

**Current Focus** (v1.0):
- Stable platform with core features
- Growing user base
- Improving moderation

**Next Phase** (v2.0):
- AI recommendations
- Mobile app
- Advanced analytics
- Payment integration (for premium features)

**See also**: [`01-PRODUCT/PRODUCT-ROADMAP.md`](./PRODUCT-ROADMAP.md)

# Database Schema

> Status: IMPLEMENTED
> Last verified: 2026-09-03
> Source: UNILINK-BACKEND/src/models/*.js

---

## Database Overview

**Type**: MongoDB (NoSQL, document-oriented)

**Collections**: 30+ collections (one per entity)

**Total Size**: ~500MB-1GB (varies with usage)

**Backup Strategy**: Daily snapshots (Atlas)

**Query Language**: MongoDB query language + Mongoose ODM

---

## Core Entities

### Users Collection

**Purpose**: Store user accounts and authentication data

**Fields**:
```javascript
{
  _id: ObjectId,
  email: String (required, unique),
  passwordHash: String (bcrypt hashed),
  name: String,
  bio: String,
  profilePhoto: String (Cloudinary URL),
  universityId: ObjectId (reference to University),
  role: String (enum: ["student", "lecturer", "admin"]),
  status: String (enum: ["active", "suspended", "deleted"]),
  verified: Boolean (email verified via OTP),
  lastLogin: Date,
  tokenVersion: Number (for invalidation),
  createdAt: Date (default: now),
  updatedAt: Date
}
```

**Indexes**:
- `email` (unique)
- `universityId`
- `role`
- `status`

**Sample**:
```javascript
{
  _id: ObjectId("64a5f1c2b3d4e5f6g7h8i9j0"),
  email: "student@uonbi.ac.ke",
  passwordHash: "$2b$10$...",
  name: "John Doe",
  universityId: ObjectId("64a5f1c2b3d4e5f6g7h8i9j1"),
  role: "student",
  status: "active",
  verified: true,
  createdAt: ISODate("2026-09-01T10:00:00Z")
}
```

**Constraints**:
- Email must be unique and valid format
- Password must be hashed (never stored plain text)
- Role must be valid
- Status must be valid

---

### Universities Collection

**Purpose**: Store university information

**Fields**:
```javascript
{
  _id: ObjectId,
  name: String (required, unique case-insensitive),
  country: String,
  domainCode: String (e.g., "uonbi.ac.ke"),
  verified: Boolean (admin has verified),
  createdAt: Date
}
```

**Indexes**:
- `name` (unique, case-insensitive collation)
- `domainCode`

**Sample**:
```javascript
{
  _id: ObjectId("64a5f1c2b3d4e5f6g7h8i9j1"),
  name: "University of Nairobi",
  country: "Kenya",
  domainCode: "uonbi.ac.ke",
  verified: true,
  createdAt: ISODate("2026-08-01T00:00:00Z")
}
```

---

### Courses Collection

**Purpose**: Store courses (academic programs)

**Fields**:
```javascript
{
  _id: ObjectId,
  name: String (required),
  description: String,
  facultyId: ObjectId (reference to Faculty),
  universityId: ObjectId (reference to University),
  coordinator: ObjectId (reference to User - lecturer),
  enrolledStudents: [ObjectId] (array of User IDs),
  createdAt: Date
}
```

**Indexes**:
- `facultyId`
- `universityId`
- `coordinator`

**Sample**:
```javascript
{
  _id: ObjectId("64a5f1c2b3d4e5f6g7h8i9j2"),
  name: "Bachelor of Science in Computer Science",
  description: "4-year undergraduate program",
  facultyId: ObjectId("64a5f1c2b3d4e5f6g7h8i9j3"),
  universityId: ObjectId("64a5f1c2b3d4e5f6g7h8i9j1"),
  coordinator: ObjectId("64a5f1c2b3d4e5f6g7h8i9j4"),
  enrolledStudents: [ObjectId(...), ObjectId(...), ...],
  createdAt: ISODate("2026-01-01T00:00:00Z")
}
```

---

### Units Collection

**Purpose**: Store course units (individual classes/modules)

**Fields**:
```javascript
{
  _id: ObjectId,
  code: String (required, e.g., "CS101"),
  name: String (required),
  description: String,
  courseId: ObjectId (reference to Course),
  lecturer: ObjectId (reference to User),
  enrolledStudents: [ObjectId],
  credits: Number,
  createdAt: Date
}
```

**Indexes**:
- `courseId`
- `code`
- `lecturer`

**Sample**:
```javascript
{
  _id: ObjectId("64a5f1c2b3d4e5f6g7h8i9j5"),
  code: "CS101",
  name: "Introduction to Programming",
  courseId: ObjectId("64a5f1c2b3d4e5f6g7h8i9j2"),
  lecturer: ObjectId("64a5f1c2b3d4e5f6g7h8i9j4"),
  enrolledStudents: [ObjectId(...), ...],
  credits: 3,
  createdAt: ISODate("2026-01-15T00:00:00Z")
}
```

---

### Posts Collection

**Purpose**: Store user posts (feed content)

**Fields**:
```javascript
{
  _id: ObjectId,
  authorId: ObjectId (reference to User),
  courseId: ObjectId (reference to Course - optional),
  unitId: ObjectId (reference to Unit - optional),
  content: String,
  images: [String] (Cloudinary URLs),
  attachments: [String] (file URLs),
  likes: [ObjectId] (array of User IDs who liked),
  likeCount: Number,
  commentCount: Number,
  visibility: String (enum: ["public", "course", "private"]),
  createdAt: Date,
  updatedAt: Date
}
```

**Indexes**:
- `authorId`
- `courseId`
- `createdAt` (for sorting by date)

**Sample**:
```javascript
{
  _id: ObjectId("64a5f1c2b3d4e5f6g7h8i9j6"),
  authorId: ObjectId("64a5f1c2b3d4e5f6g7h8i9j0"),
  courseId: ObjectId("64a5f1c2b3d4e5f6g7h8i9j2"),
  content: "Passed my programming exam! 🎉",
  images: ["https://res.cloudinary.com/..."],
  likes: [ObjectId(...), ObjectId(...), ...],
  likeCount: 15,
  commentCount: 3,
  visibility: "course",
  createdAt: ISODate("2026-09-03T14:30:00Z")
}
```

---

### Comments Collection

**Purpose**: Store comments on posts

**Fields**:
```javascript
{
  _id: ObjectId,
  postId: ObjectId (reference to Post),
  authorId: ObjectId (reference to User),
  content: String,
  likes: [ObjectId],
  createdAt: Date,
  updatedAt: Date
}
```

**Indexes**:
- `postId`
- `authorId`

---

### Exams Collection

**Purpose**: Store exam definitions

**Fields**:
```javascript
{
  _id: ObjectId,
  title: String (required),
  description: String,
  unitId: ObjectId (reference to Unit),
  lecturerId: ObjectId (reference to User),
  status: String (enum: ["draft", "published", "closed"]),
  startDate: Date,
  endDate: Date,
  duration: Number (minutes),
  totalMarks: Number,
  passingMarks: Number,
  questions: [
    {
      _id: ObjectId,
      type: String (enum: ["mcq", "short_answer", "essay"]),
      question: String,
      marks: Number,
      options: [String] (for MCQ),
      correctAnswer: String,
      explanation: String
    }
  ],
  allowRetake: Boolean,
  shuffleQuestions: Boolean,
  showResultsImmediately: Boolean,
  createdAt: Date,
  updatedAt: Date
}
```

**Indexes**:
- `unitId`
- `lecturerId`
- `status`

---

### ExamSubmissions Collection

**Purpose**: Store student exam submissions and grades

**Fields**:
```javascript
{
  _id: ObjectId,
  examId: ObjectId (reference to Exam),
  studentId: ObjectId (reference to User),
  answers: [
    {
      questionId: ObjectId,
      studentAnswer: String,
      marks: Number,
      isCorrect: Boolean
    }
  ],
  totalMarks: Number,
  percentage: Number,
  status: String (enum: ["submitted", "graded", "reviewed"]),
  feedback: String,
  submittedAt: Date,
  gradedAt: Date
}
```

**Indexes**:
- `examId`
- `studentId`
- `status`

---

### Messages Collection

**Purpose**: Store direct and group messages

**Fields**:
```javascript
{
  _id: ObjectId,
  conversationId: ObjectId (reference to Conversation),
  senderId: ObjectId (reference to User),
  content: String,
  attachments: [String] (file URLs),
  readBy: [ObjectId] (users who have read),
  createdAt: Date
}
```

**Indexes**:
- `conversationId`
- `senderId`
- `createdAt`

---

### Conversations Collection

**Purpose**: Store message conversations (1-to-1 or groups)

**Fields**:
```javascript
{
  _id: ObjectId,
  name: String (optional, for group chats),
  type: String (enum: ["direct", "group"]),
  participants: [ObjectId] (array of User IDs),
  createdBy: ObjectId,
  createdAt: Date,
  lastMessageAt: Date
}
```

**Indexes**:
- `participants`
- `createdBy`

---

### Listings Collection (Marketplace)

**Purpose**: Store buy/sell marketplace items

**Fields**:
```javascript
{
  _id: ObjectId,
  title: String,
  description: String,
  category: String (enum: ["books", "laptops", "hostels", "tutors", "services", "second_hand"]),
  price: Number,
  imageUrls: [String] (Cloudinary URLs),
  sellerId: ObjectId (reference to User),
  status: String (enum: ["available", "sold"]),
  createdAt: Date
}
```

**Indexes**:
- `sellerId`
- `category`
- `status`

---

### Additional Collections

Other collections include:
- `clubs` — Student clubs and interest groups
- `study_groups` — Study groups for courses
- `events` — University events
- `assignments` — Course assignments
- `assignment_submissions` — Student assignment submissions
- `notes` — Study notes by course
- `past_papers` — Past exam papers
- `announcements` — Course announcements
- `portfolios` — Student portfolios and achievements
- `library_books` — Physical library inventory
- `book_loans` — Borrowing records
- `digital_resources` — Digital library materials
- `lost_items` — Lost and found reports
- `polls` — Community polls
- `jobs` — Job postings
- `audit_logs` — Admin action logs
- `ai_usage` — Rate limiting for AI assistant

---

## Relationships Diagram

```
University (1)
    ↓ (1:N)
Faculty (1:N) → Course (1)
                 ↓ (1:N)
             Unit (1)
                 ↓ (N:N)
             Exam, Assignment, Note
                 ↓ (1:N)
             ExamSubmission, Submission

User (1)
    ↓ (1:N)
Post (1:N) → Comment
    ↓ (1:N)
Message → Conversation ← (N:N) User
    ↓ (1:N)
Listing, Event, Club, StudyGroup
    ↓ (1:N)
Achievement, Portfolio
```

---

## Data Constraints

### Unique Constraints
- User email (globally unique)
- University name (case-insensitive unique)
- Unit code per course (unique within course)

### Foreign Key Constraints
- User.universityId must reference existing University
- Post.authorId must reference existing User
- Comment.postId must reference existing Post
- Exam.unitId must reference existing Unit

### Validation Rules
- Email: Valid format + university domain
- Password: Min 8 chars, hashed via bcryptjs
- Role: One of ["student", "lecturer", "admin"]
- Status: One of ["active", "suspended", "deleted"]
- Marks: Number between 0 and totalMarks

---

## Lifecycle & Cleanup

### Retention Policies

| Data | Retention | Notes |
|---|---|---|
| User accounts | Indefinite (or marked deleted) | Can be soft-deleted |
| Posts | Indefinite (unless deleted by user) | Can be soft-deleted |
| Messages | Indefinite (or 1-2 years) | GDPR compliance |
| Audit logs | 1-2 years | For compliance |
| Exam submissions | 1+ years | Academic records |

### Soft Delete Pattern

Instead of permanent deletion:
```javascript
// Mark as deleted
User.updateOne({ _id }, { status: "deleted", deletedAt: new Date() }))

// Exclude deleted in queries
User.find({ status: { $ne: "deleted" } })
```

Benefits:
- Maintain referential integrity
- Support audit trails
- Allow data recovery
- GDPR compliance (pseudo-anonymization)

---

## Performance Optimization

### Indexing Strategy

**Compound Indexes** (for common queries):
```javascript
// Find posts by course, sorted by date
db.posts.createIndex({ courseId: 1, createdAt: -1 })

// Find messages in conversation
db.messages.createIndex({ conversationId: 1, createdAt: -1 })
```

**Single Indexes** (for filtering):
```javascript
db.users.createIndex({ role: 1 })
db.exams.createIndex({ status: 1 })
```

### Query Optimization

```javascript
// Bad: Returns all fields
const posts = await Post.find({ courseId });

// Better: Select only needed fields
const posts = await Post.find({ courseId })
  .select("content authorId likeCount createdAt")
  .limit(20)
  .sort({ createdAt: -1 });
```

### Denormalization

For performance, some data is duplicated:
```javascript
Post: {
  content: String,
  authorId: ObjectId,      // Reference
  authorName: String,      // Denormalized (quick display)
  likeCount: Number,       // Denormalized (cached)
  likes: [ObjectId]        // Keep list for O(1) lookup
}
```

---

## Backup & Recovery

### Backup Strategy
- **Frequency**: Daily automatic snapshots (Atlas)
- **Retention**: 90 days
- **Testing**: Weekly restore tests
- **Recovery Time**: < 1 hour

### Disaster Recovery
- Multiple regions (if using Atlas)
- Connection pooling
- Automatic failover

---

## Related Documentation

- [`04-DATABASE/USERS.md`](./USERS.md) — User entity details
- [`04-DATABASE/DATABASE-ARCHITECTURE.md`](./DATABASE-ARCHITECTURE.md)
- [`03-ARCHITECTURE/SYSTEM-ARCHITECTURE.md`](../03-ARCHITECTURE/SYSTEM-ARCHITECTURE.md)

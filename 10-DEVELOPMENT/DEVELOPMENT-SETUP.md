# Development Setup

> Status: IMPLEMENTED
> Last verified: 2026-09-03
> Source: README.md files in all three repositories

---

## Prerequisites

### System Requirements

- **OS**: macOS, Linux, or Windows with WSL2
- **Node.js**: v18.0.0 or higher
- **npm**: v9.0.0 or higher
- **Git**: v2.30.0 or higher
- **MongoDB**: v4.4+ (local or Atlas)

### Development Tools (Recommended)

- **Code Editor**: Visual Studio Code (with ESLint, Prettier extensions)
- **API Testing**: Postman or Insomnia
- **Git GUI**: GitHub Desktop or GitKraken (optional)
- **Terminal**: zsh or bash (or PowerShell on Windows)

---

## Installation

### Step 1: Clone All Repositories

```bash
# Create a development directory
mkdir unilink-dev && cd unilink-dev

# Clone all three repositories
git clone https://github.com/Bryanna-21/UNILINK-FRONTEND.git
git clone https://github.com/Bryanna-21/UNILINK-BACKEND.git
git clone https://github.com/Bryanna-21/UNILINK-ADMIN-PANEL.git
git clone https://github.com/Bryanna-21/UNILINK-DOCS.git

# Directory structure
unilink-dev/
├── UNILINK-FRONTEND/
├── UNILINK-BACKEND/
├── UNILINK-ADMIN-PANEL/
└── UNILINK-DOCS/
```

### Step 2: Install Backend

```bash
cd UNILINK-BACKEND

# Install dependencies
npm install

# Create .env file
cp .env.example .env

# Edit .env with your values (see below)
nano .env

# Start development server
npm run dev
# Server runs on http://localhost:5000
```

**Backend .env file**:
```env
# Server
NODE_ENV=development
PORT=5000

# Database
MONGODB_URI=mongodb://localhost:27017/unilink
# OR for MongoDB Atlas:
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/unilink?retryWrites=true&w=majority

# JWT
JWT_SECRET=your-super-secret-key-min-32-chars-long

# Cloudinary (File Storage)
CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-api-key
CLOUDINARY_API_SECRET=your-api-secret

# Email Services
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-password

# Sendinblue (Optional)
SIB_API_KEY=your-sendinblue-api-key

# Resend (Optional)
RESEND_API_KEY=your-resend-api-key

# Frontend URL (for CORS)
FRONTEND_URL=http://localhost:3000
ADMIN_URL=http://localhost:3001
```

### Step 3: Setup MongoDB

**Option A: Local MongoDB**

```bash
# macOS with Homebrew
brew tap mongodb/brew
brew install mongodb-community
brew services start mongodb-community

# Linux
sudo apt-get install -y mongodb-org
sudo systemctl start mongod

# Windows (via WSL)
sudo apt-get install -y mongodb
sudo systemctl start mongodb
```

**Option B: MongoDB Atlas (Cloud)**

1. Go to https://www.mongodb.com/cloud/atlas
2. Create account and cluster
3. Get connection string
4. Set `MONGODB_URI` in .env

### Step 4: Install Frontend

```bash
cd UNILINK-FRONTEND

# Install dependencies
npm install

# Create .env.local file
cp .env.example .env.local

# Edit with your API URL
nano .env.local
```

**Frontend .env.local**:
```env
REACT_APP_API_URL=http://localhost:5000/api
REACT_APP_ENV=development
```

**Start frontend**:
```bash
npm start
# App runs on http://localhost:3000
```

### Step 5: Install Admin Panel

```bash
cd UNILINK-ADMIN-PANEL

# Install dependencies
npm install

# Create .env.local file
cp .env.example .env.local

# Edit with your API URL
nano .env.local
```

**Admin .env.local**:
```env
NEXT_PUBLIC_API_URL=http://localhost:5000/api
NODE_ENV=development
```

**Start admin panel**:
```bash
npm run dev
# Admin panel runs on http://localhost:3001
```

---

## Running Development Services

### Terminal 1: Backend

```bash
cd UNILINK-BACKEND
npm run dev
# Watches for changes, auto-restarts
# Runs on http://localhost:5000
```

### Terminal 2: Frontend

```bash
cd UNILINK-FRONTEND
npm start
# Auto-reloads on changes
# Runs on http://localhost:3000
```

### Terminal 3: Admin Panel

```bash
cd UNILINK-ADMIN-PANEL
npm run dev
# Auto-reloads on changes
# Runs on http://localhost:3001
```

### Terminal 4: MongoDB (if local)

```bash
# If using local MongoDB
mongosh
# Opens MongoDB shell
# You can inspect databases: show dbs, use unilink, etc.
```

---

## Testing Your Setup

### 1. Check Backend Health

```bash
curl http://localhost:5000/api/health

# Expected response:
{
  "status": "OK",
  "message": "UniLink backend is healthy",
  "timestamp": "2026-09-04T12:00:00Z"
}
```

### 2. Register a User

```bash
# 1. First, send OTP
curl -X POST http://localhost:5000/api/auth/send-otp \
  -H "Content-Type: application/json" \
  -d '{"email": "test@uonbi.ac.ke"}'

# 2. Check console or email for OTP (in dev, logged to console)

# 3. Register with OTP
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@uonbi.ac.ke",
    "password": "Password123!",
    "name": "Test User",
    "otp": "123456"
  }'
```

### 3. Login

```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@uonbi.ac.ke",
    "password": "Password123!"
  }'

# Response includes token
```

### 4. Access Frontend

- Navigate to http://localhost:3000
- Click "Register"
- Enter email (must end with university domain)
- Verify with OTP
- Login and explore

### 5. Access Admin Panel

- Navigate to http://localhost:3001
- You need an admin account (see below)

---

## Creating Admin Account

### Seed Initial Admin

```bash
cd UNILINK-BACKEND

# Run seed script
node scripts/seedAdmin.js

# Follow prompts:
# - Enter admin email: admin@uonbi.ac.ke
# - Enter admin password: AdminPassword123!
```

Admin account is now created and can login to admin panel.

---

## Git Workflow

### Branching Strategy

**Main branches**:
- `main` - Production-ready code
- `develop` - Integration branch for features

**Feature branches**:
```bash
# Create feature branch
git checkout -b feature/feature-name

# Make changes
git add .
git commit -m "Add feature: description"

# Push and create PR
git push origin feature/feature-name
# Then create PR on GitHub
```

**Branch naming**:
- `feature/add-user-profile`
- `fix/auth-token-expiry`
- `docs/update-readme`
- `refactor/optimize-queries`

### Commit Message Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types**:
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation
- `refactor:` Code refactor (no feature change)
- `test:` Add/update tests
- `chore:` Build, dependencies, etc.

**Example**:
```
feat(auth): Add email verification via OTP

Implements OTP-based email verification during registration.
Users must verify their email before account is fully active.

Closes #123
```

---

## Code Standards

### ESLint & Prettier

**Backend**:
```bash
cd UNILINK-BACKEND

# Fix linting issues
npm run lint:fix

# Format code
npm run format
```

**Frontend**:
```bash
cd UNILINK-FRONTEND

# Check linting
npm run lint
```

### Style Guide

**JavaScript/Node.js**:
- Use ES6+ syntax (const/let, arrow functions, destructuring)
- Use async/await for promises
- Comment complex logic
- Use meaningful variable names

**React**:
- Functional components only (no class components)
- Use hooks (useState, useEffect, useContext)
- Props validation with PropTypes or TypeScript
- Memoize expensive computations

**Code Structure**:
```
Backend/
├── src/
│   ├── routes/          # Route definitions
│   ├── controllers/      # Business logic
│   ├── models/           # Database schemas
│   ├── middleware/       # Auth, validation, etc.
│   ├── utils/            # Helper functions
│   ├── app.js            # Express app setup
│   └── server.js         # Server startup
├── scripts/              # Utility scripts (seed, etc.)
└── .env.example          # Environment variable template
```

---

## Debugging

### Backend Debugging

**Console Logs**:
```javascript
console.log('Debug:', variable);  // Use sparingly
console.error('Error:', error);    // For errors
```

**Node Debugger**:
```bash
node --inspect src/server.js
# Open chrome://inspect in Chrome
```

### Frontend Debugging

**Browser DevTools**:
- Open DevTools (F12)
- Console: Check for errors
- Network: Check API calls
- React DevTools: Inspect component state

**Debugging Requests**:
```javascript
// In React component
console.log('Making request to:', url);
const response = await fetch(url, options);
console.log('Response:', response);
```

### Database Debugging

**MongoDB Shell**:
```bash
mongosh

# Connect to database
use unilink

# View collections
show collections

# Query data
db.users.find({})
db.posts.find({ courseId: ObjectId("...") })

# Count documents
db.users.countDocuments()
```

---

## Troubleshooting

### Backend won't start

**Error**: `ECONNREFUSED - Cannot connect to MongoDB`

**Solution**: Ensure MongoDB is running
```bash
# Check if MongoDB is running
mongosh

# If not running, start it
brew services start mongodb-community  # macOS
sudo systemctl start mongod            # Linux
```

### Frontend can't reach backend

**Error**: `CORS error` or `Failed to fetch`

**Solution**: Check backend is running on 5000
```bash
curl http://localhost:5000/api/health

# If fails, check .env FRONTEND_URL matches frontend URL
```

### Port already in use

**Error**: `EADDRINUSE - Port 5000 is already in use`

**Solution**: Kill process using port
```bash
# macOS/Linux
lsof -ti:5000 | xargs kill -9

# Windows
netstat -ano | findstr :5000
taskkill /PID <PID> /F
```

### Dependencies not installed

**Error**: `Cannot find module`

**Solution**: Reinstall dependencies
```bash
rm -rf node_modules package-lock.json
npm install
```

---

## Performance Tips

1. **Use React Profiler** to find slow components
2. **Lazy load images** with Cloudinary URLs
3. **Paginate large lists** (don't load all posts at once)
4. **Debounce search** to reduce API calls
5. **Use Redux DevTools** to debug state changes

---

## Related Documentation

- [`11-TESTING/`](../11-TESTING/) - Testing strategies
- [`10-DEVELOPMENT/GIT-WORKFLOW.md`](./GIT-WORKFLOW.md)
- Each repo's README.md file

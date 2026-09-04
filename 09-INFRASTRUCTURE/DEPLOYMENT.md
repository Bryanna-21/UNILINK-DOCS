# Deployment Guide

> Status: IMPLEMENTED (Frontend & Admin), PARTIAL (Backend)
> Last verified: 2026-09-03
> Source: Deployment configurations and hosting providers

---

## Deployment Architecture

```
GitHub Repositories
    |
    +-> Vercel (Frontend + Admin Panel)
    |
    +-> TBD (Backend Node.js server)
    |
    +-> MongoDB Atlas (Database)
    |
    +-> Cloudinary (File Storage)
```

---

## Frontend Deployment (Vercel)

### Status

✅ **IMPLEMENTED & LIVE**

**URL**: https://unilink-frontend-green.vercel.app

### Setup

1. **Connect Repository**
   - Go to https://vercel.com
   - Click "New Project"
   - Import UNILINK-FRONTEND repository
   - Select GitHub organization

2. **Configure Build**
   - Framework: React
   - Build Command: `npm run build`
   - Output Directory: `build`
   - Install Command: `npm install`

3. **Environment Variables**
   ```
   REACT_APP_API_URL=https://api.unilink.app/api
   REACT_APP_ENV=production
   ```

4. **Deploy**
   - Click "Deploy"
   - Vercel builds and deploys automatically
   - URL provided

### Auto-Deploy on Push

**Branches**:
- `main` → Production (https://unilink-frontend-green.vercel.app)
- `develop` → Staging (separate Vercel project, optional)

**Process**:
1. Push code to GitHub
2. Vercel webhook triggers
3. Vercel builds project
4. Tests run (if configured)
5. Deployed to CDN
6. Available globally in ~30 seconds

### Custom Domain (Optional)

1. In Vercel Dashboard: Settings → Domains
2. Add domain: `unilink.app`
3. Update DNS records (Vercel shows instructions)
4. Wait for DNS propagation (~24 hours)
5. Auto HTTPS via Let's Encrypt

---

## Admin Panel Deployment (Vercel)

### Status

✅ **IMPLEMENTED & LIVE**

**URL**: https://unilink-admin-panel.vercel.app

### Setup (Same as Frontend)

1. Import UNILINK-ADMIN-PANEL to Vercel
2. Build Command: `npm run build`
3. Output Directory: `.next`
4. Environment Variables:
   ```
   NEXT_PUBLIC_API_URL=https://api.unilink.app/api
   ```
5. Deploy

### Differences from Frontend

- **Framework**: Next.js (not React)
- **Output**: `.next` directory (not `build`)
- **Serverless**: Next.js API routes possible (not used in v1.0)
- **Performance**: Automatic image optimization

---

## Backend Deployment (TBD)

### Status

🔶 **PARTIALLY IMPLEMENTED**

**Current**: Running locally or manually deployed

**Recommended Options**:

#### Option 1: Railway.app (Recommended for starters)

**Pros**:
- Free tier ($5/month)
- Git integration
- PostgreSQL/MongoDB support
- Simple deployment

**Steps**:
1. Go to https://railway.app
2. Create account via GitHub
3. New Project → GitHub repo (UNILINK-BACKEND)
4. Configure variables (.env)
5. Deploy
6. Get production URL

**Cost**: $5-50/month depending on usage

#### Option 2: Render.com

**Pros**:
- Free tier available
- Auto-deploys from GitHub
- PostgreSQL included
- Good uptime

**Steps**:
1. Go to https://render.com
2. Create account
3. New Web Service → GitHub repo
4. Select Node.js environment
5. Set start command: `node src/server.js`
6. Add environment variables
7. Deploy

**Cost**: Free tier with limitations, $7+/month for production

#### Option 3: Heroku (Legacy - now paid)

**Cost**: $7/month minimum (free tier removed)

#### Option 4: AWS / Google Cloud / Azure

**Pros**: Scale to any size, pay-as-you-go

**Cons**: Complex setup, overkill for v1.0

**Use when**: User base grows beyond 10k concurrent users

### Recommended: Railway + MongoDB Atlas

**Setup**:
```
GitHub UNILINK-BACKEND
    ↓
Railway.app (auto-deploys)
    ↓
HTTPS endpoint (e.g., https://api-prod-xxx.railway.app)
    ↓
MongoDB Atlas (database)
    ↓
Cloudinary (file storage)
```

**Environment Variables for Railway**:
```
NODE_ENV=production
PORT=8080
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/unilink
JWT_SECRET=<generate-random-string-32-chars>
CLOUDINARY_CLOUD_NAME=your-cloudinary-name
CLOUDINARY_API_KEY=your-key
CLOUDINARY_API_SECRET=your-secret
FRONTEND_URL=https://unilink-frontend-green.vercel.app
ADMIN_URL=https://unilink-admin-panel.vercel.app
```

**Cost**: ~$10-30/month for small-medium usage

---

## Database Deployment (MongoDB Atlas)

### Status

✅ **IMPLEMENTED**

**Provider**: MongoDB Atlas (cloud)

### Setup

1. **Create Atlas Account**
   - Go to https://www.mongodb.com/cloud/atlas
   - Sign up (free tier available)
   - Create organization and project

2. **Create Cluster**
   - Cluster tier: M0 (free) for dev/staging
   - Cluster tier: M2+ for production
   - Cloud provider: AWS (recommended)
   - Region: Closest to users

3. **Add Database User**
   - Database Access → Add User
   - Username: `unilink_user`
   - Password: Generate secure password
   - Permissions: Read/write to any database

4. **Whitelist IP Addresses**
   - Network Access → Add IP
   - Allow: 0.0.0.0/0 (for dev)
   - Restrict to known IPs in production

5. **Get Connection String**
   - Cluster → Connect → Drivers
   - Copy connection string
   - Replace <user>, <password>, <database>
   - Use as MONGODB_URI

### Tiers

| Tier | Cost | Storage | Good For |
|---|---|---|---|
| M0 | Free | 512MB | Testing, development |
| M2 | $9/mo | 2GB | Small production |
| M5 | $57/mo | 10GB | Medium production |
| M10 | $95/mo | 10GB | Large production |

### Backups

**Automatic**: Daily snapshots (Atlas)

**Retention**: 90 days (free tier), longer with paid

**Recovery**: Point-in-time restore available

---

## File Storage Deployment (Cloudinary)

### Status

✅ **IMPLEMENTED**

**Provider**: Cloudinary (CDN for images/files)

### Setup

1. **Create Account**
   - Go to https://cloudinary.com
   - Sign up (free tier: 25GB storage)

2. **Get Credentials**
   - Dashboard → Account
   - Cloud Name: `abc123def`
   - API Key: `your-api-key`
   - API Secret: `your-api-secret` (keep secret!)

3. **Configure in Backend**
   ```env
   CLOUDINARY_CLOUD_NAME=your-cloud-name
   CLOUDINARY_API_KEY=your-api-key
   CLOUDINARY_API_SECRET=your-api-secret
   ```

### Features

- **Auto-optimization**: Images automatically compressed
- **Responsive**: Serves appropriate size to device
- **CDN**: Global edge servers
- **Transformations**: Resize, crop, watermark, etc.
- **Security**: Signed URLs prevent abuse

### Tiers

| Tier | Cost | Storage | BW | Good For |
|---|---|---|---|---|
| Free | Free | 25GB | 25GB/mo | Dev, small prod |
| Plus | $99/mo | 200GB | 200GB/mo | Medium |
| Advanced | $249/mo | 500GB | 500GB/mo | Large |

---

## Email Service Deployment

### Current Setup

Three email providers for redundancy:

1. **Nodemailer** (SMTP)
   - Development: Gmail SMTP
   - Production: Dedicated email server or Sendgrid

2. **Sendinblue/Brevo**
   - Transactional emails
   - API-based
   - ~$0.10 per email or subscription

3. **Resend**
   - Modern email service
   - Webhook support
   - Great for transactional emails

### Configuration

**Development** (.env):
```env
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-password
SIB_API_KEY=your-sendinblue-key
RESEND_API_KEY=your-resend-key
```

**Production**:
- Use professional email service (SendGrid, AWS SES, Brevo)
- Cost: ~$10-50/month for 10k-100k emails

---

## SSL/HTTPS Certificates

### Frontend & Admin (Vercel)
- ✅ Automatic via Let's Encrypt
- ✅ Auto-renewal
- ✅ Applied to all domains

### Backend (Railway, Render, etc.)
- ✅ Automatic via Let's Encrypt
- ✅ Applied to provided domain
- ✅ Auto-renewal

### Custom Domains
- Go to hosting provider's domain settings
- Update DNS records (CNAME or A record)
- Provider automatically provisions certificate
- Takes ~5-30 minutes

---

## Monitoring & Logging

### Application Monitoring (TBD)

**Recommended Services**:
- **Sentry** (Error tracking) - Free tier available
- **LogRocket** (Session replay) - $99+/mo
- **Datadog** (Full monitoring) - $15+/mo
- **New Relic** (APM) - Free tier available

### Setup Sentry (Recommended)

1. Go to https://sentry.io
2. Create account and project
3. Select Node.js for backend
4. Get DSN (Data Source Name)
5. Add to backend .env: `SENTRY_DSN=<dsn>`
6. Initialize in app.js:
   ```javascript
   const Sentry = require('@sentry/node');
   Sentry.init({ dsn: process.env.SENTRY_DSN });
   ```
7. Errors automatically tracked

---

## Performance Optimization

### Frontend
- Images optimized via Cloudinary
- Vercel CDN caches static files
- Code splitting via React.lazy
- Gzip compression enabled

### Admin Panel
- Next.js automatic optimization
- Image optimization via next/image
- Vercel CDN for distribution

### Backend
- Enable gzip compression
- Use connection pooling for MongoDB
- Implement caching (Redis optional)
- Rate limiting to prevent abuse

### Database
- Proper indexing (see database docs)
- Pagination on list endpoints
- Query optimization

---

## Scaling Strategy

### Phase 1: Current (~10k users)
- Vercel frontend ✅
- Vercel admin panel ✅
- Railway backend ✅
- MongoDB Atlas M2 ✅
- Cloudinary free tier ✅

**Cost**: ~$50-100/month

### Phase 2: Growth (50k users)
- Horizontal scaling on Railway
- MongoDB Atlas M5
- Cloudinary Plus tier
- Add Redis cache

**Cost**: ~$200-300/month

### Phase 3: Scale (500k+ users)
- AWS/Google Cloud for backend
- MongoDB sharding
- Cloudinary Advanced tier
- Dedicated CDN (Cloudflare)

**Cost**: $1000+/month

---

## Deployment Checklist

### Pre-Deployment
- [ ] All tests passing
- [ ] Environment variables configured
- [ ] Security credentials rotated
- [ ] Database backups enabled
- [ ] Monitoring setup

### Deployment
- [ ] Database migrations run
- [ ] Frontend deployed
- [ ] Admin panel deployed
- [ ] Backend deployed
- [ ] Health checks passing

### Post-Deployment
- [ ] Test all features
- [ ] Check error logs
- [ ] Verify email delivery
- [ ] Test file uploads
- [ ] Monitor performance

---

## Rollback Procedure

### If Deployment Fails

**Vercel**:
1. Go to Deployments
2. Select previous stable deployment
3. Click "Redeploy"
4. Takes ~1 minute

**Backend**:
1. Check error logs
2. Fix issue in code
3. Push to GitHub
4. Auto-deploys (if configured)

**Database**:
1. Use MongoDB Atlas point-in-time recovery
2. Or restore from backup
3. Takes ~5-30 minutes

---

## Related Documentation

- [`09-INFRASTRUCTURE/MONITORING.md`](./MONITORING.md) (if exists)
- [`10-DEVELOPMENT/DEVELOPMENT-SETUP.md`](../10-DEVELOPMENT/DEVELOPMENT-SETUP.md)
- Each repository's README.md

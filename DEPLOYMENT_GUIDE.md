# Right Tech Centre - Production Deployment Guide

## 🚀 Deployment Overview

This guide covers deploying Right Tech Centre to DigitalOcean App Platform (backend) and Vercel (frontend).

---

## 📋 Prerequisites

### Required Accounts & Services
- ✅ DigitalOcean Account (for backend API)
- ✅ MongoDB Atlas Account or DigitalOcean Managed MongoDB
- ✅ Vercel Account (for frontend deployment)
- ✅ GitHub Repository with code

### Required API Keys
- ✅ MongoDB Connection String
- ✅ JWT Secret (generate secure random string)
- ✅ Stripe API Keys (if using payments)
- ✅ Cloudinary API Keys (for file uploads)
- ✅ Email Service Credentials (SMTP)
- ✅ OpenAI API Key (if using AI features)
- ✅ Zoom API Keys (if using video features)

---

## 🔧 Configuration Changes Made

### Fixed Issues ✅

1. **Database Configuration** - Replaced PostgreSQL with MongoDB
2. **Frontend Environment** - Added `.env` and `.env.production` files
3. **Health Endpoint** - Added `/health` route for health checks
4. **Procfile** - Fixed for proper monorepo structure
5. **Package.json** - Removed circular postinstall dependency
6. **SSL Configuration** - Fixed MongoDB connection for production
7. **CORS Settings** - Configured for Vercel frontend URL

---

## 📦 Backend Deployment (DigitalOcean)

### Step 1: Setup MongoDB

**Option A: MongoDB Atlas (Recommended)**
1. Go to https://www.mongodb.com/cloud/atlas
2. Create a free cluster or use existing one
3. Get connection string: `mongodb+srv://username:password@cluster.mongodb.net/righttechcentre?retryWrites=true&w=majority`

**Option B: DigitalOcean Managed MongoDB**
1. Go to DigitalOcean Dashboard → Databases
2. Create MongoDB cluster
3. Get connection string from database settings

### Step 2: Configure Environment Variables

In DigitalOcean App Platform Dashboard:
1. Go to your app → Settings → Environment Variables
2. Add these **required** variables:

```bash
# Database (REQUIRED)
MONGO_URI=your_mongodb_connection_string_here
DB_URI=your_mongodb_connection_string_here

# JWT (REQUIRED - Generate secure random strings)
JWT_SECRET=your_32_char_random_string_here
JWT_REFRESH_SECRET=your_32_char_random_string_here

# Frontend URL (REQUIRED)
FRONTEND_URL=https://righttechcentre.vercel.app
CLIENT_URL=https://righttechcentre.vercel.app
CORS_ORIGIN=https://righttechcentre.vercel.app

# Application (REQUIRED)
NODE_ENV=production
PORT=8080
NPM_CONFIG_LEGACY_PEER_DEPS=true

# Admin Account (REQUIRED)
ADMIN_EMAIL=admin@righttechcentre.com
ADMIN_PASSWORD=your_secure_password_here

# Email (REQUIRED for notifications)
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your-app-specific-password
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587

# Stripe (if using payments)
STRIPE_SECRET_KEY=sk_live_your_key_here

# Cloudinary (if using file uploads)
CLOUDINARY_URL=cloudinary://api_key:api_secret@cloud_name

# OpenAI (if using AI features)
OPENAI_API_KEY=sk-your_key_here

# Zoom (if using video features)
ZOOM_API_KEY=your_key_here
ZOOM_API_SECRET=your_secret_here
```

### Step 3: Deploy Backend

**Method 1: Using DigitalOcean Dashboard**
1. Go to https://cloud.digitalocean.com/apps
2. Click "Create App"
3. Connect your GitHub repository: `linolazarous/right-tech-centreinc`
4. Select branch: `main` or `master`
5. Set source directory: `backend`
6. Build command: `npm ci --legacy-peer-deps`
7. Run command: `node src/server.js`
8. Set HTTP Port: `8080`
9. Add environment variables from Step 2
10. Click "Deploy"

**Method 2: Using spec.yaml**
1. Update `backend/spec.yaml` with your environment variables
2. Run: `doctl apps create --spec backend/spec.yaml`

### Step 4: Verify Backend Deployment

Test these endpoints:
```bash
# Health check
curl https://righttechcentre-kn5oq.ondigitalocean.app/health

# API root
curl https://righttechcentre-kn5oq.ondigitalocean.app/

# Expected response: {"success": true, "status": "healthy", ...}
```

---

## 🎨 Frontend Deployment (Vercel)

### Step 1: Configure Frontend Environment

Update `frontend/.env.production` with your backend URL:
```bash
REACT_APP_BACKEND_URL=https://righttechcentre-kn5oq.ondigitalocean.app
REACT_APP_API_BASE_URL=https://righttechcentre-kn5oq.ondigitalocean.app
```

### Step 2: Deploy to Vercel

**Method 1: Using Vercel Dashboard**
1. Go to https://vercel.com/new
2. Import your GitHub repository
3. Root Directory: `frontend`
4. Framework Preset: `Create React App`
5. Build Command: `npm run build` or `yarn build`
6. Output Directory: `build`
7. Add environment variables:
   ```
   REACT_APP_BACKEND_URL=https://righttechcentre-kn5oq.ondigitalocean.app
   REACT_APP_API_BASE_URL=https://righttechcentre-kn5oq.ondigitalocean.app
   REACT_APP_STRIPE_PUBLIC_KEY=pk_live_your_key
   ```
8. Click "Deploy"

**Method 2: Using Vercel CLI**
```bash
cd frontend
npm install -g vercel
vercel --prod
```

### Step 3: Update Backend CORS

Once you have your Vercel URL, update backend environment variables:
```bash
FRONTEND_URL=https://your-vercel-app.vercel.app
CLIENT_URL=https://your-vercel-app.vercel.app
CORS_ORIGIN=https://your-vercel-app.vercel.app
```

---

## 🔍 Testing Deployment

### Backend Tests
```bash
# Health check
curl https://righttechcentre-kn5oq.ondigitalocean.app/health

# API root
curl https://righttechcentre-kn5oq.ondigitalocean.app/

# Test CORS
curl -H "Origin: https://righttechcentre.vercel.app" \
     -H "Access-Control-Request-Method: POST" \
     -X OPTIONS \
     https://righttechcentre-kn5oq.ondigitalocean.app/api/auth/login
```

### Frontend Tests
1. Open browser: https://righttechcentre.vercel.app
2. Open DevTools → Console (check for errors)
3. Open DevTools → Network tab
4. Try to login/register
5. Verify API calls are going to DigitalOcean backend

---

## 🛠️ Troubleshooting

### Backend Issues

**Problem: "Cannot connect to database"**
- ✅ Check MongoDB connection string is correct
- ✅ Verify MongoDB cluster allows connections from anywhere (0.0.0.0/0) or DigitalOcean IPs
- ✅ Check MongoDB user has read/write permissions
- ✅ Test connection: `mongosh "your_connection_string"`

**Problem: "Health check failed"**
- ✅ Verify `/health` endpoint returns 200
- ✅ Check app logs in DigitalOcean dashboard
- ✅ Ensure PORT is set to 8080
- ✅ Check if service is running

**Problem: "CORS errors"**
- ✅ Verify FRONTEND_URL matches your Vercel deployment
- ✅ Check backend security middleware is allowing origin
- ✅ Ensure requests include proper headers

### Frontend Issues

**Problem: "Network error" or "Failed to fetch"**
- ✅ Check REACT_APP_BACKEND_URL is correct
- ✅ Verify backend is running and accessible
- ✅ Check browser console for CORS errors
- ✅ Test backend URL directly in browser

**Problem: "Page not found" after deployment**
- ✅ Verify build completed successfully
- ✅ Check output directory is set to `build`
- ✅ Ensure all routes are handled by React Router

---

## 📊 Monitoring & Logs

### DigitalOcean Backend
- View logs: App Dashboard → Runtime Logs
- Monitor metrics: App Dashboard → Insights
- Set up alerts: App Dashboard → Alerts

### Vercel Frontend
- View logs: Project → Deployments → [Deployment] → Function Logs
- Monitor analytics: Project → Analytics
- Check build logs: Project → Deployments → [Deployment] → Build Logs

---

## 🔒 Security Checklist

- ✅ All API keys stored in environment variables (not in code)
- ✅ JWT secrets are strong random strings (32+ characters)
- ✅ MongoDB connection string includes authentication
- ✅ CORS configured to only allow your frontend URL
- ✅ Rate limiting enabled on backend
- ✅ HTTPS enforced on both frontend and backend
- ✅ Admin password is strong and secure
- ✅ Email credentials use app-specific passwords

---

## 📝 Post-Deployment Tasks

1. **Create Admin Account**
   ```bash
   # SSH into DigitalOcean console or run locally
   npm run seed:admin
   ```

2. **Test All Features**
   - User registration/login
   - Course enrollment
   - Payment processing (if enabled)
   - File uploads
   - Email notifications

3. **Setup Monitoring**
   - Configure error tracking (Sentry)
   - Setup uptime monitoring
   - Enable performance monitoring

4. **Documentation**
   - Update API documentation
   - Document deployment process
   - Create runbook for common issues

---

## 🆘 Support

### Resources
- DigitalOcean Docs: https://docs.digitalocean.com/products/app-platform/
- MongoDB Atlas Docs: https://docs.atlas.mongodb.com/
- Vercel Docs: https://vercel.com/docs
- GitHub Repo: https://github.com/linolazarous/right-tech-centreinc

### Contact
- Infrastructure Team: infra@righttechcentre.com
- Academic Support: support@righttechcentre.com

---

## 📅 Maintenance

### Regular Tasks
- **Daily**: Monitor logs and error rates
- **Weekly**: Check system health and performance metrics
- **Monthly**: Review and update dependencies
- **Quarterly**: Security audit and penetration testing

### Backup Strategy
- MongoDB: Automated daily backups (7-day retention)
- Code: Version controlled via GitHub
- Environment Variables: Documented and backed up securely

---

**Last Updated**: December 27, 2024  
**Version**: 2.0  
**Status**: Production Ready ✅

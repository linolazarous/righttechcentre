# 🚀 Quick Start - Deploy in 15 Minutes

This is the fastest path to get Right Tech Centre deployed to production. For detailed information, see DEPLOYMENT_GUIDE.md.

---

## ⏱️ Prerequisites (5 minutes)

### 1. Get MongoDB Connection String
**Choose one:**

**Option A: MongoDB Atlas (Free)**
1. Go to https://www.mongodb.com/cloud/atlas
2. Sign up / Log in
3. Create free cluster (M0)
4. Database Access → Add user (username + password)
5. Network Access → Add IP (allow all: 0.0.0.0/0)
6. Connect → Connect your application → Copy connection string
7. Replace `<password>` and `<dbname>` in string

**Option B: DigitalOcean Managed MongoDB ($15/month)**
1. DigitalOcean → Databases → Create MongoDB
2. Copy connection string from database dashboard

### 2. Generate JWT Secrets
Run this command twice to get two different secrets:
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

### 3. Setup Email (Gmail recommended)
1. Gmail → Account → Security → 2-Step Verification (turn on)
2. App passwords → Generate password for "Mail"
3. Save this password

**You're ready! Let's deploy** 🎉

---

## 📱 Backend Deployment (5 minutes)

### 1. Deploy to DigitalOcean
1. Go to https://cloud.digitalocean.com/apps
2. **Create App** → Connect your GitHub
3. Select repository: `linolazarous/right-tech-centreinc`
4. **Source Directory**: `backend`
5. **Branch**: `main` (or `master`)
6. **Build Command**: `npm ci --legacy-peer-deps`
7. **Run Command**: `node src/server.js`
8. **HTTP Port**: `8080`
9. Click **Next**

### 2. Add Environment Variables
Click **Edit** and add these (copy-paste friendly):

```
MONGO_URI=paste_your_mongodb_connection_string_here
DB_URI=paste_your_mongodb_connection_string_here
NODE_ENV=production
PORT=8080
JWT_SECRET=paste_first_generated_secret_here
JWT_REFRESH_SECRET=paste_second_generated_secret_here
FRONTEND_URL=https://righttechcentre.vercel.app
CLIENT_URL=https://righttechcentre.vercel.app
CORS_ORIGIN=https://righttechcentre.vercel.app
ADMIN_EMAIL=admin@righttechcentre.com
ADMIN_PASSWORD=YourSecurePassword123!
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=paste_gmail_app_password_here
NPM_CONFIG_LEGACY_PEER_DEPS=true
```

### 3. Deploy
1. Click **Create Resources**
2. Wait 5-10 minutes for deployment
3. Copy your backend URL (looks like: `https://your-app-xxxxx.ondigitalocean.app`)

✅ **Backend deployed!**

---

## 🎨 Frontend Deployment (5 minutes)

### 1. Update Frontend Config
Before deploying frontend, update the backend URL in your frontend `.env.production`:

```env
REACT_APP_BACKEND_URL=https://your-actual-backend-url.ondigitalocean.app
REACT_APP_API_BASE_URL=https://your-actual-backend-url.ondigitalocean.app
```

### 2. Deploy to Vercel
1. Go to https://vercel.com/new
2. Import your GitHub repository
3. **Root Directory**: `frontend`
4. **Framework Preset**: Create React App
5. **Build Command**: `npm run build` (auto-detected)
6. **Output Directory**: `build` (auto-detected)

### 3. Add Environment Variables
```
REACT_APP_BACKEND_URL=paste_your_digitalocean_backend_url_here
REACT_APP_API_BASE_URL=paste_your_digitalocean_backend_url_here
REACT_APP_ENVIRONMENT=production
```

### 4. Deploy
1. Click **Deploy**
2. Wait 2-3 minutes
3. Copy your frontend URL (looks like: `https://your-app.vercel.app`)

✅ **Frontend deployed!**

---

## 🔄 Update CORS (1 minute)

Now that you have your actual Vercel URL, update backend CORS:

1. Go to DigitalOcean → Your App → Settings → Environment Variables
2. Update these three variables with your actual Vercel URL:
   ```
   FRONTEND_URL=https://your-actual-vercel-url.vercel.app
   CLIENT_URL=https://your-actual-vercel-url.vercel.app
   CORS_ORIGIN=https://your-actual-vercel-url.vercel.app
   ```
3. Click **Save**
4. Redeploy backend

---

## ✅ Test Everything (2 minutes)

### 1. Test Backend
Open in browser:
```
https://your-backend-url.ondigitalocean.app/health
```
Should see: `{"success": true, "status": "healthy", ...}`

### 2. Test Frontend
Open in browser:
```
https://your-frontend-url.vercel.app
```
Should load the website with no errors.

### 3. Test Integration
1. Open frontend URL
2. Press F12 (open DevTools)
3. Go to Network tab
4. Try to register/login
5. Check if API calls are successful (status 200)

---

## 🎉 Success!

Your application is now live! 

### Your URLs
- **Frontend**: https://your-app.vercel.app
- **Backend**: https://your-app-xxxxx.ondigitalocean.app

### Optional: Add Custom Domain
**Vercel (Frontend)**:
1. Project Settings → Domains → Add Domain
2. Follow DNS configuration instructions

**DigitalOcean (Backend)**:
1. App Settings → Domains → Add Domain
2. Update DNS records as instructed

---

## 🚨 Common Issues

### "Cannot connect to database"
- ✅ Check MongoDB connection string is correct
- ✅ Ensure MongoDB allows connections from anywhere (IP: 0.0.0.0/0)
- ✅ Verify username and password in connection string

### "CORS policy blocked"
- ✅ Verify FRONTEND_URL in backend matches your actual Vercel URL
- ✅ Make sure both URLs are complete (include https://)
- ✅ Redeploy backend after changing CORS variables

### "Health check failed"
- ✅ Check backend logs in DigitalOcean dashboard
- ✅ Verify all required environment variables are set
- ✅ Ensure PORT is set to 8080

### "Network error" in frontend
- ✅ Check REACT_APP_BACKEND_URL in frontend is correct
- ✅ Test backend URL directly in browser
- ✅ Check browser console for specific error

---

## 📞 Need Help?

1. **Check logs**:
   - Backend: DigitalOcean → Your App → Runtime Logs
   - Frontend: Vercel → Your Project → Deployments → Function Logs

2. **Read detailed docs**:
   - DEPLOYMENT_GUIDE.md - Complete deployment guide
   - ENV_VARIABLES.md - All environment variables explained
   - FIXES_SUMMARY.md - What was fixed and why

3. **Contact support**:
   - Infrastructure: infra@righttechcentre.com
   - General: support@righttechcentre.com

---

## 🔐 Security Reminder

After deployment, make sure:
- [ ] JWT secrets are strong random strings
- [ ] Admin password is secure
- [ ] MongoDB connection requires authentication
- [ ] All secrets are in environment variables (not in code)
- [ ] Production uses different credentials than development

---

## 📈 Next Steps

1. **Test thoroughly** - Try all features
2. **Monitor logs** - Watch for errors in first 24 hours
3. **Setup monitoring** - Add Sentry or other error tracking
4. **Configure alerts** - Get notified of issues
5. **Backup database** - Setup automated backups
6. **Add analytics** - Google Analytics, etc.
7. **Optimize performance** - Monitor and improve

---

**Deployment Time**: ~15 minutes  
**Last Updated**: December 27, 2024  
**Status**: Production Ready ✅

🚀 **Happy Deploying!**

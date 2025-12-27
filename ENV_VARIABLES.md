# 🔑 Environment Variables Quick Reference

## Backend (.env or DigitalOcean Environment Variables)

### ⚠️ REQUIRED - Application will not start without these

```bash
# Database
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/righttechcentre
DB_URI=mongodb+srv://username:password@cluster.mongodb.net/righttechcentre

# Application
NODE_ENV=production
PORT=8080
NPM_CONFIG_LEGACY_PEER_DEPS=true

# JWT Authentication
JWT_SECRET=minimum_32_character_random_string_here
JWT_REFRESH_SECRET=another_32_character_random_string

# Frontend/CORS
FRONTEND_URL=https://righttechcentre.vercel.app
CLIENT_URL=https://righttechcentre.vercel.app
CORS_ORIGIN=https://righttechcentre.vercel.app

# Admin
ADMIN_EMAIL=admin@righttechcentre.com
ADMIN_PASSWORD=secure_password_here
```

### 📧 Email Configuration (Required for notifications)

```bash
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your-app-specific-password
```

**Gmail App Password Setup:**
1. Go to Google Account → Security
2. Enable 2-Step Verification
3. Go to App Passwords
4. Generate password for "Mail"
5. Use generated password as EMAIL_PASS

### 💳 Optional - Payment Integration

```bash
# Stripe
STRIPE_SECRET_KEY=sk_live_...
STRIPE_PUBLISHABLE_KEY=pk_live_...

# PayPal
PAYPAL_CLIENT_ID=...
PAYPAL_CLIENT_SECRET=...

# Coinbase
COINBASE_API_KEY=...
```

### 📁 Optional - File Upload (Cloudinary)

```bash
CLOUDINARY_URL=cloudinary://api_key:api_secret@cloud_name
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

### 🤖 Optional - AI Features

```bash
OPENAI_API_KEY=sk-...
OPENAI_ORG_ID=org-...
OPENAI_MODEL=gpt-4-turbo-preview
```

### 📹 Optional - Video Conferencing

```bash
ZOOM_API_KEY=...
ZOOM_API_SECRET=...
ZOOM_ACCOUNT_ID=...
```

### 🔗 Optional - Blockchain Features

```bash
WEB3_PROVIDER_URL=https://mainnet.infura.io/v3/YOUR_PROJECT_ID
```

---

## Frontend (.env or Vercel Environment Variables)

### ⚠️ REQUIRED

```bash
REACT_APP_BACKEND_URL=https://righttechcentre-kn5oq.ondigitalocean.app
REACT_APP_API_BASE_URL=https://righttechcentre-kn5oq.ondigitalocean.app
REACT_APP_ENVIRONMENT=production
```

### 💳 Optional - Payment Integration

```bash
REACT_APP_STRIPE_PUBLIC_KEY=pk_live_...
REACT_APP_PAYPAL_CLIENT_ID=...
```

### 🤖 Optional - Services

```bash
REACT_APP_RECAPTCHA_SITE_KEY=6LeIxAcTAAAAAJcZVRqyHh71UMIEGNQ_MXjiZKhI
REACT_APP_SENTRY_DSN=...
REACT_APP_GA_TRACKING_ID=...
```

---

## 🔧 How to Set Environment Variables

### DigitalOcean App Platform
1. Go to your app dashboard
2. Settings → App-Level Environment Variables
3. Click "Edit"
4. Add variables in format: `KEY=value`
5. Click "Save"
6. Redeploy the app

### Vercel
1. Go to project settings
2. Environment Variables tab
3. Add Name and Value
4. Select environments (Production, Preview, Development)
5. Click "Add"
6. Redeploy

### Local Development
1. Copy `.env.production` to `.env`
2. Update values for local testing
3. Never commit `.env` files to git

---

## 🔒 Security Best Practices

✅ **DO:**
- Use strong random strings for JWT secrets (32+ characters)
- Use environment-specific keys (test keys for dev, live keys for production)
- Rotate secrets regularly
- Use app-specific passwords for email
- Enable 2FA on all service accounts

❌ **DON'T:**
- Never commit secrets to git
- Don't share secrets in plain text
- Don't reuse secrets across environments
- Don't use simple/guessable secrets

---

## 🎯 Generate Secure Secrets

### JWT Secret (Linux/Mac)
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

### JWT Secret (Windows PowerShell)
```powershell
[Convert]::ToBase64String([System.Security.Cryptography.RandomNumberGenerator]::GetBytes(32))
```

### Online (if needed)
https://www.uuidgenerator.net/api/guid

---

## ✅ Verification Checklist

Before deploying, ensure:

**Backend:**
- [ ] MONGO_URI connects successfully
- [ ] JWT_SECRET is strong (32+ chars)
- [ ] FRONTEND_URL matches your Vercel deployment
- [ ] EMAIL credentials work (send test email)
- [ ] Admin credentials are secure

**Frontend:**
- [ ] REACT_APP_BACKEND_URL points to DigitalOcean backend
- [ ] Can fetch from backend (test in browser console)
- [ ] Stripe public key matches backend secret key environment

**Both:**
- [ ] All required variables are set
- [ ] No secrets committed to git
- [ ] Production values differ from development

---

## 📞 Quick Troubleshooting

**Error: "Cannot connect to database"**
→ Check MONGO_URI format and credentials

**Error: "CORS policy blocked"**
→ Verify FRONTEND_URL matches your actual frontend domain

**Error: "JWT malformed"**
→ Ensure JWT_SECRET is set and consistent

**Error: "Email send failed"**
→ Check EMAIL_USER and EMAIL_PASS are correct

**Frontend can't reach backend:**
→ Verify REACT_APP_BACKEND_URL is correct and backend is running

---

**Last Updated**: December 27, 2024

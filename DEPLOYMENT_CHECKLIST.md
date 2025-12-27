# ✅ Production Deployment Checklist

## Pre-Deployment Configuration

### 🗄️ Database Setup
- [ ] MongoDB Atlas cluster created OR DigitalOcean Managed MongoDB provisioned
- [ ] Database user created with read/write permissions
- [ ] IP whitelist configured (allow all: 0.0.0.0/0 or specific DigitalOcean IPs)
- [ ] Connection string tested and confirmed working
- [ ] Database name matches application configuration

### 🔐 Security Configuration
- [ ] JWT_SECRET generated (32+ characters, random)
- [ ] JWT_REFRESH_SECRET generated (different from JWT_SECRET)
- [ ] Admin password is strong and secure
- [ ] All API keys are production keys (not test/development)
- [ ] Secrets are stored in environment variables (not hardcoded)

### 📧 Email Configuration
- [ ] Email account created for application
- [ ] App-specific password generated (if using Gmail)
- [ ] SMTP settings tested
- [ ] From email address configured
- [ ] Test email sent successfully

### 💳 Payment Integration (if applicable)
- [ ] Stripe account in production mode
- [ ] Stripe secret key obtained (sk_live_...)
- [ ] Stripe public key obtained (pk_live_...)
- [ ] Stripe webhook secret configured (whsec_...)
- [ ] Payment testing completed in test mode first

### 📁 File Upload (if applicable)
- [ ] Cloudinary account created
- [ ] Cloudinary API credentials obtained
- [ ] Upload limits configured
- [ ] File types restrictions set

---

## Backend Deployment (DigitalOcean)

### Configuration
- [ ] GitHub repository connected
- [ ] Branch selected (main/master)
- [ ] Source directory set to `backend`
- [ ] Build command: `npm ci --legacy-peer-deps`
- [ ] Run command: `node src/server.js`
- [ ] HTTP Port: `8080`

### Environment Variables Set
- [ ] MONGO_URI / DB_URI
- [ ] NODE_ENV=production
- [ ] PORT=8080
- [ ] JWT_SECRET
- [ ] JWT_REFRESH_SECRET
- [ ] FRONTEND_URL
- [ ] CLIENT_URL
- [ ] CORS_ORIGIN
- [ ] ADMIN_EMAIL
- [ ] ADMIN_PASSWORD
- [ ] EMAIL_USER
- [ ] EMAIL_PASS
- [ ] EMAIL_HOST
- [ ] EMAIL_PORT
- [ ] NPM_CONFIG_LEGACY_PEER_DEPS=true
- [ ] STRIPE_SECRET_KEY (if using payments)
- [ ] CLOUDINARY_URL (if using file uploads)
- [ ] Other optional variables as needed

### Health Check
- [ ] Health check path configured: `/health`
- [ ] Initial delay: 10 seconds
- [ ] Period: 30 seconds
- [ ] Timeout: 5 seconds
- [ ] Failure threshold: 3

### Deployment Settings
- [ ] Auto-deploy enabled
- [ ] Instance count: 1 or 2
- [ ] Instance size: basic-xs or higher
- [ ] Region: nyc1 or closest to users

---

## Frontend Deployment (Vercel)

### Configuration
- [ ] GitHub repository connected
- [ ] Root directory set to `frontend`
- [ ] Framework preset: Create React App
- [ ] Build command: `npm run build` or `yarn build`
- [ ] Output directory: `build`

### Environment Variables Set
- [ ] REACT_APP_BACKEND_URL (DigitalOcean backend URL)
- [ ] REACT_APP_API_BASE_URL (same as above)
- [ ] REACT_APP_ENVIRONMENT=production
- [ ] REACT_APP_STRIPE_PUBLIC_KEY (if using payments)
- [ ] REACT_APP_RECAPTCHA_SITE_KEY (if using reCAPTCHA)
- [ ] Other optional variables as needed

### Deployment Settings
- [ ] Production branch configured
- [ ] Preview deployments enabled
- [ ] Custom domain configured (if applicable)

---

## Post-Deployment Testing

### Backend Tests
- [ ] Health endpoint accessible: `https://your-backend.ondigitalocean.app/health`
- [ ] Root endpoint returns API info: `https://your-backend.ondigitalocean.app/`
- [ ] Database connection successful (check logs)
- [ ] No startup errors in logs
- [ ] CORS headers present in responses

### Frontend Tests
- [ ] Application loads without errors
- [ ] No console errors in browser DevTools
- [ ] API calls reaching backend (check Network tab)
- [ ] Authentication works (login/register)
- [ ] All pages load correctly
- [ ] Images and assets load properly

### Integration Tests
- [ ] Frontend → Backend communication working
- [ ] User registration creates database entry
- [ ] Login returns JWT token
- [ ] Protected routes require authentication
- [ ] File uploads work (if applicable)
- [ ] Payment processing works (if applicable)
- [ ] Email notifications send correctly

---

## CORS Verification

### Check CORS Headers
```bash
curl -H "Origin: https://your-frontend.vercel.app" \
     -H "Access-Control-Request-Method: POST" \
     -X OPTIONS \
     https://your-backend.ondigitalocean.app/api/auth/login
```

Expected headers in response:
- [ ] Access-Control-Allow-Origin: https://your-frontend.vercel.app
- [ ] Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS
- [ ] Access-Control-Allow-Headers: Content-Type, Authorization

---

## Monitoring & Alerts

### DigitalOcean
- [ ] Alerts configured for deployment failures
- [ ] Alerts configured for CPU utilization
- [ ] Alerts configured for memory utilization
- [ ] Logging level appropriate for production

### Error Tracking
- [ ] Sentry configured (if using)
- [ ] Error notifications enabled
- [ ] Source maps uploaded

### Analytics
- [ ] Google Analytics configured (if using)
- [ ] User tracking enabled
- [ ] Conversion goals set

---

## Security Hardening

### Application Security
- [ ] Rate limiting enabled
- [ ] Helmet.js security headers configured
- [ ] CORS properly restricted to frontend domain
- [ ] Input validation on all endpoints
- [ ] SQL/NoSQL injection protection
- [ ] XSS protection enabled

### Infrastructure Security
- [ ] HTTPS enforced on both frontend and backend
- [ ] Database requires authentication
- [ ] Database network access restricted
- [ ] No secrets in git repository
- [ ] Environment variables use secure storage

---

## Performance Optimization

### Backend
- [ ] Database indexes created for common queries
- [ ] Response compression enabled
- [ ] Caching implemented where appropriate
- [ ] Connection pooling configured

### Frontend
- [ ] Build optimized for production
- [ ] Code splitting implemented
- [ ] Images optimized
- [ ] Lazy loading for routes
- [ ] Service worker for offline functionality (if needed)

---

## Documentation

- [ ] API documentation updated
- [ ] Deployment guide created
- [ ] Environment variables documented
- [ ] Troubleshooting guide available
- [ ] README.md updated with production URLs
- [ ] Runbook created for common operations

---

## Backup & Recovery

### Database
- [ ] Automated backups enabled
- [ ] Backup retention policy set
- [ ] Backup restoration tested
- [ ] Point-in-time recovery available

### Application
- [ ] Code in version control (GitHub)
- [ ] Tagged release created
- [ ] Rollback procedure documented
- [ ] Previous deployments accessible

---

## Compliance & Legal

- [ ] Privacy policy updated
- [ ] Terms of service updated
- [ ] Cookie consent implemented (if in EU)
- [ ] GDPR compliance checked (if applicable)
- [ ] Data retention policies documented
- [ ] User data export functionality available

---

## Final Verification

### Production URLs
- **Backend**: https://righttechcentre-kn5oq.ondigitalocean.app
- **Frontend**: https://righttechcentre.vercel.app

### Quick Tests
```bash
# Backend health
curl https://righttechcentre-kn5oq.ondigitalocean.app/health

# Frontend loads
curl -I https://righttechcentre.vercel.app

# API accessible from frontend origin
curl -H "Origin: https://righttechcentre.vercel.app" \
     https://righttechcentre-kn5oq.ondigitalocean.app/
```

### All Clear?
- [ ] Backend responding to requests
- [ ] Frontend loading and functional
- [ ] Database connected and queries working
- [ ] Authentication flow complete
- [ ] No critical errors in logs
- [ ] Performance acceptable
- [ ] Security measures in place

---

## 🎉 Ready for Production!

Once all items are checked:
1. Announce deployment to team
2. Monitor closely for first 24-48 hours
3. Be ready to rollback if critical issues arise
4. Collect user feedback
5. Iterate and improve

---

## 📞 Support Contacts

- **Infrastructure Team**: infra@righttechcentre.com
- **Development Team**: dev@righttechcentre.com
- **Support Team**: support@righttechcentre.com

---

**Deployment Date**: _______________  
**Deployed By**: _______________  
**Version**: 2.0  
**Status**: [ ] Ready [ ] In Progress [ ] Complete ✅

<p align="center">
  <img src="logo.webp" alt="Right Tech Centre" width="200">
</p>

<h1 align="center">Right Tech Centre</h1>
<h3 align="center">AI-Powered Tech Education Platform</h3>
<p align="center">Production-Ready Deployment - DigitalOcean & Vercel</p>

---

## 🚀 Quick Deploy (15 Minutes)

**Ready to deploy?** Start here: **[QUICK_START.md](QUICK_START.md)**

For detailed instructions: **[DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md)**

---

## 📋 What's Included

### Platform Features
- 🎓 **Comprehensive Course Management** - Create, manage, and deliver courses
- 🎮 **Gamification** - Badges, leaderboards, and achievements
- 🤖 **AI-Powered Learning** - Virtual tutors and content generation
- 🥽 **VR/AR Learning** - Immersive educational experiences
- 💼 **Career Services** - Job matching, resume builder, interview prep
- 🔐 **Blockchain Certificates** - Verifiable credentials
- 💳 **Payment Integration** - Stripe and PayPal support
- 📹 **Video Conferencing** - Zoom integration for live classes
- 🌍 **Internationalization** - Multi-language support
- 📊 **Analytics Dashboard** - Track student progress and engagement

### Technical Stack
- **Backend**: Node.js, Express.js, MongoDB, Mongoose
- **Frontend**: React, Tailwind CSS, i18next
- **Infrastructure**: DigitalOcean App Platform, Vercel
- **Database**: MongoDB Atlas or DigitalOcean Managed MongoDB
- **Payments**: Stripe, PayPal, Coinbase Commerce
- **File Storage**: Cloudinary
- **AI**: OpenAI GPT integration
- **Blockchain**: Web3, Ethereum

---

## 📚 Documentation

### Quick Links
| Document | Description |
|----------|-------------|
| **[QUICK_START.md](QUICK_START.md)** | Deploy in 15 minutes - fastest path to production |
| **[DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md)** | Complete deployment guide with troubleshooting |
| **[DEPLOYMENT_CHECKLIST.md](DEPLOYMENT_CHECKLIST.md)** | Interactive checklist for deployment tasks |
| **[ENV_VARIABLES.md](ENV_VARIABLES.md)** | All environment variables explained |
| **[FIXES_SUMMARY.md](FIXES_SUMMARY.md)** | Configuration fixes applied for production |

---

## ✅ Production Ready Status

### Configuration Fixed ✅
- ✅ Database configuration (MongoDB)
- ✅ Frontend environment variables
- ✅ Backend environment variables
- ✅ Health check endpoints
- ✅ CORS configuration
- ✅ Build scripts
- ✅ SSL/TLS settings

### Deployment Ready ✅
- ✅ DigitalOcean App Platform configuration
- ✅ Vercel deployment configuration
- ✅ Environment variables documented
- ✅ Deployment guides created
- ✅ Troubleshooting documentation

### Documentation Complete ✅
- ✅ Quick start guide
- ✅ Detailed deployment guide
- ✅ Environment variables reference
- ✅ Deployment checklist
- ✅ Configuration fixes summary

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Users (Browsers)                      │
└─────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────┐
│              Frontend (React on Vercel)                  │
│  • React 18                                              │
│  • Tailwind CSS                                          │
│  • i18next (Multi-language)                              │
│  • React Router                                          │
└─────────────────────────────────────────────────────────┘
                            │
                            ▼ HTTPS
┌─────────────────────────────────────────────────────────┐
│     Backend (Node.js on DigitalOcean App Platform)      │
│  • Express.js API                                        │
│  • JWT Authentication                                    │
│  • Rate Limiting & Security                              │
│  • File Upload (Cloudinary)                              │
└─────────────────────────────────────────────────────────┘
                            │
                   ┌────────┴────────┐
                   ▼                 ▼
        ┌──────────────────┐  ┌──────────────┐
        │ MongoDB Atlas    │  │  External    │
        │ or DO Managed    │  │  Services    │
        │   Database       │  │  • Stripe    │
        └──────────────────┘  │  • Cloudinary│
                              │  • OpenAI    │
                              │  • Zoom      │
                              └──────────────┘
```

---

## 🔧 Local Development

### Prerequisites
- Node.js >= 18.0.0
- MongoDB (local or Atlas)
- npm or yarn

### Setup

1. **Clone repository**
   ```bash
   git clone https://github.com/linolazarous/right-tech-centreinc.git
   cd righttechcentre
   ```

2. **Setup Backend**
   ```bash
   cd backend
   npm install --legacy-peer-deps
   cp .env.production .env
   # Edit .env with your local MongoDB and other credentials
   npm run dev
   ```

3. **Setup Frontend** (in new terminal)
   ```bash
   cd frontend
   npm install
   cp .env.production .env
   # Edit .env to point to local backend (http://localhost:8080)
   npm start
   ```

4. **Access locally**
   - Frontend: http://localhost:3000
   - Backend: http://localhost:8080

---

## 🌐 Production URLs

### Current Deployment
- **Backend API**: https://righttechcentre-kn5oq.ondigitalocean.app
- **Frontend**: https://righttechcentre.vercel.app

### API Endpoints
- Health Check: `GET /health`
- API Root: `GET /`
- Auth: `POST /api/auth/login`, `POST /api/auth/register`
- Courses: `GET /api/courses`
- Users: `GET /api/users`
- [See full API docs for complete endpoint list]

---

## 🔐 Environment Variables

### Backend (Required)
```bash
MONGO_URI=mongodb+srv://...
JWT_SECRET=your_secret_here
FRONTEND_URL=https://your-frontend.vercel.app
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=secure_password
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your_app_password
```

### Frontend (Required)
```bash
REACT_APP_BACKEND_URL=https://your-backend.ondigitalocean.app
REACT_APP_API_BASE_URL=https://your-backend.ondigitalocean.app
```

**See [ENV_VARIABLES.md](ENV_VARIABLES.md) for complete list**

---

## 🧪 Testing

### Backend Testing
```bash
cd backend
npm test
```

### Frontend Testing
```bash
cd frontend
npm test
```

### Manual Testing
1. Test health endpoint: `curl https://your-backend.ondigitalocean.app/health`
2. Test frontend loads: Open browser to frontend URL
3. Test authentication: Try login/register
4. Check browser console for errors

---

## 📊 Monitoring

### DigitalOcean Backend
- View logs: App Dashboard → Runtime Logs
- Monitor metrics: App Dashboard → Insights
- Configure alerts: App Dashboard → Alerts

### Vercel Frontend
- View logs: Project → Deployments → Function Logs
- Analytics: Project → Analytics
- Performance: Project → Speed Insights

---

## 🛠️ Troubleshooting

### Common Issues

**Backend won't start**
- Check MongoDB connection string
- Verify all required environment variables are set
- Check logs in DigitalOcean dashboard

**Frontend can't reach backend**
- Verify REACT_APP_BACKEND_URL is correct
- Check CORS configuration in backend
- Test backend URL directly in browser

**CORS errors**
- Ensure FRONTEND_URL in backend matches your actual frontend URL
- Check origin in CORS error message
- Redeploy backend after changing CORS settings

**See [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md) for detailed troubleshooting**

---

## 🤝 Contributing

1. Fork the repository
2. Create feature branch: `git checkout -b feature/amazing-feature`
3. Commit changes: `git commit -m 'Add amazing feature'`
4. Push to branch: `git push origin feature/amazing-feature`
5. Open Pull Request

---

## 📄 License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file for details.

---

## 👥 Team

**Right Tech Centre**  
*Empowering the next generation of technology leaders*

- **Infrastructure Team**: infra@righttechcentre.com
- **Development Team**: dev@righttechcentre.com
- **Support Team**: support@righttechcentre.com

---

## 🌟 Features Roadmap

- [ ] Mobile app (React Native)
- [ ] Advanced AI tutoring
- [ ] More VR/AR experiences
- [ ] Expanded blockchain features
- [ ] Enterprise SSO integration
- [ ] Advanced analytics dashboard
- [ ] Content marketplace

---

## 📞 Support

Need help? We're here for you:

1. **Documentation**: Check our comprehensive guides
2. **GitHub Issues**: Report bugs and request features
3. **Email Support**: support@righttechcentre.com
4. **Community**: Join our Discord/Slack (coming soon)

---

## 🎉 Acknowledgments

- MongoDB Atlas for database hosting
- DigitalOcean for backend infrastructure
- Vercel for frontend hosting
- All open source contributors
- Our amazing community of learners and educators

---

<p align="center">
  <strong>Built with ❤️ by Right Tech Centre</strong><br>
  <sub>Last Updated: December 27, 2024 | Version 2.0 | Status: Production Ready ✅</sub>
</p>

<p align="center">
  <a href="QUICK_START.md">Quick Start</a> •
  <a href="DEPLOYMENT_GUIDE.md">Deployment Guide</a> •
  <a href="ENV_VARIABLES.md">Environment Variables</a> •
  <a href="https://righttechcentre.vercel.app">Live Demo</a>
</p>
# righttechcentre
# righttechcentre

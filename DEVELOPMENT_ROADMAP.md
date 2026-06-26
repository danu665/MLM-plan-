# 🗺️ Development Roadmap

**Course Referral Platform - MLM Website**

**Project Status:** Just Started 🚀

---

## 📅 Timeline Overview

- **Total Duration:** 4-5 Weeks
- **Start Date:** June 26, 2026
- **Target Launch:** Early July 2026

---

## 🔄 Development Phases

### Phase 1: Foundation & Authentication (Week 1-2)

**Objective:** Core infrastructure and user onboarding

#### Backend Tasks:
- [ ] Database schema design (User, Referral, Wallet, etc.)
- [ ] Express server setup & middleware
- [ ] MongoDB connection & models
- [ ] User registration endpoint
- [ ] OTP generation & verification
- [ ] JWT authentication
- [ ] Login endpoint
- [ ] Profile management endpoints

#### Frontend Tasks:
- [ ] React project setup
- [ ] Routing structure
- [ ] Registration page UI
- [ ] OTP verification page
- [ ] Login page
- [ ] Protected route middleware
- [ ] API integration services
- [ ] Basic styling & responsive design

#### Deliverables:
- ✅ User can register with mobile & OTP
- ✅ User can login
- ✅ JWT tokens working
- ✅ Basic dashboard accessible

---

### Phase 2: Course & Wallet System (Week 2-3)

**Objective:** Course purchase and wallet management

#### Backend Tasks:
- [ ] Course model & endpoints
- [ ] Razorpay payment integration
- [ ] Payment webhook handling
- [ ] Wallet model & schema
- [ ] Wallet balance calculation
- [ ] Transaction history tracking
- [ ] Commission structure logic
- [ ] KYC document upload endpoints

#### Frontend Tasks:
- [ ] Course listing page
- [ ] Course purchase flow
- [ ] Razorpay payment modal
- [ ] Payment success/failure pages
- [ ] Wallet dashboard
- [ ] Balance display
- [ ] Transaction history
- [ ] KYC upload form

#### Deliverables:
- ✅ User can purchase ₹899 course
- ✅ Payment processing working
- ✅ Wallet balance updates
- ✅ KYC documents can be uploaded

---

### Phase 3: Referral Engine (Week 3-4)

**Objective:** Core MLM functionality

#### Backend Tasks:
- [ ] Referral code generation
- [ ] Referral link tracking
- [ ] Commission calculation (10-level)
- [ ] Referral tree structure
- [ ] Team hierarchy endpoints
- [ ] Rank calculation logic
- [ ] Rank bonus distribution
- [ ] Income aggregation algorithm

#### Frontend Tasks:
- [ ] Referral code display & copy
- [ ] Unique referral link
- [ ] Team tree visualization
- [ ] Level-wise team breakdown
- [ ] Statistics page
- [ ] Rank progress display
- [ ] Income breakdown
- [ ] Achievement badges

#### Deliverables:
- ✅ Referral code works
- ✅ Commission calculation correct (10 levels)
- ✅ Team tree visible
- ✅ Rank system working

---

### Phase 4: Withdrawal & Admin Panel (Week 4-5)

**Objective:** Financial management and platform control

#### Backend Tasks:
- [ ] Withdrawal request model
- [ ] Eligibility validation logic
- [ ] KYC verification logic
- [ ] Direct referral requirement check
- [ ] Renewal fee calculation
- [ ] Withdrawal fee deduction
- [ ] Admin approval workflow
- [ ] Payment processing for withdrawal
- [ ] Admin dashboard endpoints
- [ ] Admin settings (no-code)
- [ ] User management endpoints

#### Frontend Tasks:
- [ ] Withdrawal request form
- [ ] Withdrawal eligibility checker
- [ ] Withdrawal history
- [ ] Admin login
- [ ] Admin dashboard
- [ ] User management interface
- [ ] KYC approval interface
- [ ] Withdrawal approval interface
- [ ] Settings management interface
- [ ] Reports & analytics

#### Deliverables:
- ✅ Withdrawal requests working
- ✅ KYC verification flow complete
- ✅ Admin panel functional
- ✅ Dynamic settings editable
- ✅ All financial rules enforced

---

### Phase 5: Polish & Launch (Week 5)

**Objective:** Testing, optimization, and deployment

#### Testing:
- [ ] Unit tests for commission calculation
- [ ] Integration tests for payment flow
- [ ] End-to-end user journey testing
- [ ] Admin workflow testing
- [ ] Security testing
- [ ] Load testing

#### Optimization:
- [ ] Database query optimization
- [ ] Frontend performance optimization
- [ ] API response time optimization
- [ ] Caching strategies

#### Deployment:
- [ ] Backend deployment (AWS/DigitalOcean)
- [ ] Frontend deployment (Vercel/Netlify)
- [ ] Database backup setup
- [ ] Monitoring & logging setup
- [ ] SSL certificate configuration

#### Documentation:
- [ ] User guides
- [ ] Admin guides
- [ ] API documentation
- [ ] Deployment documentation

#### Deliverables:
- ✅ Production-ready application
- ✅ All features tested
- ✅ Live on web

---

## 📊 Feature Breakdown

### Week 1-2: Authentication & Foundation
```
✅ Mobile OTP Login
✅ User Registration
✅ JWT Authentication
✅ Profile Management
✅ Basic Dashboard
```

### Week 2-3: Commerce & Wallet
```
✅ Course Listing
✅ Razorpay Integration
✅ Payment Processing
✅ Wallet System
✅ KYC Upload
✅ Transaction History
```

### Week 3-4: Referral & Gamification
```
✅ Referral Code Generation
✅ 10-Level Commission Calculation
✅ Team Tree Display
✅ Rank System
✅ Leaderboards
✅ Statistics Dashboard
✅ Notifications System
```

### Week 4-5: Withdrawal & Admin
```
✅ Withdrawal Requests
✅ Eligibility Validation
✅ Renewal Fee System
✅ Admin Panel
✅ Dynamic Settings
✅ Reports & Analytics
✅ User Management
```

---

## 🎯 Milestones

| Milestone | Target Date | Status |
|-----------|------------|--------|
| Phase 1 Complete | June 30 | ⏳ Pending |
| Phase 2 Complete | July 3 | ⏳ Pending |
| Phase 3 Complete | July 6 | ⏳ Pending |
| Phase 4 Complete | July 9 | ⏳ Pending |
| Testing & Launch | July 10 | ⏳ Pending |
| **Live Deployment** | **July 10** | ⏳ Pending |

---

## 🔧 Technical Checklist

### Backend Setup
- [ ] Express server configured
- [ ] MongoDB connected
- [ ] Environment variables set
- [ ] CORS enabled
- [ ] Helmet security headers
- [ ] Rate limiting
- [ ] Error handling middleware
- [ ] Logging system

### Frontend Setup
- [ ] React app created
- [ ] React Router configured
- [ ] Axios interceptors
- [ ] Error boundaries
- [ ] Global state management (Context/Redux)
- [ ] Responsive CSS
- [ ] Dark mode support (optional)

### Integration
- [ ] Razorpay API keys configured
- [ ] Email service setup
- [ ] SMS service setup (optional)
- [ ] File upload service
- [ ] Image optimization

---

## 🚀 Deployment Checklist

### Pre-Deployment
- [ ] All tests passing
- [ ] No console errors/warnings
- [ ] Environment variables verified
- [ ] Database backup
- [ ] Security audit completed
- [ ] Performance optimized

### Deployment
- [ ] Backend deployed
- [ ] Frontend deployed
- [ ] SSL certificates installed
- [ ] Domain configured
- [ ] CDN setup (optional)
- [ ] Monitoring enabled

### Post-Deployment
- [ ] Smoke tests passed
- [ ] User testing initiated
- [ ] Analytics enabled
- [ ] Support ready
- [ ] Documentation published

---

## 📝 Notes

- Keep features focused and avoid scope creep
- Test each feature before moving to next phase
- Regular commits to GitHub
- Code reviews before merge
- Maintain development and production branches

---

## 🔗 Related Documents

- [Business Plan](docs/BUSINESS_PLAN.md)
- [Setup Guide](docs/SETUP.md)
- [API Documentation](docs/API_DOCS.md)

---

**Last Updated:** June 26, 2026  
**Next Review:** After Phase 1 Completion


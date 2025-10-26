# 🚀 Deployment Checklist

Complete checklist for deploying the Fraud Detection System to production.

## 📋 Pre-Deployment

### Environment Setup

- [ ] **Production Database** (Supabase/AWS RDS/Google Cloud SQL)
  - [ ] Database created
  - [ ] Connection string obtained
  - [ ] Firewall rules configured
  - [ ] Backup strategy configured
  - [ ] Monitoring enabled

- [ ] **Backend Hosting** (Render/Railway/Cloud Run)
  - [ ] Account created
  - [ ] Project/service created
  - [ ] Region selected
  - [ ] Resource limits configured

- [ ] **Frontend Hosting** (Vercel/Netlify)
  - [ ] Account created
  - [ ] Project connected to GitHub
  - [ ] Build settings configured
  - [ ] Custom domain ready (optional)

- [ ] **Domain & SSL**
  - [ ] Domain purchased (if using custom domain)
  - [ ] DNS configured
  - [ ] SSL certificate ready (usually automatic)

### Security Configuration

- [ ] **Secrets & Environment Variables**
  - [ ] Strong JWT secret generated (256-bit minimum)
  - [ ] Database credentials secured
  - [ ] API keys for third-party services (if any)
  - [ ] CORS origins configured for production domain
  - [ ] All secrets stored in platform secret manager

- [ ] **Authentication**
  - [ ] Default admin password changed
  - [ ] User roles configured
  - [ ] Password policies reviewed

- [ ] **Access Control**
  - [ ] Database access restricted to backend only
  - [ ] Admin endpoints protected
  - [ ] Rate limiting configured

### Code Preparation

- [ ] **Backend**
  - [ ] All tests passing (`./mvnw test`)
  - [ ] No debug/console statements
  - [ ] Logging configured for production
  - [ ] Error handling reviewed
  - [ ] Dependencies updated
  - [ ] Security vulnerabilities checked

- [ ] **Frontend**
  - [ ] All tests passing (`npm test`)
  - [ ] Production build successful (`npm run build`)
  - [ ] No console.log statements
  - [ ] Environment variables configured
  - [ ] Dependencies updated
  - [ ] Bundle size optimized

- [ ] **Database**
  - [ ] Migrations tested
  - [ ] Seed data reviewed (remove test data if needed)
  - [ ] Indexes verified
  - [ ] Backup/restore tested

## 🔧 Deployment Steps

### 1. Database Deployment

#### Supabase
```bash
# 1. Create project on Supabase
# 2. Copy connection string
# 3. Run migrations

cd backend
./mvnw flyway:migrate \
  -Dflyway.url=jdbc:postgresql://db.xxx.supabase.co:5432/postgres \
  -Dflyway.user=postgres \
  -Dflyway.password=your_password
```

#### Self-Hosted PostgreSQL
```bash
# 1. Install PostgreSQL
# 2. Create database
createdb fraud_detection_prod

# 3. Run migrations
cd backend
./mvnw flyway:migrate
```

**Verification:**
- [ ] All tables created
- [ ] Indexes created
- [ ] Functions and triggers working
- [ ] Sample data loaded (if desired)

### 2. Backend Deployment

#### Render
```bash
# 1. Connect GitHub repository
# 2. Create new Web Service
# 3. Configure:
#    - Build Command: ./mvnw clean package -DskipTests
#    - Start Command: java -jar target/*.jar
#    - Environment: Java 17

# 4. Set environment variables:
DB_URL=jdbc:postgresql://...
DB_USER=postgres
DB_PASS=your_password
JWT_SECRET=your_long_secret_key
CORS_ORIGINS=https://your-frontend-domain.com
SPRING_PROFILES_ACTIVE=prod

# 5. Deploy
```

#### Railway
```bash
# 1. Install Railway CLI
npm install -g @railway/cli

# 2. Login
railway login

# 3. Initialize project
cd backend
railway init

# 4. Set environment variables
railway variables set DB_URL=jdbc:postgresql://...
railway variables set JWT_SECRET=your_secret

# 5. Deploy
railway up
```

#### Docker (Self-Hosted)
```bash
# 1. Build image
cd backend
docker build -t fraud-detection-backend .

# 2. Run container
docker run -d \
  -p 8080:8080 \
  -e DB_URL=jdbc:postgresql://... \
  -e DB_USER=postgres \
  -e DB_PASS=your_password \
  -e JWT_SECRET=your_secret \
  --name fraud-backend \
  fraud-detection-backend
```

**Verification:**
- [ ] Health check passing: `curl https://your-backend.com/actuator/health`
- [ ] API responding: `curl https://your-backend.com/api/transactions`
- [ ] WebSocket connecting
- [ ] Logs showing no errors

### 3. Frontend Deployment

#### Vercel
```bash
# 1. Install Vercel CLI
npm install -g vercel

# 2. Login
vercel login

# 3. Deploy
cd frontend
vercel --prod

# 4. Set environment variables in Vercel dashboard:
VITE_API_URL=https://your-backend.com
VITE_WS_URL=wss://your-backend.com/ws
```

#### Netlify
```bash
# 1. Install Netlify CLI
npm install -g netlify-cli

# 2. Login
netlify login

# 3. Initialize
cd frontend
netlify init

# 4. Deploy
netlify deploy --prod

# 5. Set environment variables in Netlify dashboard
```

#### Docker (Self-Hosted)
```bash
# 1. Build image
cd frontend
docker build -t fraud-detection-frontend .

# 2. Run container
docker run -d \
  -p 80:80 \
  --name fraud-frontend \
  fraud-detection-frontend
```

**Verification:**
- [ ] Site loads: `https://your-frontend.com`
- [ ] Can login
- [ ] Dashboard displays
- [ ] API calls working
- [ ] WebSocket connected
- [ ] No console errors

## ✅ Post-Deployment

### Smoke Testing

- [ ] **Authentication**
  - [ ] Can login with admin credentials
  - [ ] JWT token generated
  - [ ] Protected routes working
  - [ ] Logout working

- [ ] **Transaction Management**
  - [ ] Can create new transaction
  - [ ] Transaction appears in list
  - [ ] Can view transaction details
  - [ ] Retry/reset working
  - [ ] Pagination working

- [ ] **Fraud Detection**
  - [ ] Rules evaluating correctly
  - [ ] Risk scores calculating
  - [ ] Thresholds applying
  - [ ] Audit trail recording

- [ ] **Alerts**
  - [ ] Alerts generating for flagged transactions
  - [ ] Real-time WebSocket alerts appearing
  - [ ] Alert list displaying
  - [ ] Can mark alerts as read

- [ ] **Dashboard**
  - [ ] KPIs displaying correctly
  - [ ] Charts rendering
  - [ ] Data updating
  - [ ] No errors in console

- [ ] **Rules Management**
  - [ ] Can view rules
  - [ ] Can toggle rule status
  - [ ] Can create new rule (if admin)
  - [ ] Rule changes applying

### Performance Testing

- [ ] **Load Testing**
  ```bash
  # Use Apache Bench or similar
  ab -n 1000 -c 10 https://your-backend.com/api/transactions
  ```
  - [ ] Response time < 200ms
  - [ ] No errors under load
  - [ ] Database connections stable

- [ ] **Frontend Performance**
  - [ ] Lighthouse score > 90
  - [ ] First Contentful Paint < 1.5s
  - [ ] Time to Interactive < 3s
  - [ ] No memory leaks

### Security Verification

- [ ] **SSL/TLS**
  - [ ] HTTPS enforced
  - [ ] Valid SSL certificate
  - [ ] No mixed content warnings
  - [ ] Security headers present

- [ ] **Authentication**
  - [ ] Cannot access protected routes without token
  - [ ] Token expiration working
  - [ ] Invalid tokens rejected

- [ ] **API Security**
  - [ ] CORS configured correctly
  - [ ] Rate limiting active
  - [ ] SQL injection tests passed
  - [ ] XSS protection verified

- [ ] **Data Protection**
  - [ ] Passwords hashed
  - [ ] Sensitive data not exposed in logs
  - [ ] Database access restricted

### Monitoring Setup

- [ ] **Application Monitoring**
  - [ ] Error tracking configured (Sentry/Rollbar)
  - [ ] Performance monitoring enabled
  - [ ] Uptime monitoring (UptimeRobot/Pingdom)
  - [ ] Log aggregation (LogDNA/Papertrail)

- [ ] **Database Monitoring**
  - [ ] Query performance tracking
  - [ ] Connection pool monitoring
  - [ ] Disk space alerts
  - [ ] Backup verification

- [ ] **Alerts Configured**
  - [ ] Error rate threshold alerts
  - [ ] Response time alerts
  - [ ] Disk space alerts
  - [ ] Database connection alerts
  - [ ] SSL expiration alerts

### Documentation

- [ ] **Update Documentation**
  - [ ] Production URLs documented
  - [ ] Environment variables documented
  - [ ] Deployment process documented
  - [ ] Rollback procedure documented

- [ ] **Team Training**
  - [ ] Admin users trained
  - [ ] Support team briefed
  - [ ] Incident response plan shared

### Backup & Recovery

- [ ] **Backup Strategy**
  - [ ] Database backups scheduled (daily)
  - [ ] Backup retention policy set
  - [ ] Backup restoration tested
  - [ ] Configuration backups stored

- [ ] **Disaster Recovery**
  - [ ] Recovery time objective (RTO) defined
  - [ ] Recovery point objective (RPO) defined
  - [ ] Failover plan documented
  - [ ] Recovery tested

## 🔄 Rollback Plan

If issues occur:

1. **Immediate Actions**
   ```bash
   # Revert to previous deployment
   # Render/Railway: Use dashboard to rollback
   # Vercel: vercel rollback
   # Docker: docker stop && docker start previous_version
   ```

2. **Database Rollback**
   ```bash
   # If migrations need rollback
   ./mvnw flyway:undo
   # Or restore from backup
   ```

3. **Communication**
   - [ ] Notify users of issue
   - [ ] Update status page
   - [ ] Document incident

## 📊 Success Criteria

Deployment is successful when:

- [ ] All smoke tests passing
- [ ] No critical errors in logs
- [ ] Performance metrics within targets
- [ ] Security scans passed
- [ ] Monitoring alerts configured
- [ ] Team trained and ready
- [ ] Documentation updated
- [ ] Backup verified

## 📞 Support Contacts

- **DevOps Lead**: devops@fraud-detection.com
- **Security Team**: security@fraud-detection.com
- **On-Call**: oncall@fraud-detection.com

## 📝 Deployment Log

| Date | Version | Deployed By | Status | Notes |
|------|---------|-------------|--------|-------|
| 2025-10-22 | 1.0.0 | [Name] | ✅ Success | Initial production deployment |

---

## 🎉 Post-Deployment Celebration

Once everything is verified:

- [ ] Announce launch to team
- [ ] Update status page to "Operational"
- [ ] Monitor for first 24 hours
- [ ] Gather initial user feedback
- [ ] Plan next iteration

---

**Remember**: Always test in staging before production! 🚀

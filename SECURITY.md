# Security Policy

## 🔒 Supported Versions

Currently supported versions with security updates:

| Version | Supported          |
| ------- | ------------------ |
| 1.0.x   | :white_check_mark: |

## 🛡️ Security Features

### Authentication & Authorization
- JWT-based authentication
- BCrypt password hashing (cost factor 10)
- Role-based access control (RBAC)
- Secure session management

### Data Protection
- Parameterized SQL queries (SQL injection prevention)
- Input validation on client and server
- XSS protection headers
- CSRF protection
- CORS configuration

### Network Security
- HTTPS enforcement in production
- Secure WebSocket connections (WSS)
- Rate limiting support
- Request size limits

### Application Security
- Environment variable secrets
- No hardcoded credentials
- Secure password policies
- Audit logging

## 🚨 Reporting a Vulnerability

**Please DO NOT report security vulnerabilities through public GitHub issues.**

Instead, please report them via email to: **security@fraud-detection.com**

Include the following information:
- Type of vulnerability
- Full paths of source file(s) related to the vulnerability
- Location of the affected source code (tag/branch/commit or direct URL)
- Step-by-step instructions to reproduce the issue
- Proof-of-concept or exploit code (if possible)
- Impact of the vulnerability

### Response Timeline

- **Initial Response**: Within 48 hours
- **Status Update**: Within 7 days
- **Fix Timeline**: Depends on severity
  - Critical: 1-3 days
  - High: 3-7 days
  - Medium: 7-14 days
  - Low: 14-30 days

## 🔐 Security Best Practices

### For Developers

1. **Never commit secrets**
   ```bash
   # Use .env files (already in .gitignore)
   # Never commit API keys, passwords, or tokens
   ```

2. **Keep dependencies updated**
   ```bash
   # Backend
   ./mvnw versions:display-dependency-updates
   
   # Frontend
   npm audit
   npm update
   ```

3. **Use parameterized queries**
   ```java
   // ✅ Good
   @Query("SELECT t FROM Transaction t WHERE t.userId = :userId")
   List<Transaction> findByUserId(@Param("userId") String userId);
   
   // ❌ Bad - SQL injection risk
   // String query = "SELECT * FROM transactions WHERE user_id = '" + userId + "'";
   ```

4. **Validate all inputs**
   ```java
   @NotBlank(message = "User ID is required")
   @Size(max = 128)
   private String userId;
   ```

5. **Use HTTPS in production**
   ```yaml
   server:
     ssl:
       enabled: true
       key-store: classpath:keystore.p12
       key-store-password: ${SSL_PASSWORD}
   ```

### For Deployers

1. **Change default credentials**
   ```bash
   # Never use default admin password in production
   # Update in database after first login
   ```

2. **Use strong JWT secret**
   ```bash
   # Generate a secure secret (256-bit minimum)
   openssl rand -base64 64
   ```

3. **Configure CORS properly**
   ```yaml
   app:
     cors:
       allowed-origins: https://your-production-domain.com
   ```

4. **Enable rate limiting**
   ```yaml
   app:
     fraud-detection:
       rate-limit:
         enabled: true
         max-requests-per-minute: 100
   ```

5. **Set up monitoring**
   - Enable actuator endpoints
   - Configure log aggregation
   - Set up alerting for suspicious activity

6. **Regular backups**
   - Database backups (daily)
   - Configuration backups
   - Disaster recovery plan

### For Users

1. **Use strong passwords**
   - Minimum 12 characters
   - Mix of uppercase, lowercase, numbers, symbols
   - No common words or patterns

2. **Enable 2FA** (when available)

3. **Review audit logs** regularly

4. **Report suspicious activity** immediately

## 🔍 Security Checklist

### Pre-Deployment

- [ ] All default credentials changed
- [ ] Strong JWT secret configured
- [ ] HTTPS enabled
- [ ] CORS configured for production domains only
- [ ] Rate limiting enabled
- [ ] Database credentials secured
- [ ] Environment variables set
- [ ] Security headers configured
- [ ] Audit logging enabled
- [ ] Backup strategy in place

### Post-Deployment

- [ ] Security scan completed
- [ ] Penetration testing performed
- [ ] Monitoring configured
- [ ] Incident response plan ready
- [ ] Team trained on security procedures

## 🚫 Known Limitations

### Current Version (1.0.x)

1. **Authentication**
   - No refresh token mechanism
   - No 2FA support
   - Session timeout is fixed

2. **Rate Limiting**
   - Basic implementation
   - No distributed rate limiting

3. **Encryption**
   - Data at rest not encrypted by default
   - Requires database-level encryption

### Planned Improvements (Future Versions)

- [ ] Refresh token support
- [ ] Two-factor authentication
- [ ] Advanced rate limiting with Redis
- [ ] Data encryption at rest
- [ ] Security audit logging enhancements
- [ ] Automated security scanning in CI/CD

## 📚 Security Resources

### OWASP Top 10 Compliance

| Risk | Status | Mitigation |
|------|--------|------------|
| A01: Broken Access Control | ✅ | JWT + RBAC |
| A02: Cryptographic Failures | ✅ | BCrypt, HTTPS |
| A03: Injection | ✅ | Parameterized queries |
| A04: Insecure Design | ✅ | Security by design |
| A05: Security Misconfiguration | ⚠️ | Review configs |
| A06: Vulnerable Components | ⚠️ | Regular updates |
| A07: Authentication Failures | ✅ | JWT + validation |
| A08: Software/Data Integrity | ✅ | Audit logs |
| A09: Logging Failures | ✅ | Comprehensive logging |
| A10: SSRF | ✅ | Input validation |

### References

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Spring Security](https://spring.io/projects/spring-security)
- [JWT Best Practices](https://tools.ietf.org/html/rfc8725)
- [PostgreSQL Security](https://www.postgresql.org/docs/current/security.html)

## 📞 Contact

- **Security Issues**: security@fraud-detection.com
- **General Support**: support@fraud-detection.com
- **GitHub Issues**: For non-security bugs only

## 🏆 Security Hall of Fame

We recognize security researchers who responsibly disclose vulnerabilities:

<!-- Contributors will be listed here -->

---

**Last Updated**: October 2025

Thank you for helping keep Fraud Detection System secure! 🛡️

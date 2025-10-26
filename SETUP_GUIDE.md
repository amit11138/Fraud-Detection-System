# Fraud Detection System - Setup Guide

## Prerequisites

- **Java 17+** (for backend)
- **Node.js 18+** (for frontend)
- **PostgreSQL 15+** (or Supabase account)
- **Docker & Docker Compose** (optional, for containerized setup)
- **Maven 3.8+** (for backend build)

## Quick Start with Docker Compose

The fastest way to get the entire system running:

```bash
# Clone the repository
git clone <repository-url>
cd fraud-detection

# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop all services
docker-compose down
```

Access the application:
- **Frontend**: http://localhost
- **Backend API**: http://localhost:8080
- **API Documentation**: http://localhost:8080/swagger-ui.html

## Manual Setup

### 1. Database Setup

#### Option A: Local PostgreSQL

```bash
# Install PostgreSQL
# Create database
createdb fraud_detection

# Or using psql
psql -U postgres
CREATE DATABASE fraud_detection;
\q
```

#### Option B: Supabase

1. Go to https://supabase.com
2. Create a new project
3. Copy the connection string from Settings > Database
4. Update backend `.env` file with Supabase credentials

### 2. Backend Setup

```bash
cd backend

# Copy environment file
cp .env.example .env

# Edit .env with your database credentials
# DB_URL=jdbc:postgresql://localhost:5432/fraud_detection
# DB_USER=postgres
# DB_PASS=your_password

# Build the application
./mvnw clean package

# Run database migrations (Flyway will run automatically on startup)
# Or manually:
./mvnw flyway:migrate

# Start the backend
./mvnw spring-boot:run

# Or run the JAR
java -jar target/fraud-detection-backend-1.0.0.jar
```

The backend will start on http://localhost:8080

### 3. Frontend Setup

```bash
cd frontend

# Copy environment file
cp .env.example .env

# Edit .env if needed
# VITE_API_URL=http://localhost:8080
# VITE_WS_URL=http://localhost:8080/ws

# Install dependencies
npm install

# Start development server
npm run dev

# Or build for production
npm run build
npm run preview
```

The frontend will start on http://localhost:5173

## Default Login Credentials

```
Email: admin@fraud-detection.com
Password: Admin@123
```

## Verify Installation

### 1. Check Backend Health

```bash
curl http://localhost:8080/actuator/health
```

Expected response:
```json
{"status":"UP"}
```

### 2. Check Database Connection

```bash
# Connect to PostgreSQL
psql -U postgres -d fraud_detection

# List tables
\dt

# Check sample data
SELECT COUNT(*) FROM transactions;
SELECT COUNT(*) FROM rules;
```

### 3. Test API Endpoints

```bash
# Get all transactions
curl http://localhost:8080/api/transactions

# Get all rules
curl http://localhost:8080/api/rules

# Submit a test transaction
curl -X POST http://localhost:8080/api/transactions \
  -H "Content-Type: application/json" \
  -d '{
    "transaction_id": "TEST001",
    "user_id": "USR001",
    "amount": 5000,
    "currency": "USD",
    "source_account": "ACC001",
    "dest_account": "ACC002",
    "ip_address": "192.168.1.1",
    "device_fingerprint": "DEV001"
  }'
```

### 4. Test WebSocket Connection

Open browser console on http://localhost:5173 and check for:
```
[WebSocket] Connected
WebSocket connected successfully
```

## Configuration

### Backend Configuration

Edit `backend/src/main/resources/application.yml`:

```yaml
# Database
spring:
  datasource:
    url: ${DB_URL}
    username: ${DB_USER}
    password: ${DB_PASS}

# JWT
jwt:
  secret: ${JWT_SECRET}
  expiration: 86400000  # 24 hours

# Fraud Detection Thresholds
app:
  fraud-detection:
    threshold:
      approve: 49
      review: 79
      reject: 80
```

### Frontend Configuration

Edit `frontend/.env`:

```env
VITE_API_URL=http://localhost:8080
VITE_WS_URL=http://localhost:8080/ws
```

## Database Migrations

Flyway migrations are located in `backend/src/main/resources/db/migration/`

- `V1__initial_schema.sql` - Creates all tables, indexes, and functions
- `V2__seed_data.sql` - Inserts sample data for testing

To run migrations manually:

```bash
cd backend
./mvnw flyway:migrate
```

To rollback (clean database):

```bash
./mvnw flyway:clean
./mvnw flyway:migrate
```

## Troubleshooting

### Backend won't start

**Issue**: Port 8080 already in use
```bash
# Find process using port 8080
lsof -i :8080  # macOS/Linux
netstat -ano | findstr :8080  # Windows

# Kill the process or change port in application.yml
```

**Issue**: Database connection failed
- Verify PostgreSQL is running
- Check credentials in `.env`
- Ensure database exists

### Frontend won't start

**Issue**: Port 5173 already in use
```bash
# Change port in vite.config.ts
server: {
  port: 3000
}
```

**Issue**: API calls fail with CORS error
- Verify backend CORS configuration
- Check `CORS_ORIGINS` in backend `.env`

### WebSocket not connecting

- Check WebSocket URL in frontend `.env`
- Verify backend WebSocket configuration
- Check browser console for errors
- Ensure no proxy/firewall blocking WebSocket

### Database migration errors

```bash
# Reset database
cd backend
./mvnw flyway:clean
./mvnw flyway:migrate

# Or manually drop and recreate
psql -U postgres
DROP DATABASE fraud_detection;
CREATE DATABASE fraud_detection;
\q
```

## Development Workflow

### Running Tests

Backend:
```bash
cd backend
./mvnw test
```

Frontend:
```bash
cd frontend
npm test
```

### Building for Production

Backend:
```bash
cd backend
./mvnw clean package -DskipTests
```

Frontend:
```bash
cd frontend
npm run build
```

### Docker Build

```bash
# Build backend image
docker build -t fraud-detection-backend ./backend

# Build frontend image
docker build -t fraud-detection-frontend ./frontend

# Run with Docker Compose
docker-compose up -d
```

## Production Deployment

### Environment Variables for Production

Backend:
```env
DB_URL=jdbc:postgresql://your-db-host:5432/fraud_detection
DB_USER=your_db_user
DB_PASS=your_secure_password
JWT_SECRET=your-very-long-and-secure-secret-key
CORS_ORIGINS=https://your-frontend-domain.com
SPRING_PROFILES_ACTIVE=prod
```

Frontend:
```env
VITE_API_URL=https://your-backend-domain.com
VITE_WS_URL=wss://your-backend-domain.com/ws
```

### Deployment Platforms

#### Backend (Render/Railway/Cloud Run)

1. Connect GitHub repository
2. Set environment variables
3. Deploy from `main` branch
4. Flyway migrations run automatically on startup

#### Frontend (Vercel/Netlify)

1. Connect GitHub repository
2. Build command: `npm run build`
3. Output directory: `dist`
4. Set environment variables
5. Deploy from `main` branch

#### Database (Supabase)

1. Create project on Supabase
2. Copy connection string
3. Run migrations via Flyway or Supabase dashboard
4. Update backend environment variables

## Monitoring & Logs

### Backend Logs

```bash
# View logs
tail -f backend/logs/fraud-detection.log

# With Docker
docker logs -f fraud-detection-backend
```

### Actuator Endpoints

- Health: http://localhost:8080/actuator/health
- Metrics: http://localhost:8080/actuator/metrics
- Info: http://localhost:8080/actuator/info

### Database Monitoring

```sql
-- Active connections
SELECT * FROM pg_stat_activity;

-- Table sizes
SELECT 
  schemaname,
  tablename,
  pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS size
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;

-- Transaction statistics
SELECT COUNT(*), status FROM transactions GROUP BY status;
```

## Performance Optimization

### Database Indexes

All critical indexes are created in migration V1. To add more:

```sql
CREATE INDEX idx_custom ON table_name(column_name);
```

### Caching

Rules are cached in memory. To adjust cache TTL:

```yaml
app:
  fraud-detection:
    rule-engine:
      cache-ttl: 300  # seconds
```

### Connection Pooling

Adjust in `application.yml`:

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 10
      minimum-idle: 5
```

## Security Checklist

- [ ] Change default admin password
- [ ] Use strong JWT secret (256-bit minimum)
- [ ] Enable HTTPS in production
- [ ] Configure CORS properly
- [ ] Use environment variables for secrets
- [ ] Enable rate limiting
- [ ] Regular security updates
- [ ] Database backups configured
- [ ] Monitor for suspicious activity

## Support

For issues and questions:
- GitHub Issues: [Create an issue](https://github.com/your-org/fraud-detection/issues)
- Documentation: [Wiki](https://github.com/your-org/fraud-detection/wiki)
- Email: support@fraud-detection.com

## Next Steps

1. Change default credentials
2. Configure email/SMS notifications
3. Add custom fraud detection rules
4. Set up monitoring and alerts
5. Configure backups
6. Review security settings
7. Train team on system usage

## Additional Resources

- [API Documentation](http://localhost:8080/swagger-ui.html)
- [Architecture Overview](./docs/ARCHITECTURE.md)
- [Contributing Guide](./CONTRIBUTING.md)
- [Security Policy](./SECURITY.md)

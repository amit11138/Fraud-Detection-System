# 🔧 Troubleshooting Guide

## 500 Internal Server Error

If you're seeing a 500 error, follow these steps:

### Step 1: Check Backend Logs

Look at the terminal where you ran `mvnw.cmd spring-boot:run` and find the error message. Common issues:

#### Issue 1: Database Connection Failed
```
Error: Connection refused
```

**Solution:**
1. Verify Supabase credentials in `.env` file
2. Check if `.env` file exists in `backend` folder
3. Verify the connection string format:
   ```
   DB_URL=jdbc:postgresql://aws-1-ap-south-1.pooler.supabase.com:5432/postgres
   DB_USER=postgres.soxsihcynqjkwbmchsqp
   DB_PASS=Amitrajput123!
   ```

#### Issue 2: Tables Not Created
```
Error: relation "transactions" does not exist
```

**Solution:**
1. Go to Supabase SQL Editor
2. Run the V1__initial_schema.sql script (all 266 lines)
3. Run the V2__seed_data.sql script (all 211 lines)
4. Restart backend

#### Issue 3: Missing Dependencies
```
Error: Cannot resolve dependency
```

**Solution:**
```bash
cd backend
mvnw.cmd clean install
mvnw.cmd spring-boot:run
```

### Step 2: Test Backend Health

Open in browser: http://localhost:8080/actuator/health

Should return:
```json
{"status":"UP"}
```

If this doesn't work, backend is not running properly.

### Step 3: Check Specific Endpoints

#### Test Transactions Endpoint
```bash
curl http://localhost:8080/api/transactions
```

Should return a JSON array of transactions.

#### Test Dashboard Endpoint
```bash
curl http://localhost:8080/api/dashboard/summary
```

Should return KPI data.

### Step 4: Check CORS

If you see CORS errors in browser console:

1. Verify `CorsConfig.java` exists
2. Check `.env` file has:
   ```
   CORS_ORIGINS=http://localhost:5173,http://localhost:3000
   ```
3. Restart backend

### Step 5: Verify Database Tables

In Supabase SQL Editor, run:
```sql
SELECT table_name 
FROM information_schema.tables 
WHERE table_schema = 'public' 
ORDER BY table_name;
```

You should see:
- alerts
- audit_logs
- blacklist
- rule_evaluations
- rules
- transaction_features
- transactions
- user_profiles
- users

### Step 6: Check Data Exists

```sql
SELECT COUNT(*) FROM transactions;
SELECT COUNT(*) FROM rules;
SELECT COUNT(*) FROM users;
```

Should return:
- transactions: 8
- rules: 10
- users: 3

## Common Frontend Errors

### Error: Cannot connect to backend

**Check:**
1. Backend is running on port 8080
2. Frontend `.env.development` has correct URL:
   ```
   VITE_API_URL=http://localhost:8080
   ```

### Error: Login fails

**Check:**
1. Backend is running
2. Users table has data
3. Try these credentials:
   - Email: `admin@fraud-detection.com`
   - Password: `Admin@123`

## Quick Fixes

### Reset Everything

```bash
# Stop both terminals (Ctrl+C)

# Backend
cd backend
del .env
copy .env.supabase .env
mvnw.cmd clean install
mvnw.cmd spring-boot:run

# Frontend (new terminal)
cd frontend
rmdir /s /q node_modules
npm install
npm run dev
```

### Check Ports in Use

```bash
# Check if port 8080 is in use
netstat -ano | findstr :8080

# Check if port 5173 is in use
netstat -ano | findstr :5173
```

If ports are in use, kill the process or use different ports.

## Still Having Issues?

### Collect Debug Information

1. **Backend logs** - Copy the full error from terminal
2. **Frontend console** - Open browser DevTools (F12), copy errors
3. **Network tab** - Check which API call is failing
4. **Supabase status** - Verify tables exist

### What to Share

When asking for help, provide:
- Full error message from backend terminal
- Browser console errors (F12)
- Which endpoint is returning 500
- Screenshot of Supabase tables

---

## Quick Verification Checklist

Before running the system:

- [ ] Supabase SQL scripts executed (V1 and V2)
- [ ] Backend `.env` file exists with correct credentials
- [ ] Frontend `.env.development` exists
- [ ] Java 17+ installed (`java -version`)
- [ ] Node.js installed (`node -v`)
- [ ] Ports 8080 and 5173 are free

---

**Need more help? Check the backend terminal for specific error messages!**

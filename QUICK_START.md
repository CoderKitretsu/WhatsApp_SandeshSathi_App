# Evo SaaS - Quick Reference Guide

## 🚀 First Time Setup (5 minutes)

```bash
# Terminal 1: Start Docker services
docker compose up -d --build

# Terminal 2: Start Frontend
npm install
npm run dev
```

**Then open**: http://localhost:5173

---

## 📋 Essential Commands

### Starting Everything

```bash
# Start all services
docker compose up -d --build

# Start frontend
npm run dev
```

### Stopping Everything

```bash
# Stop services
docker compose stop

# Stop and remove (keeps data)
docker compose down

# Stop and remove everything (DELETE DATA)
docker compose down -v
```

### View Logs

```bash
# All logs
docker compose logs -f

# Specific service
docker compose logs -f evolution_api_new
docker compose logs -f postgres_new
docker compose logs -f redis_new
```

### Verify Services

```bash
# Check all services running
docker compose ps

# Test API
curl http://localhost:8081

# Test Database
docker compose exec postgres_new psql -U evolution -c "SELECT 1"
```

---

## 🔗 Service URLs

| What | URL | Port |
|------|-----|------|
| Frontend | http://localhost:5173 | 5173 |
| API | http://localhost:8081 | 8081 |
| Database | localhost:5433 | 5433 |
| Redis | localhost:6380 | 6380 |

---

## 🔧 Common Tasks

### Rebuild After Code Changes

```bash
# Frontend (auto-rebuilds with HMR)
# Just save files in src/

# API (requires rebuild)
docker compose build evolution_api_new
docker compose up -d evolution_api_new
```

### Database Operations

```bash
# Connect to database
docker compose exec postgres_new psql -U evolution

# List tables
\dt

# Run query
SELECT * FROM your_table;

# Exit
\q
```

### Redis Operations

```bash
# Connect to Redis
docker compose exec redis_new redis-cli

# Check data
KEYS *

# Get value
GET key_name

# Exit
QUIT
```

---

## ⚠️ Troubleshooting Quick Fixes

### Services won't start
```bash
docker compose down
docker compose up -d --build
```

### Port already in use
```bash
# Find what's using the port (Linux/Mac)
lsof -i :5173
lsof -i :8081

# Or change the port in docker-compose.yml
```

### Frontend can't connect to API
```bash
# Check API is running
docker compose ps

# Check API logs
docker compose logs evolution_api_new

# Test API directly
curl http://localhost:8081
```

### Database won't connect
```bash
# Check database is running
docker compose ps postgres_new

# Check database logs
docker compose logs postgres_new

# Reset database
docker compose down -v
docker compose up -d --build
```

---

## 📖 For More Details

- **Setup**: See `SETUP_GUIDE.md`
- **Full Docs**: See `README.md`

---

## ✅ Verification Checklist

After setup, verify:

- [ ] All services running: `docker compose ps`
- [ ] Frontend loads: Open http://localhost:5173
- [ ] API responds: Open http://localhost:8081
- [ ] Database connected: Check logs
- [ ] No console errors: Press F12 in browser

---

**Happy coding! 🚀**

# Evo SaaS - Complete Setup Guide

## 📦 Project Structure

```
7_Evo_Final_before_Campaign/
├── docker-compose.yml          # Docker services orchestration
├── .env                        # Environment variables
├── .gitignore                  # Git ignore rules
├── README.md                   # Main documentation
├── QUICK_START.md              # Quick reference
├── SETUP_GUIDE.md              # This file
│
├── src/                        # React source code (already here)
├── public/                     # Public assets
├── vite.config.js              # Vite configuration
├── package.json                # Frontend dependencies
│
└── evolution-api/              # Evolution API source (to be added)
    ├── Dockerfile
    ├── package.json
    ├── src/
    └── ...
```

---

## 🚀 Step-by-Step Setup for New Developers

### Phase 1: Prerequisites (First Time Only)

```bash
# 1. Install Docker Desktop
# - Visit: https://www.docker.com/products/docker-desktop
# - Follow installation wizard
# - Verify installation:
docker --version
docker compose version

# 2. Install Node.js (v18 or higher)
# - Visit: https://nodejs.org/
# - Install LTS version
# - Verify installation:
node --version
npm --version

# 3. Install Git (if not already installed)
# - Visit: https://git-scm.com/
# - Verify installation:
git --version
```

### Phase 2: Add Evolution API Source

```bash
# 1. Get the Evolution API source code
# - Clone from repository OR copy existing source
git clone <evolution-api-repo> evolution-api

# 2. Ensure Dockerfile exists in evolution-api/
ls -la evolution-api/Dockerfile

# If Dockerfile doesn't exist, create one:
# See "Example Dockerfile" section below
```

### Phase 3: Start Docker Services

```bash
# 1. Start all services (PostgreSQL, Redis, Evolution API)
docker compose up -d --build

# This command:
# - Builds Evolution API image from ./evolution-api/Dockerfile
# - Creates network
# - Starts all containers
# - Mounts volumes for data persistence
# - Sets health checks

# 2. Wait 10-15 seconds for services to initialize

# 3. Verify all services are running
docker compose ps

# Expected output:
# NAME                    STATUS
# evolution_postgres_new  Up (healthy)
# evolution_redis_new     Up (healthy)
# evolution_api_new       Up (healthy)

# 4. Check service logs if something is wrong
docker compose logs
docker compose logs evolution_api_new
docker compose logs postgres_new
```

### Phase 4: Start Frontend

```bash
# 1. Terminal is already in the project directory
# 2. Install dependencies (if not already installed)
npm install

# 3. Start development server
npm run dev

# Expected output:
# ➜  Local:   http://localhost:5173/
# ➜  press h to show help

# 4. Open browser and navigate to http://localhost:5173
```

## 🔗 Verify Everything is Working

### Test Frontend
- Navigate to: http://localhost:5173
- Should see the Evo SaaS dashboard
- No console errors (press F12 to check)

### Test Backend API
- Navigate to: http://localhost:8081
- Should see Evolution API response
- Check connectivity in frontend

### Test Database
```bash
# Connect to PostgreSQL
docker compose exec postgres_new psql -U evolution -d evolution

# List tables
\dt

# Exit
\q
```

### Test Redis
```bash
# Connect to Redis
docker compose exec redis_new redis-cli

# Ping
PING

# Exit
QUIT
```

---

## 📋 Common Tasks

### View Logs

```bash
# All services
docker compose logs

# Specific service
docker compose logs evolution_api_new
docker compose logs postgres_new
docker compose logs redis_new

# Follow logs (live)
docker compose logs -f
docker compose logs -f evolution_api_new

# Last 50 lines
docker compose logs --tail=50
```

### Stop Services

```bash
# Stop all services (keep data)
docker compose stop

# Stop specific service
docker compose stop evolution_api_new

# Start again
docker compose start
```

### Remove Everything (Clean Slate)

```bash
# Stop and remove containers, keep volumes
docker compose down

# Stop and remove everything including volumes (DELETE DATA)
docker compose down -v

# Rebuild and start fresh
docker compose up -d --build
```

### Rebuild After Code Changes

```bash
# Rebuild Evolution API
docker compose build evolution_api_new
docker compose up -d evolution_api_new

# Or rebuild everything
docker compose up -d --build
```

---

## 🔧 Development Workflow

### Working on Frontend

```bash
npm run dev

# Changes automatically reload in browser (HMR)
# Edit files in src/ folder
# Browser refreshes automatically
```

### Working on Evolution API

```bash
# Edit files in evolution-api/ folder
# Rebuild the image
docker compose build evolution_api_new

# Restart the service
docker compose up -d evolution_api_new

# Check logs
docker compose logs -f evolution_api_new
```

---

## 🎯 Service Port Summary

| Service | Port | URL | Purpose |
|---------|------|-----|---------|
| Frontend | 5173 | http://localhost:5173 | React development server |
| Evolution API | 8081 | http://localhost:8081 | API endpoints |
| PostgreSQL | 5433 | localhost:5433 | Database |
| Redis | 6380 | localhost:6380 | Cache/Session store |

---

## 🐳 Docker Services Overview

### PostgreSQL (`postgres_new`)
- **Port**: 5433 (internal: 5432)
- **Database**: evolution
- **Volume**: `evo2_pg_data`
- **Health Check**: Enabled
- **Purpose**: Primary database

### Redis (`redis_new`)
- **Port**: 6380 (internal: 6379)
- **Volume**: `evo2_redis_data`
- **Health Check**: Enabled
- **Purpose**: Caching and sessions

### Evolution API (`evolution_api_new`)
- **Port**: 8081 (internal: 8080)
- **Build**: Local Dockerfile
- **Depends On**: postgres_new, redis_new
- **Volume**: `evo2_instances`
- **Purpose**: WhatsApp API management

---

## 📝 Example Dockerfile for Evolution API

Create this at `evolution-api/Dockerfile`:

```dockerfile
FROM node:18-alpine

WORKDIR /evolution

COPY package*.json ./
RUN npm ci --only=production

COPY src ./src

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 \
    CMD node -e "require('http').get('http://localhost:8080/health', (r) => {if (r.statusCode !== 200) throw new Error(r.statusCode)})"

CMD ["npm", "start"]
```

---

## 🆘 Troubleshooting

### "docker compose: command not found"
- Upgrade Docker Desktop to latest version
- Verify Docker Compose is installed: `docker compose version`

### "Port 5173 already in use"
- Another app is using the port
- Check what's using it and stop it, or change the port

### "Can't connect to Evolution API"
- Verify API is running: `docker compose ps`
- Check logs: `docker compose logs evolution_api_new`
- Verify port 8081 is accessible

### "PostgreSQL connection failed"
- Check if postgres service is healthy: `docker compose ps`
- Verify credentials in `.env`
- Check database logs: `docker compose logs postgres_new`

### "npm install fails"
- Delete `node_modules` and `package-lock.json`
- Run `npm install` again
- Ensure Node.js version is 18+

---

## 📖 Next Steps

1. ✅ Follow "Phase 1-4" setup steps above
2. ✅ Add Evolution API source to `evolution-api/` folder
3. ✅ Verify services with "Verify Everything" section
4. ✅ Start developing!

---

For quick reference commands, see **QUICK_START.md**

For complete documentation, see **README.md**

# Agent Commerce - Run Instructions

## Live App
https://ivda2id-sfsenorthamerica-demo485.snowflakecomputing.app

## Quick Deploy (After Code Changes)

### 1. Login to Snowflake Container Registry
```bash
snow spcs image-registry login
```

### 2. Build & Push Docker Image
```bash
cd ~/Desktop/agent_commerce/beauty_analyzer/backend

# Build frontend
cd ../frontend && npm run build
cp -r dist ../backend/static
cd ../backend

# Build Docker image
docker build --platform linux/amd64 -t agent-commerce-backend:latest .

# Tag & push
docker tag agent-commerce-backend:latest sfsenorthamerica-demo485.registry.snowflakecomputing.com/agent_commerce/util/agent_commerce_repo/agent-commerce-backend:latest
docker push sfsenorthamerica-demo485.registry.snowflakecomputing.com/agent_commerce/util/agent_commerce_repo/agent-commerce-backend:latest
```

### 3. Restart SPCS Service
```sql
ALTER SERVICE AGENT_COMMERCE.UTIL.AGENT_COMMERCE_BACKEND SUSPEND;
ALTER SERVICE AGENT_COMMERCE.UTIL.AGENT_COMMERCE_BACKEND RESUME;
```

### 4. Check Status
```sql
SELECT SYSTEM$GET_SERVICE_STATUS('AGENT_COMMERCE.UTIL.AGENT_COMMERCE_BACKEND');
SHOW ENDPOINTS IN SERVICE AGENT_COMMERCE.UTIL.AGENT_COMMERCE_BACKEND;
```

## Local Development

### Frontend (React)
```bash
cd ~/Desktop/agent_commerce/beauty_analyzer/frontend
npm install
npm run dev
# http://localhost:5173
```

### Backend (FastAPI)
```bash
cd ~/Desktop/agent_commerce/beauty_analyzer/backend
source venv/bin/activate
uvicorn app.main:app --host 0.0.0.0 --port 8000
# http://localhost:8000
# API docs: http://localhost:8000/docs
```

## View Logs
```sql
SELECT SYSTEM$GET_SERVICE_LOGS('AGENT_COMMERCE.UTIL.AGENT_COMMERCE_BACKEND', 0, 'api', 100);
```

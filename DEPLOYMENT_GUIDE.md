# Production Deployment Guide - Todo App AI Features

**Version**: 1.0.0
**Last Updated**: 2026-01-04
**Target Environment**: Production/Staging

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Environment Setup](#environment-setup)
3. [Database Setup](#database-setup)
4. [Application Deployment](#application-deployment)
5. [AI Provider Configuration](#ai-provider-configuration)
6. [Testing & Validation](#testing--validation)
7. [Monitoring & Maintenance](#monitoring--maintenance)
8. [Troubleshooting](#troubleshooting)
9. [Cost Optimization](#cost-optimization)

---

## Prerequisites

### System Requirements

- **OS**: Linux (Ubuntu 20.04+), macOS, or Windows Server
- **Python**: 3.10+
- **RAM**: Minimum 2GB, Recommended 4GB+
- **Storage**: 10GB+ available
- **Network**: Outbound HTTPS access for AI providers

### Required Accounts

1. **AI Provider** (Choose one):
   - [Anthropic Console](https://console.anthropic.com/) - Recommended
   - [OpenAI Platform](https://platform.openai.com/)

2. **Optional Services**:
   - Sentry (error tracking)
   - Redis (advanced caching)
   - PostgreSQL (production database)

---

## Environment Setup

### Step 1: Clone Repository

```bash
cd /opt
git clone <your-repo-url> todo-app
cd todo-app
```

### Step 2: Create Virtual Environment

```bash
cd backend
python3 -m venv venv
source venv/bin/activate  # Linux/Mac
# or
venv\Scripts\activate  # Windows
```

### Step 3: Install Dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### Step 4: Configure Environment Variables

```bash
# Copy production example
cp .env.production.example .env

# Edit with your values
nano .env  # or vim, code, etc.
```

**Critical Variables to Set**:
```bash
# Generate secure secret key
python -c "import secrets; print(secrets.token_urlsafe(32))"
# Copy output to SECRET_KEY in .env

# Set your AI provider
AI_PROVIDER=anthropic  # or openai

# Add your API key
ANTHROPIC_API_KEY=sk-ant-...  # Your actual key
```

---

## Database Setup

### Option 1: SQLite (Development/Staging)

Already configured by default. Just run migrations:

```bash
alembic upgrade head
```

### Option 2: PostgreSQL (Production Recommended)

**Install PostgreSQL**:
```bash
# Ubuntu/Debian
sudo apt-get install postgresql postgresql-contrib

# Start service
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

**Create Database**:
```bash
sudo -u postgres psql
```

```sql
CREATE DATABASE todo_db;
CREATE USER todo_user WITH PASSWORD 'secure_password_here';
GRANT ALL PRIVILEGES ON DATABASE todo_db TO todo_user;
\q
```

**Update .env**:
```bash
DATABASE_URL=postgresql://todo_user:secure_password_here@localhost:5432/todo_db
```

**Run Migrations**:
```bash
alembic upgrade head
```

---

## Application Deployment

### Option 1: Direct Run (Testing)

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

### Option 2: Gunicorn + Uvicorn Workers (Production)

**Install Gunicorn**:
```bash
pip install gunicorn
```

**Run**:
```bash
gunicorn app.main:app \
  --workers 4 \
  --worker-class uvicorn.workers.UvicornWorker \
  --bind 0.0.0.0:8000 \
  --timeout 120 \
  --access-logfile - \
  --error-logfile -
```

### Option 3: Systemd Service (Recommended)

**Create service file**:
```bash
sudo nano /etc/systemd/system/todo-app.service
```

**Service configuration**:
```ini
[Unit]
Description=Todo App FastAPI Application
After=network.target

[Service]
Type=notify
User=www-data
Group=www-data
WorkingDirectory=/opt/todo-app/backend
Environment="PATH=/opt/todo-app/backend/venv/bin"
ExecStart=/opt/todo-app/backend/venv/bin/gunicorn app.main:app \
  --workers 4 \
  --worker-class uvicorn.workers.UvicornWorker \
  --bind 0.0.0.0:8000 \
  --timeout 120
Restart=always

[Install]
WantedBy=multi-user.target
```

**Enable and start**:
```bash
sudo systemctl daemon-reload
sudo systemctl enable todo-app
sudo systemctl start todo-app
sudo systemctl status todo-app
```

### Option 4: Docker (Containerized)

**Create Dockerfile**:
```dockerfile
FROM python:3.10-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["gunicorn", "app.main:app", "--workers", "4", "--worker-class", "uvicorn.workers.UvicornWorker", "--bind", "0.0.0.0:8000"]
```

**Build and run**:
```bash
docker build -t todo-app .
docker run -d -p 8000:8000 --env-file .env todo-app
```

---

## AI Provider Configuration

### Anthropic (Recommended)

**1. Create Account**: https://console.anthropic.com/

**2. Generate API Key**:
- Navigate to API Keys
- Create new key
- Copy immediately (shown once)

**3. Set in .env**:
```bash
AI_PROVIDER=anthropic
ANTHROPIC_API_KEY=sk-ant-api03-...
ANTHROPIC_MODEL=claude-3-5-haiku-20241022  # Cost-effective
# or
ANTHROPIC_MODEL=claude-3-5-sonnet-20241022  # Higher quality
```

**4. Verify**:
```bash
curl -X POST http://localhost:8000/api/v1/ai/suggest-title \
  -H "Authorization: Bearer YOUR_JWT" \
  -H "Content-Type: application/json" \
  -d '{"input_text": "test"}'
```

### OpenAI

**1. Create Account**: https://platform.openai.com/

**2. Generate API Key**:
- API Keys section
- Create new secret key

**3. Set in .env**:
```bash
AI_PROVIDER=openai
OPENAI_API_KEY=sk-proj-...
OPENAI_MODEL=gpt-3.5-turbo  # Cost-effective
# or
OPENAI_MODEL=gpt-4-turbo  # Higher quality
```

---

## Testing & Validation

### Health Check

```bash
curl http://localhost:8000/health
# Expected: {"status": "healthy"}
```

### API Documentation

Open in browser:
```
http://localhost:8000/docs
```

### Test AI Endpoints

**1. Get JWT Token** (create user first via /api/v1/auth/register):
```bash
curl -X POST http://localhost:8000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username": "test@example.com", "password": "test123"}'

# Copy the access_token from response
```

**2. Test Title Suggestions**:
```bash
curl -X POST http://localhost:8000/api/v1/ai/suggest-title \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{"input_text": "Buy groceries"}'
```

**Expected Response**:
```json
{
  "suggestions": [
    "Buy groceries for the week",
    "Buy grocery items for dinner",
    "Go grocery shopping"
  ],
  "suggestion_id": "uuid-here"
}
```

**3. Test Priority Recommendations**:
```bash
curl -X POST http://localhost:8000/api/v1/ai/recommend-priority \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "task_title": "Complete project report",
    "task_description": "Quarterly report due Friday"
  }'
```

**4. Test Daily Summary**:
```bash
curl -X POST http://localhost:8000/api/v1/ai/generate-summary \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{"date": "2026-01-04"}'
```

---

## Monitoring & Maintenance

### Log Files

**Application logs**:
```bash
# Systemd service
sudo journalctl -u todo-app -f

# Or if using file logging
tail -f /var/log/todo-app/app.log
```

### Database Monitoring

**Check AI request logs**:
```sql
SELECT request_type, COUNT(*) as total, AVG(response_time_ms) as avg_time
FROM ai_request_logs
WHERE created_at >= NOW() - INTERVAL '1 day'
GROUP BY request_type;
```

**Check success rate**:
```sql
SELECT
  request_type,
  SUM(CASE WHEN success THEN 1 ELSE 0 END)::float / COUNT(*) * 100 as success_rate
FROM ai_request_logs
WHERE created_at >= NOW() - INTERVAL '1 day'
GROUP BY request_type;
```

### Performance Metrics

Monitor these key metrics:
- **AI Response Time**: Should be <3 seconds (title/priority), <5 seconds (summary)
- **Success Rate**: Should be >90%
- **Rate Limit Hits**: High = need to increase limits or educate users
- **Error Rate**: <5%

---

## Troubleshooting

### Issue: AI requests failing

**Check 1**: Verify API key
```bash
grep API_KEY .env
# Ensure key is valid and not expired
```

**Check 2**: Check AI provider status
- Anthropic: https://status.anthropic.com/
- OpenAI: https://status.openai.com/

**Check 3**: Review logs
```bash
sudo journalctl -u todo-app -n 100
```

### Issue: High latency

**Solutions**:
- Reduce `ANTHROPIC_MAX_TOKENS` / `OPENAI_MAX_TOKENS`
- Use faster models (Haiku instead of Sonnet, GPT-3.5 instead of GPT-4)
- Enable caching: `AI_ENABLE_CACHE=true`
- Increase workers: `--workers 8`

### Issue: Rate limits exceeded

**Solutions**:
- Increase `AI_MAX_REQUESTS_PER_MINUTE`
- Add Redis for distributed rate limiting
- Implement request queuing

---

## Cost Optimization

### Strategy 1: Use Cost-Effective Models

**Anthropic**:
- Claude Haiku: $0.003/request (75% cheaper than Sonnet)
- Claude Sonnet: $0.015/request (balanced)

**OpenAI**:
- GPT-3.5-turbo: $0.002/request (cheapest)
- GPT-4-turbo: $0.01/request

### Strategy 2: Reduce Token Usage

```bash
# Lower max tokens
ANTHROPIC_MAX_TOKENS=500  # Instead of 4096
OPENAI_MAX_TOKENS=500
```

### Strategy 3: Aggressive Caching

```bash
AI_ENABLE_CACHE=true
AI_CACHE_TTL_SECONDS=86400  # 24 hours
```

### Strategy 4: Rate Limiting

```bash
# Tighter limits to prevent abuse
AI_MAX_REQUESTS_PER_MINUTE=5
AI_MAX_REQUESTS_PER_DAY=100
```

### Monthly Cost Calculator

For **1000 users**, **10 requests/user/day**:

| Provider | Model | Cost/Request | Daily Cost | Monthly Cost |
|----------|-------|--------------|------------|--------------|
| Anthropic | Haiku | $0.003 | $30 | $900 |
| Anthropic | Sonnet | $0.015 | $150 | $4,500 |
| OpenAI | GPT-3.5 | $0.002 | $20 | $600 |
| OpenAI | GPT-4 | $0.01 | $100 | $3,000 |

**Recommended Start**: Claude Haiku or GPT-3.5 for cost efficiency.

---

## Security Checklist

- [ ] SECRET_KEY changed from default
- [ ] .env file not in version control (.gitignore)
- [ ] API keys stored securely (not hardcoded)
- [ ] CORS_ORIGINS limited to your domains
- [ ] HTTPS enabled (use nginx/caddy reverse proxy)
- [ ] Rate limiting enabled
- [ ] Input sanitization active (AI_ENABLE_CONTENT_FILTER=true)
- [ ] Database connection secured
- [ ] Firewall configured (only port 80/443 open)
- [ ] Regular backups enabled

---

## Next Steps

1. ✅ Deploy to staging environment
2. ✅ Test with real AI providers
3. ✅ Monitor costs for 1 week
4. ✅ Optimize based on metrics
5. ✅ Deploy to production
6. Build frontend integration
7. Set up monitoring & alerting
8. Configure backup strategy

---

**Support**: Check logs first, then review API documentation at `/docs`
**Documentation**: See `PHASE3_COMPLETE_ALL_USER_STORIES.md`
**API Docs**: `http://your-domain:8000/docs`

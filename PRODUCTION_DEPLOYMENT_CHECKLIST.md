# Production Deployment Checklist
# Phase 3 AI Features - Go-Live Validation

**Version**: 1.0
**Last Updated**: 2026-01-04
**Team**: Engineering
**Expected Duration**: 2-4 hours

---

## Pre-Deployment Checklist

### 1. Environment Setup

- [ ] **Server provisioned** (Linux VM, Docker container, or cloud instance)
- [ ] **Python 3.10+** installed and verified (`python --version`)
- [ ] **Git** installed (`git --version`)
- [ ] **Database** selected (PostgreSQL recommended, SQLite for staging)
- [ ] **Domain/IP** assigned and DNS configured
- [ ] **SSL certificate** obtained (Let's Encrypt or commercial)
- [ ] **Firewall** configured (ports 80, 443 open; port 8000 closed to public)

### 2. Code Deployment

- [ ] **Repository cloned** to `/opt/todo-app` or equivalent
  ```bash
  git clone <repo-url> /opt/todo-app
  cd /opt/todo-app
  ```
- [ ] **Branch checked out** (`git checkout main` or release branch)
- [ ] **Latest code pulled** (`git pull origin main`)
- [ ] **Virtual environment created**
  ```bash
  cd backend
  python3 -m venv venv
  source venv/bin/activate
  ```
- [ ] **Dependencies installed**
  ```bash
  pip install --upgrade pip
  pip install -r requirements.txt
  ```

### 3. Configuration

- [ ] **`.env` file created** (`cp .env.production.example .env`)
- [ ] **`SECRET_KEY` generated and set**
  ```bash
  python -c "import secrets; print(secrets.token_urlsafe(32))"
  # Copy output to .env
  ```
- [ ] **Database URL configured** in `.env`
  - SQLite: `DATABASE_URL=sqlite:///./todo_app.db`
  - PostgreSQL: `DATABASE_URL=postgresql://user:pass@localhost/dbname`
- [ ] **AI provider selected** (`AI_PROVIDER=anthropic` or `openai`)
- [ ] **AI API key added** (Anthropic or OpenAI key in `.env`)
- [ ] **CORS origins set** (your frontend domain)
- [ ] **Rate limits configured** (10 req/min recommended)
- [ ] **All required env vars validated** (no placeholders remaining)

### 4. Database Setup

- [ ] **Database created** (if using PostgreSQL)
  ```sql
  CREATE DATABASE todo_db;
  CREATE USER todo_user WITH PASSWORD 'secure_password';
  GRANT ALL PRIVILEGES ON DATABASE todo_db TO todo_user;
  ```
- [ ] **Migrations run**
  ```bash
  alembic upgrade head
  ```
- [ ] **Migration verification**
  ```bash
  alembic current
  # Should show: 004_add_ai_tables (head)
  ```
- [ ] **Database tables verified** (users, tasks, ai_title_suggestions, etc.)

---

## Testing & Validation

### 5. Smoke Tests

- [ ] **Smoke test script executed**
  ```bash
  python smoke_test_ai.py --provider anthropic
  # OR
  python smoke_test_ai.py --provider openai
  ```
- [ ] **All 4 tests passed**:
  - [ ] Connection test
  - [ ] Title generation test
  - [ ] Priority recommendation test
  - [ ] Daily summary test
- [ ] **Response times acceptable** (<3s for most requests)
- [ ] **No API key errors** (401, 403)

### 6. Application Startup

- [ ] **Test server started**
  ```bash
  uvicorn app.main:app --host 0.0.0.0 --port 8000
  ```
- [ ] **No startup errors** (check console output)
- [ ] **Health check passes**
  ```bash
  curl http://localhost:8000/health
  # Expected: {"status": "healthy"}
  ```
- [ ] **API docs accessible** (`http://localhost:8000/docs`)

### 7. Manual Testing (via test_interface.html)

- [ ] **Test interface opened** (`backend/test_interface.html`)
- [ ] **Test user registered** (via `/docs` or API)
- [ ] **Login successful** (JWT token received)
- [ ] **Title suggestions tested**
  - [ ] Response < 3 seconds
  - [ ] 1-3 suggestions returned
  - [ ] Suggestions relevant to input
- [ ] **Priority recommendations tested**
  - [ ] Response < 3 seconds
  - [ ] Priority is Low/Medium/High
  - [ ] Reasoning provided
- [ ] **Daily summaries tested**
  - [ ] Response < 5 seconds
  - [ ] Summary text generated
  - [ ] Themes extracted
  - [ ] Task counts accurate

### 8. Security Validation

- [ ] **Authentication enforced** (401 without JWT token)
- [ ] **Rate limiting active** (429 after 10 requests/minute)
- [ ] **Input sanitization working** (special characters handled)
- [ ] **Error messages safe** (no stack traces to users)
- [ ] **API keys not in logs** (check application logs)
- [ ] **HTTPS enforced** (HTTP redirects to HTTPS)

---

## Production Deployment

### 9. Service Setup (Choose One)

#### Option A: Systemd Service (Recommended)

- [ ] **Service file created** (`/etc/systemd/system/todo-app.service`)
- [ ] **Service configured** (user, paths, workers)
- [ ] **Service enabled**
  ```bash
  sudo systemctl daemon-reload
  sudo systemctl enable todo-app
  ```
- [ ] **Service started**
  ```bash
  sudo systemctl start todo-app
  ```
- [ ] **Service status checked**
  ```bash
  sudo systemctl status todo-app
  # Should show: active (running)
  ```

#### Option B: Docker Container

- [ ] **Dockerfile created**
- [ ] **Image built**
  ```bash
  docker build -t todo-app .
  ```
- [ ] **Container started**
  ```bash
  docker run -d -p 8000:8000 --env-file .env --name todo-app todo-app
  ```
- [ ] **Container health checked**
  ```bash
  docker ps
  # Should show: status = Up
  ```

#### Option C: Cloud Platform (Heroku, Railway, etc.)

- [ ] **Platform account created**
- [ ] **App deployed** (follow platform-specific steps)
- [ ] **Environment variables set** (via platform dashboard)
- [ ] **Database provisioned** (via platform add-ons)
- [ ] **Deployment successful** (green status)

### 10. Reverse Proxy (Nginx/Caddy)

- [ ] **Nginx/Caddy installed**
- [ ] **Configuration file created**
  ```nginx
  # Example Nginx config
  server {
      listen 80;
      server_name yourdomain.com;

      location / {
          proxy_pass http://localhost:8000;
          proxy_set_header Host $host;
          proxy_set_header X-Real-IP $remote_addr;
      }
  }
  ```
- [ ] **SSL certificate configured** (Let's Encrypt recommended)
- [ ] **HTTPS working** (`https://yourdomain.com/health`)
- [ ] **HTTP→HTTPS redirect active**

---

## Post-Deployment Validation

### 11. Production Health Checks

- [ ] **Public endpoint accessible** (`https://yourdomain.com/health`)
- [ ] **API docs accessible** (`https://yourdomain.com/docs`)
- [ ] **All 3 AI endpoints working**:
  - [ ] `/api/v1/ai/suggest-title`
  - [ ] `/api/v1/ai/recommend-priority`
  - [ ] `/api/v1/ai/generate-summary`
- [ ] **Authentication working** (register + login flow)
- [ ] **Rate limiting active** (test with rapid requests)

### 12. Monitoring Setup

- [ ] **Log aggregation configured** (journalctl, file logs, or external)
- [ ] **Application logs reviewed** (no critical errors)
- [ ] **Database logs reviewed** (connections healthy)
- [ ] **Error tracking setup** (Sentry or equivalent - optional)
- [ ] **Uptime monitoring** (UptimeRobot, Pingdom - optional)
- [ ] **Cost monitoring** (daily AI spend alerts)

### 13. Performance Validation

- [ ] **Response times measured** (all <3s for AI features)
- [ ] **Database query performance** (<100ms for most queries)
- [ ] **Concurrent user testing** (10+ simultaneous requests)
- [ ] **Memory usage acceptable** (<2GB for small deployments)
- [ ] **CPU usage normal** (<50% under typical load)

### 14. Cost Validation

- [ ] **AI provider dashboard checked** (usage tracking enabled)
- [ ] **Daily cost estimated** (should match projections)
- [ ] **Rate limits appropriate** (balance UX vs cost)
- [ ] **Caching working** (daily summaries not regenerated)
- [ ] **Budget alerts configured** (email/SMS when threshold hit)

---

## Documentation & Handoff

### 15. Documentation Updated

- [ ] **`DEPLOYMENT_GUIDE.md` reviewed** (reflects actual setup)
- [ ] **`COST_AND_PERFORMANCE.md` reviewed** (cost estimates accurate)
- [ ] **Runbook created** (for on-call team):
  - [ ] How to restart service
  - [ ] How to check logs
  - [ ] How to roll back deployment
  - [ ] Emergency contacts
- [ ] **README updated** (deployment instructions, API docs link)

### 16. Team Handoff

- [ ] **Ops team trained** (how to monitor, restart, troubleshoot)
- [ ] **Frontend team notified** (API endpoints ready, base URL provided)
- [ ] **Product team demo** (all 3 features demonstrated live)
- [ ] **Access credentials shared** (server SSH, database, monitoring)
- [ ] **On-call schedule set** (who responds to alerts)

---

## Rollback Plan (In Case of Issues)

### 17. Rollback Preparation

- [ ] **Previous version tagged** (`git tag v2.0.0-stable`)
- [ ] **Database backup created**
  ```bash
  # PostgreSQL
  pg_dump todo_db > backup_$(date +%Y%m%d_%H%M%S).sql

  # SQLite
  cp todo_app.db backup_$(date +%Y%m%d_%H%M%S).db
  ```
- [ ] **Rollback procedure documented**:
  1. Stop service: `sudo systemctl stop todo-app`
  2. Checkout previous version: `git checkout v2.0.0-stable`
  3. Rollback migration: `alembic downgrade -1`
  4. Restart service: `sudo systemctl start todo-app`
- [ ] **Rollback tested in staging** (dry run successful)

---

## Final Sign-Off

### 18. Deployment Approval

- [ ] **Engineering Lead** approval: ________________ Date: ______
- [ ] **Product Manager** approval: ________________ Date: ______
- [ ] **Security Review** (if required): ____________ Date: ______

### 19. Go-Live

- [ ] **Production URL shared** with stakeholders
- [ ] **Announcement sent** (internal team, users if applicable)
- [ ] **Monitoring dashboards opened** (watch for 1 hour post-launch)
- [ ] **Support team briefed** (known issues, FAQs)

### 20. Post-Launch (24 Hours Later)

- [ ] **Error rate checked** (<5% target)
- [ ] **Performance metrics reviewed** (response times within SLA)
- [ ] **Cost tracking verified** (within budget projections)
- [ ] **User feedback collected** (any reported issues?)
- [ ] **Logs reviewed** (no critical errors)
- [ ] **Deployment marked successful** or rollback initiated

---

## Troubleshooting Reference

### Common Issues

**Issue: AI requests failing (503 errors)**
- Check: API key valid (`grep API_KEY .env`)
- Check: Provider status (status.anthropic.com or status.openai.com)
- Check: Logs (`sudo journalctl -u todo-app -n 100`)

**Issue: High latency (>5s response)**
- Check: AI model selection (Haiku/GPT-3.5 recommended)
- Check: Max tokens setting (reduce to 500)
- Check: Database performance (run `EXPLAIN ANALYZE` on slow queries)

**Issue: Rate limit errors too frequent**
- Increase: `AI_MAX_REQUESTS_PER_MINUTE=20` in `.env`
- Restart: `sudo systemctl restart todo-app`

**Issue: Authentication failing**
- Check: `SECRET_KEY` set correctly
- Check: Token expiration time (`ACCESS_TOKEN_EXPIRE_MINUTES`)
- Test: Register new user via `/docs`

**Issue: Database connection errors**
- Check: `DATABASE_URL` format
- Check: Database service running (`sudo systemctl status postgresql`)
- Check: Firewall rules (port 5432 for PostgreSQL)

---

## Success Criteria

Deployment is considered successful when:

✅ All 20 sections checked off
✅ All 3 AI features working in production
✅ Response times <3s (title/priority), <5s (summary)
✅ Error rate <5%
✅ No critical security issues
✅ Costs within budget projections
✅ Monitoring and alerting active
✅ Team trained and ready for on-call

---

**Deployment Date**: _______________
**Deployed By**: _______________
**Production URL**: _______________
**Rollback Deadline**: _______________ (typically 24-48 hours post-launch)

---

**Document Version**: 1.0
**Template Maintained By**: Engineering Team
**Review After Each Deployment**: Update checklist with lessons learned

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🐳 Docker &amp; Deployment</h1>
<blockquote>
<p><strong>Complete guide to containerization and deployment using Docker and Docker Compose</strong></p>
</blockquote>
<hr>
<h2>Docker Overview</h2>
<p><strong>Docker</strong> provides containerization for consistent environments across development, testing, and production.</p>
<p><strong>Files</strong>:</p>
<ul>
<li><code>Dockerfile</code> - Multi-stage build</li>
<li><code>docker-compose.yml</code> - Local development orchestration</li>
<li><code>.dockerignore</code> - Files to exclude from build</li>
</ul>
<hr>
<h2>Local Docker Development</h2>
<h3>Start All Services</h3>
<pre><code class="language-bash"># Build and start
docker-compose up -d --build

# Check status
docker-compose ps

# View logs
docker-compose logs -f api
</code></pre>
<h3>Services Running</h3>

Service | Port | Purpose
-- | -- | --
API | 8000 | FastAPI REST endpoints
Streamlit | 8501 | Web dashboard
PostgreSQL | 5432 | Database
PgAdmin | 5050 | Database UI


<h3>Access Services</h3>
<pre><code class="language-bash"># API Docs
curl http://localhost:8000/docs

# Dashboard
curl http://localhost:8501

# Database Admin (Login: admin@admin.com / admin)
curl http://localhost:5050
</code></pre>
<hr>
<h2>Dockerfile Structure</h2>
<h3>Multi-Stage Build</h3>
<pre><code class="language-dockerfile"># Stage 1: Builder
FROM python:3.12-slim as builder
WORKDIR /app
COPY . .
RUN pip install uv &amp;&amp; uv pip install .

# Stage 2: Runtime
FROM python:3.12-slim
WORKDIR /app
COPY --from=builder /app .
EXPOSE 8000
CMD ["uvicorn", "src.main_api:app", "--host", "0.0.0.0"]
</code></pre>
<p><strong>Advantages</strong>:</p>
<ul>
<li>✅ Smaller final image</li>
<li>✅ Faster builds</li>
<li>✅ Build dependencies excluded from runtime</li>
</ul>
<hr>
<h2>docker-compose.yml Configuration</h2>
<h3>Service Definition</h3>
<pre><code class="language-yaml">version: '3.8'

services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      DATABASE_URL: postgresql://postgres:postgres@postgres:5432/crypto_trading_bot
    depends_on:
      - postgres
    
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: crypto_trading_bot
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
  
  streamlit:
    build:
      context: .
      dockerfile: Dockerfile.streamlit
    ports:
      - "8501:8501"
    depends_on:
      - postgres

volumes:
  postgres_data:
</code></pre>
<hr>
<h2>Docker Commands</h2>
<h3>Build &amp; Start</h3>
<pre><code class="language-bash"># Build images
docker-compose build

# Start services
docker-compose up -d

# Start with rebuild
docker-compose up -d --build

# Start with logs (foreground)
docker-compose up
</code></pre>
<h3>Monitor &amp; Debug</h3>
<pre><code class="language-bash"># View logs for all services
docker-compose logs -f

# View logs for specific service
docker-compose logs -f api

# View last 50 lines
docker-compose logs --tail=50 api

# Logs with timestamps
docker-compose logs -f --timestamps
</code></pre>
<h3>Execute Commands</h3>
<pre><code class="language-bash"># Execute command in container
docker-compose exec api bash

# Run Python script
docker-compose exec api python script.py

# Run tests
docker-compose exec api pytest -v
</code></pre>
<h3>Stop &amp; Clean Up</h3>
<pre><code class="language-bash"># Stop services
docker-compose down

# Stop and remove volumes (⚠️ deletes data!)
docker-compose down -v

# Remove all containers
docker-compose down --remove-orphans

# Stop services without removing
docker-compose stop

# Start previously stopped services
docker-compose start
</code></pre>
<hr>
<h2>Production Deployment</h2>
<h3>Build Production Image</h3>
<pre><code class="language-bash">docker build -t crypto-trading-bot:1.0.0 .
</code></pre>
<h3>Tag for Registry</h3>
<p><strong>Docker Hub</strong>:</p>
<pre><code class="language-bash">docker tag crypto-trading-bot:1.0.0 username/crypto-trading-bot:1.0.0
docker push username/crypto-trading-bot:1.0.0
</code></pre>
<p><strong>Private Registry</strong>:</p>
<pre><code class="language-bash">docker tag crypto-trading-bot:1.0.0 registry.example.com/crypto-trading-bot:1.0.0
docker push registry.example.com/crypto-trading-bot:1.0.0
</code></pre>
<h3>Health Checks</h3>
<pre><code class="language-dockerfile">HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:8000/docs || exit 1
</code></pre>
<h3>Resource Limits</h3>
<pre><code class="language-yaml">services:
  api:
    deploy:
      resources:
        limits:
          memory: 512M
        reservations:
          memory: 256M
</code></pre>
<hr>
<h2>Volume Management</h2>
<h3>Named Volumes</h3>
<pre><code class="language-bash"># Create named volume
docker volume create crypto_data

# Use in container
docker run -v crypto_data:/app/data crypto-trading-bot

# List volumes
docker volume ls

# Inspect volume
docker volume inspect crypto_data
</code></pre>
<h3>Backup &amp; Restore</h3>
<p><strong>Backup</strong>:</p>
<pre><code class="language-bash">docker run --rm -v crypto_data:/data -v $(pwd):/backup \
  alpine tar czf /backup/backup.tar.gz -C /data .
</code></pre>
<p><strong>Restore</strong>:</p>
<pre><code class="language-bash">docker run --rm -v crypto_data:/data -v $(pwd):/backup \
  alpine tar xzf /backup/backup.tar.gz -C /data
</code></pre>
<hr>
<h2>Network Configuration</h2>
<h3>Access from Host</h3>
<p>Services are accessible at:</p>
<ul>
<li>API: <code>http://localhost:8000</code></li>
<li>Dashboard: <code>http://localhost:8501</code></li>
<li>Database: <code>localhost:5432</code></li>
</ul>
<h3>Inter-Service Communication</h3>
<p>Services can communicate using service names:</p>
<pre><code class="language-python"># From api container
database_url = "postgresql://postgres:password@postgres:5432/crypto_trading_bot"
</code></pre>
<hr>
<h2>Troubleshooting Docker</h2>
<h3>Container Won't Start</h3>
<pre><code class="language-bash"># Check logs
docker-compose logs api

# Verify image built correctly
docker images | grep crypto

# Check for port conflicts
lsof -i :8000
</code></pre>
<h3>Database Connection Issues</h3>
<pre><code class="language-bash"># Check PostgreSQL logs
docker-compose logs postgres

# Test connection inside container
docker-compose exec postgres psql -U postgres -d crypto_trading_bot -c "SELECT 1;"

# Restart database
docker-compose restart postgres
</code></pre>
<h3>High Memory Usage</h3>
<pre><code class="language-bash"># Check container memory
docker stats

# View memory limits
docker inspect crypto_postgres | grep -i memory

# Restart container
docker-compose restart api
</code></pre>
<h3>Permission Issues</h3>
<pre><code class="language-bash"># Fix volume permissions
sudo chown -R 1000:1000 /path/to/volume

# Or run with specific user
docker-compose exec --user root api chmod -R 755 /app
</code></pre>
<hr>
<h2>Best Practices</h2>
<h3>DO ✅</h3>
<ul>
<li>✅ Use named volumes for persistent data</li>
<li>✅ Set resource limits in production</li>
<li>✅ Use health checks</li>
<li>✅ Tag images with version numbers</li>
<li>✅ Keep images small (multi-stage builds)</li>
<li>✅ Use environment variables for configuration</li>
<li>✅ Log to stdout/stderr</li>
<li>✅ Use Alpine base images (smaller)</li>
</ul>
<h3>DON'T ❌</h3>
<ul>
<li>❌ Run containers as root</li>
<li>❌ Store secrets in Dockerfile</li>
<li>❌ Use latest tag in production</li>
<li>❌ Run too many services in one container</li>
<li>❌ Hardcode configuration values</li>
<li>❌ Mount volumes without read-only where possible</li>
<li>❌ Ignore log output</li>
<li>❌ Skip health checks</li>
</ul>
<hr>
<h2>🔗 Related Pages</h2>
<ul>
<li><strong><a href="https:Local Development Guide</a></strong> - Development setup</li>
<li><strong><a href="https:Infrastructure &amp; CI/CD</a></strong> - Full infrastructure</li>
<li><strong><a href="https:Monitoring &amp; Logging</a></strong> - Docker logging</li>
</ul>
<hr>
<p><strong>Last Updated</strong>: February 19, 2026<br>
<strong>Status</strong>: Production Ready<br>
<strong>Docker Version</strong>: Compose v2+<br>
<strong>Python Version</strong>: 3.12+</p>
<p>✅ Production-ready Docker containerization</p></body></html><!--EndFragment-->
</body>
</html># 🐳 Docker & Deployment

> **Complete guide to containerization and deployment using Docker and Docker Compose**

---

## Docker Overview

**Docker** provides containerization for consistent environments across development, testing, and production.

**Files**:
- `Dockerfile` - Multi-stage build
- `docker-compose.yml` - Local development orchestration
- `.dockerignore` - Files to exclude from build

---

## Local Docker Development

### Start All Services

```bash
# Build and start
docker-compose up -d --build

# Check status
docker-compose ps

# View logs
docker-compose logs -f api
```

### Services Running

| Service | Port | Purpose |
|---------|------|---------|
| **API** | 8000 | FastAPI REST endpoints |
| **Streamlit** | 8501 | Web dashboard |
| **PostgreSQL** | 5432 | Database |
| **PgAdmin** | 5050 | Database UI |

### Access Services

```bash
# API Docs
curl http://localhost:8000/docs

# Dashboard
curl http://localhost:8501

# Database Admin (Login: admin@admin.com / admin)
curl http://localhost:5050
```

---

## Dockerfile Structure

### Multi-Stage Build

```dockerfile
# Stage 1: Builder
FROM python:3.12-slim as builder
WORKDIR /app
COPY . .
RUN pip install uv && uv pip install .

# Stage 2: Runtime
FROM python:3.12-slim
WORKDIR /app
COPY --from=builder /app .
EXPOSE 8000
CMD ["uvicorn", "src.main_api:app", "--host", "0.0.0.0"]
```

**Advantages**:
- ✅ Smaller final image
- ✅ Faster builds
- ✅ Build dependencies excluded from runtime

---

## docker-compose.yml Configuration

### Service Definition

```yaml
version: '3.8'

services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      DATABASE_URL: postgresql://postgres:postgres@postgres:5432/crypto_trading_bot
    depends_on:
      - postgres
    
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: crypto_trading_bot
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
  
  streamlit:
    build:
      context: .
      dockerfile: Dockerfile.streamlit
    ports:
      - "8501:8501"
    depends_on:
      - postgres

volumes:
  postgres_data:
```

---

## Docker Commands

### Build & Start

```bash
# Build images
docker-compose build

# Start services
docker-compose up -d

# Start with rebuild
docker-compose up -d --build

# Start with logs (foreground)
docker-compose up
```

### Monitor & Debug

```bash
# View logs for all services
docker-compose logs -f

# View logs for specific service
docker-compose logs -f api

# View last 50 lines
docker-compose logs --tail=50 api

# Logs with timestamps
docker-compose logs -f --timestamps
```

### Execute Commands

```bash
# Execute command in container
docker-compose exec api bash

# Run Python script
docker-compose exec api python script.py

# Run tests
docker-compose exec api pytest -v
```

### Stop & Clean Up

```bash
# Stop services
docker-compose down

# Stop and remove volumes (⚠️ deletes data!)
docker-compose down -v

# Remove all containers
docker-compose down --remove-orphans

# Stop services without removing
docker-compose stop

# Start previously stopped services
docker-compose start
```

---

## Production Deployment

### Build Production Image

```bash
docker build -t crypto-trading-bot:1.0.0 .
```

### Tag for Registry

**Docker Hub**:

```bash
docker tag crypto-trading-bot:1.0.0 username/crypto-trading-bot:1.0.0
docker push username/crypto-trading-bot:1.0.0
```

**Private Registry**:

```bash
docker tag crypto-trading-bot:1.0.0 registry.example.com/crypto-trading-bot:1.0.0
docker push registry.example.com/crypto-trading-bot:1.0.0
```

### Health Checks

```dockerfile
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:8000/docs || exit 1
```

### Resource Limits

```yaml
services:
  api:
    deploy:
      resources:
        limits:
          memory: 512M
        reservations:
          memory: 256M
```

---

## Volume Management

### Named Volumes

```bash
# Create named volume
docker volume create crypto_data

# Use in container
docker run -v crypto_data:/app/data crypto-trading-bot

# List volumes
docker volume ls

# Inspect volume
docker volume inspect crypto_data
```

### Backup & Restore

**Backup**:

```bash
docker run --rm -v crypto_data:/data -v $(pwd):/backup \
  alpine tar czf /backup/backup.tar.gz -C /data .
```

**Restore**:

```bash
docker run --rm -v crypto_data:/data -v $(pwd):/backup \
  alpine tar xzf /backup/backup.tar.gz -C /data
```

---

## Network Configuration

### Access from Host

Services are accessible at:
- API: `http://localhost:8000`
- Dashboard: `http://localhost:8501`
- Database: `localhost:5432`

### Inter-Service Communication

Services can communicate using service names:

```python
# From api container
database_url = "postgresql://postgres:password@postgres:5432/crypto_trading_bot"
```

---

## Troubleshooting Docker

### Container Won't Start

```bash
# Check logs
docker-compose logs api

# Verify image built correctly
docker images | grep crypto

# Check for port conflicts
lsof -i :8000
```

### Database Connection Issues

```bash
# Check PostgreSQL logs
docker-compose logs postgres

# Test connection inside container
docker-compose exec postgres psql -U postgres -d crypto_trading_bot -c "SELECT 1;"

# Restart database
docker-compose restart postgres
```

### High Memory Usage

```bash
# Check container memory
docker stats

# View memory limits
docker inspect crypto_postgres | grep -i memory

# Restart container
docker-compose restart api
```

### Permission Issues

```bash
# Fix volume permissions
sudo chown -R 1000:1000 /path/to/volume

# Or run with specific user
docker-compose exec --user root api chmod -R 755 /app
```

---

## Best Practices

### DO ✅

- ✅ Use named volumes for persistent data
- ✅ Set resource limits in production
- ✅ Use health checks
- ✅ Tag images with version numbers
- ✅ Keep images small (multi-stage builds)
- ✅ Use environment variables for configuration
- ✅ Log to stdout/stderr
- ✅ Use Alpine base images (smaller)

### DON'T ❌

- ❌ Run containers as root
- ❌ Store secrets in Dockerfile
- ❌ Use latest tag in production
- ❌ Run too many services in one container
- ❌ Hardcode configuration values
- ❌ Mount volumes without read-only where possible
- ❌ Ignore log output
- ❌ Skip health checks

---

## 🔗 Related Pages

- **[[Local Development Guide]](local-development-guide)** - Development setup
- **[[Infrastructure & CI/CD]](infrastructure-cicd-complete)** - Full infrastructure
- **[[Monitoring & Logging]](monitoring-logging)** - Docker logging

---

**Last Updated**: February 2026  
**Status**: Production Ready  
**Docker Version**: Compose v2+  
**Python Version**: 3.12+

✅ Production-ready Docker containerization
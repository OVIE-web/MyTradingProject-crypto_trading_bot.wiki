# 🛠️ Troubleshooting

> **Solutions to common issues and problems**

---

## Table of Contents

- [[Installation & Setup]](#installation--setup)
- [[Database Issues]](#database-issues)
- [[API & Backend]](#api--backend)
- [[Trading & Models]](#trading--models)
- [[Docker Issues]](#docker-issues)
- [[Testing Issues]](#testing-issues)
- [[Logging & Debugging]](#logging--debugging)

---

## Installation & Setup

### Python Version Mismatch

**Error**: `Python 3.10 is not supported. Please use Python 3.12+`

**Solution**:
```bash
# Check current version
python --version

# Install Python 3.12
# macOS: brew install python@3.12
# Windows: Download from python.org
# Linux: sudo apt-get install python3.12

# Use specific version
uv venv --python <version>
source .venv/bin/activate Windows .venv\Scripts\activate
```

---

### Virtual Environment Not Activated

**Error**: `ModuleNotFoundError: No module named 'fastapi'`

**Solution**:
```bash
# Check if activated (should see (.venv) in terminal)
which python

# If not in .venv path, activate:
source .venv/bin/activate  # macOS/Linux
# or
.venv\Scripts\activate     # Windows
```

---

### Dependencies Installation Fails

**Error**: `ERROR: Could not find a version that satisfies the requirement`

**Solution**:
```bash
# Upgrade pip
pip install --upgrade pip

# Clear cache
pip cache purge

# Reinstall dependencies
uv pip install -e ".[dev]"

# Or reinstall from scratch
rm -rf .venv
python -m venv .venv
source .venv/bin/activate
pip install uv
uv pip install -e ".[dev]"
```

---

### UV Installation Issues

**Error**: `command not found: uv`

**Solution**:
```bash
# Install UV
pip install uv

# Verify
uv --version

# If still not found, use full path
~/.local/bin/uv pip install -e ".[dev]"
```

---

## Database Issues

### Database Connection Refused

**Error**: `FATAL: password authentication failed for user "postgres"`

**Solution**:
```bash
# Check PostgreSQL is running
docker-compose ps postgres

# If not running, start it
docker-compose up -d postgres

# Wait for it to be ready
docker-compose logs postgres

# Verify connection
psql -h localhost -U postgres -d trading -c "SELECT 1;"

# Check .env file
cat .env | grep DATABASE_URL
# Should be: postgresql://postgres:password@localhost:5432/crypto_trading_bot
```

---

### Database Does Not Exist

**Error**: `FATAL: database "crypto_trading_bot" does not exist`

**Solution**:
```bash
# Create database
docker-compose exec postgres psql -U postgres -c "CREATE DATABASE crypto_trading_bot;"

# Or delete volume and restart (loses data)
docker-compose down -v
docker-compose up -d postgres

# Initialize database
python src/db.py
```

---

### Connection Timeout

**Error**: `timeout expired`

**Solution**:
```bash
# Check if PostgreSQL is running
docker-compose ps

# Check logs
docker-compose logs postgres

# Restart PostgreSQL
docker-compose restart postgres

# Wait 10 seconds
sleep 10

# Test connection again
psql -h localhost -U postgres -c "SELECT 1;"
```

---

### Migrations/Schema Issues

**Error**: `table already exists` or `column does not exist`

**Solution**:
```bash
# Drop all tables (⚠️ deletes data!)
docker-compose exec postgres psql -U postgres -d crypto_trading_bot -c "DROP SCHEMA public CASCADE; CREATE SCHEMA public;"

# Reinitialize
python src/db.py
```

---

## API & Backend

### Port Already in Use

**Error**: `Address already in use: ('0.0.0.0', 8000)`

**Solution**:
```bash
# Find process on port 8000
lsof -i :8000

# Kill process
kill -9 <PID>

# Or change port in .env
export PORT=8001
uvicorn src.main_api:app --host 0.0.0.0 --port 8001
```

---

### API Not Responding

**Error**: `Connection refused` when accessing http://localhost:8000

**Solution**:
```bash
# Check if API is running
curl http://localhost:8000/docs

# If not, start it
uv run python src/main_api.py

# Check logs for errors
docker-compose logs -f api

# Verify host binding
netstat -tuln | grep 8000

# Try with verbose output
uv run python src/main_api.py --reload
```

---

### Import Errors in FastAPI

**Error**: `ModuleNotFoundError: No module named 'src.routers'`

**Solution**:
```bash
# Check file structure
ls -la src/routers/

# Ensure __init__.py exists
touch src/routers/__init__.py

# Reinstall in development mode
uv pip install -e .

# Check PYTHONPATH
export PYTHONPATH="${PYTHONPATH}:$(pwd)"
```

---

### Endpoint Returns 500 Error

**Error**: `500 Internal Server Error`

**Solution**:
```bash
# Check API logs
docker-compose logs -f api

# Run with verbose logging
export LOG_LEVEL=DEBUG
uv run python src/main_api.py

# Check if database is connected
python -c "from src.db import SessionLocal; db = SessionLocal(); print(db.execute('SELECT 1'))"

# Test endpoint directly
curl -X POST http://localhost:8000/predict -H "Content-Type: application/json" -d '{"features": [1,2,3]}'
```

---

## Trading & Models

### Model Not Found

**Error**: `FileNotFoundError: src/models/xgboost_model.json`

**Solution**:
```bash
# Train a new model
python src/model_manager.py

# Or from tests
uv run pytest tests/test_train_only.py -v

# Check if model exists
ls -la src/models/

# Create models directory
mkdir -p src/models
```

---

### Insufficient Balance Error

**Error**: `InsufficientBalance: Not enough balance for this trade`

**Solution**:
```bash
# This is expected in backtesting
# Set higher INITIAL_BALANCE in .env
export INITIAL_BALANCE=50000.0

# Or use testnet
export BINANCE_TESTNET=true
```

---

### API Key Errors

**Error**: `Invalid API key` or `API-key format invalid`

**Solution**:
```bash
# Check .env file
cat .env | grep BINANCE

# Verify key format
echo $BINANCE_API_KEY

# If wrong, update on Binance
# https://www.binance.com/en/account/api-management

# Verify restricted to correct IP
# Go to Binance API settings and check IP restrictions

# Test connection
python -c "
from src.binance_manager import BinanceManager
b = BinanceManager()
print(b.ping())
"
```

---

### Model Predictions Unreliable

**Error**: Low accuracy or wrong signals

**Solution**:
```bash
# Check features are calculated correctly
uv run pytest tests/test_feature_engineer.py -v

# Verify training data
python -c "
from src.data_loader import load_and_preprocess_data
data = load_and_preprocess_data('data.csv')
print(data.describe())
"

# Retrain model with more data
python src/model_manager.py

# Check model accuracy
uv run pytest tests/test_train_only.py -v
```

---

## Docker Issues

### Container Won't Start

**Error**: `docker-compose up` fails

**Solution**:
```bash
# Check logs
docker-compose logs

# Rebuild images
docker-compose down
docker-compose up -d --build

# Check for port conflicts
lsof -i :8000
lsof -i :5432
lsof -i :8501

# Check disk space
docker system df
```

---

### Out of Memory

**Error**: `Container killed` or `Killed OOMKilled`

**Solution**:
```bash
# Check memory usage
docker stats

# Limit memory in docker-compose.yml
services:
  api:
    deploy:
      resources:
        limits:
          memory: 512M

# Restart with limits
docker-compose down
docker-compose up -d
```

---

### Volume Permission Issues

**Error**: `permission denied` when accessing volume

**Solution**:
```bash
# Fix permissions
sudo chown -R 1000:1000 /path/to/volume

# Or run as specific user
docker-compose exec --user root api chmod -R 755 /app
```

---

### Logs Not Appearing

**Error**: `docker-compose logs` shows nothing

**Solution**:
```bash
# Check logs with more output
docker-compose logs --tail=100

# Follow logs in real-time
docker-compose logs -f

# Check specific service
docker-compose logs api

# Check container status
docker-compose ps
```

---

## Testing Issues

### Tests Fail with Database Error

**Error**: `Connection refused` during tests

**Solution**:
```bash
# Start PostgreSQL first
docker-compose up -d postgres

# Wait for it to be ready
sleep 10

# Run tests
uv run pytest -v

# Or run with verbose database logs
docker-compose logs postgres
```

---

### Test Timeout

**Error**: `timeout: timed out after 10.00s`

**Solution**:
```bash
# Increase timeout
pytest --timeout=30 tests/

# Run specific test
uv run pytest tests/test_settings.py::test_function -v

# Skip slow tests
uv run pytest -m "not slow" -v
```

---

### Coverage Report Issues

**Error**: `coverage: can't find '...' to match`

**Solution**:
```bash
# Clear cache
rm -rf .coverage .pytest_cache

# Regenerate coverage
uv run pytest --cov=src --cov-report=html

# View report
open htmlcov/index.html
```

---

### Tests Pass Locally but Fail in CI

**Error**: Tests pass with `uv run pytest` but fail in GitHub Actions

**Solution**:
```bash
# Check Python version
python --version  # Should be 3.12+

# Run tests exactly as CI does
uv run pytest -v --cov=src --cov-report=xml

# Check for environment-specific issues
echo $DATABASE_URL
echo $BINANCE_API_KEY

# Run in clean environment
rm -rf .venv
python -m venv .venv
source .venv/bin/activate
pip install uv
uv pip install -e ".[dev]"
uv run pytest -v
```

---

## Logging & Debugging

### No Logs Appearing

**Error**: Nothing printed or logged

**Solution**:
```bash
# Check LOG_LEVEL
export LOG_LEVEL=DEBUG

# Restart application
uv run python src/main_api.py

# Check if logging is configured
grep -r "logging" src/settings.py

# Add debug logging
import logging
logging.basicConfig(level=logging.DEBUG)
logger = logging.getLogger(__name__)
logger.debug("This should appear")
```

---

### Too Many Logs

**Error**: Console flooded with debug messages

**Solution**:
```bash
# Change log level
export LOG_LEVEL=INFO

# Or ERROR for production
export LOG_LEVEL=ERROR

# Restart application
uv run python src/main_api.py
```

---

### Secrets in Logs

**Error**: API keys or passwords visible in logs

**Solution**:
```python
# ❌ Wrong
logger.info(f"API Key: {api_key}")

# ✅ Right
logger.info(f"API Key: {api_key[:8]}...***")
logger.info("Connected to Binance API")
```

---

### Can't Find Log Files

**Error**: `No such file or directory` when looking for logs

**Solution**:
```bash
# Docker logs
docker-compose logs api

# Check if log file configured
grep -r "log_file" src/

# Create log directory
mkdir -p logs

# Check permissions
ls -la logs/
```

---

## Streamlit Dashboard Issues

### Port 8501 in Use

**Error**: `Port 8501 is already in use`

**Solution**:
```bash
# Kill process on port 8501
lsof -i :8501
kill -9 <PID>

# Or use different port
streamlit run src/streamlit_app.py --server.port=8502
```

---

### Dashboard Not Loading

**Error**: Blank page or `This app has gone to heaven`

**Solution**:
```bash
# Check Streamlit logs
streamlit run src/streamlit_app.py --logger.level=debug

# Check database connection
python -c "from src.db import SessionLocal; db = SessionLocal(); print(db.execute('SELECT 1'))"

# Restart Streamlit
# Press Ctrl+C and restart
streamlit run src/streamlit_app.py
```

---

## General Troubleshooting Steps

### 1. Check Environment

```bash
python --version     # 3.12+?
git --version       # Latest?
docker --version    # Latest?
uv --version        # Installed?
```

### 2. Check Configuration

```bash
cat .env            # All required variables?
echo $DATABASE_URL  # Correct?
echo $BINANCE_API_KEY  # Set?
```

### 3. Check Services

```bash
docker-compose ps   # All running?
docker-compose logs # Any errors?
curl http://localhost:8000/docs  # API responding?
```

### 4. Check Logs

```bash
docker-compose logs -f  # Real-time logs
docker-compose logs api # API logs
docker-compose logs postgres  # Database logs
```

### 5. Restart Everything

```bash
docker-compose down
docker-compose up -d --build
python src/db.py
uv run pytest -v
```

---

## Getting Help

**If issue persists**:

1. Check related wiki pages:
   - [[Local Development Guide]](local-development-guide)
   - [[Project Setup]](project-setup)
   - [[Docker & Deployment]](docker-deployment)

2. Search existing issues:
   - [[GitHub Issues](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/issues)](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/issues)

3. Open a new issue with:
   - Full error message
   - Steps to reproduce
   - Your environment (OS, Python version)
   - Logs and screenshots

4. Start a discussion:
   - [[GitHub Discussions](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/discussions)](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/discussions)

---

**Last Updated**: February  2026  
**Status**: Community-supported  
**Common Issues Covered**: 30+

✅ Comprehensive troubleshooting guide# 🛠️ Troubleshooting

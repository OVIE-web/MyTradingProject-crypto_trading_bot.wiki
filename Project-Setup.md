<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📦 Project Setup</h1>
<blockquote>
<p><strong>Complete guide to setting up the Crypto Trading Bot on your machine</strong></p>
</blockquote>
<hr>
<h2>Prerequisites</h2>
<p>Before you start, ensure you have the following installed:</p>
<h3>Required Software</h3>

Software | Version | Purpose | Link
-- | -- | -- | --
Python | 3.12+ | Core language | python.org
Git | 2.0+ | Version control | git-scm.com
Docker | 20.0+ | Containerization | docker.com
Docker Compose | 1.29+ | Service orchestration | Included with Docker Desktop
PostgreSQL | 13+ | Database (optional if using Docker) | postgresql.org


<hr>
<h2>🔗 Related Pages</h2>
<ul>
<li><a href="Roadmap</a> - Planned features and releases</li>
<li><a href=>Local Development Guide</a> - Development workflow</li>
<li><a href=>Testing Framework</a> - How to write tests</li>
<li><a href=>ML Pipeline</a> - How the trading logic works</li>
<li><a >Contributing Guide</a> - How to contribute</li>
</ul>
<hr>
<p><strong>Last Updated</strong>: February 19, 2026<br>
<strong>Status</strong>: Production Ready<br>
<strong>Current Version</strong>: v1.0.0-beta<br>
<strong>Support</strong>: Community-driven</p>
<p>✅ Setup verified and tested on: <strong>Windows 11, macOS 13+, Ubuntu 22.04</strong></p></body></html><!--EndFragment-->
</body>
</html># 📦 Project Setup

> **Complete guide to setting up the Crypto Trading Bot on your machine**

---

## Prerequisites

Before you start, ensure you have the following installed:

### Required Software

| Software | Version | Purpose | Link |
|----------|---------|---------|------|
| **Python** | 3.12+ | Core language | [[python.org](https://www.python.org/downloads/)](https://www.python.org/downloads/) |
| **Git** | 2.0+ | Version control | [[git-scm.com](https://git-scm.com/)](https://git-scm.com/) |
| **Docker** | 20.0+ | Containerization | [[docker.com](https://www.docker.com/products/docker-desktop)](https://www.docker.com/products/docker-desktop) |
| **Docker Compose** | 1.29+ | Service orchestration | Included with Docker Desktop |
| **PostgreSQL** | 13+ | Database (optional if using Docker) | [[postgresql.org](https://www.postgresql.org/download/)](https://www.postgresql.org/download/) |

### External Accounts

- **Binance Account** (free) - [[binance.com](https://www.binance.com/)](https://www.binance.com/)
- **Telegram Account** (optional) - For notifications

### Verify Installation

```bash
# Check Python
python --version
# Output: Python 3.12.x or higher

# Check Git
git --version
# Output: git version 2.x.x

# Check Docker
docker --version
# Output: Docker version 26.x.x or higher

# Check Docker Compose
docker-compose --version
# Output: Docker Compose version 2.x.x or higher
```

---

## 🚀 Quick Start with Docker (5 minutes)

**Recommended for**: Users who want to run the bot quickly without local Python setup.

### Step 1: Clone Repository

```bash
git clone https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot.git
cd MyTradingProject-crypto_trading_bot
```

**Verify**:
```bash
ls -la
# Should show: Dockerfile, docker-compose.yml, README.md, pyproject.toml, etc.
```

### Step 2: Copy Environment Configuration

```bash
cp .env.example .env
```

**File location**: Project root directory

### Step 3: Configure Environment Variables

Edit `.env` with your settings:

```bash
# Use your preferred editor
nano .env          # Linux/macOS
code .env          # VS Code
# or open it in any text editor
```

#### Minimum Required Variables

```env
# ==========================================
# BINANCE API CREDENTIALS
# ==========================================
BINANCE_API_KEY=your_api_key_here
BINANCE_API_SECRET=your_api_secret_here

# ==========================================
# DATABASE
# ==========================================
POSTGRES_USER=postgres
POSTGRES_PASSWORD=secure_password_123
POSTGRES_DB=crypto_trading_bot

# ==========================================
# TRADING CONFIGURATION
# ==========================================
INITIAL_BALANCE=10000.0
RISK_PERCENT=2.0

# ==========================================
# NOTIFICATIONS (Optional)
# ==========================================
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
TELEGRAM_CHAT_ID=your_telegram_chat_id

# ==========================================
# ENVIRONMENT
# ==========================================
ENVIRONMENT=development
LOG_LEVEL=INFO
```

**Key Points**:
- 🔐 Keep API secrets private - never commit `.env` to Git
- 💰 `INITIAL_BALANCE`: Simulated balance for trading (not real money required)
- ⚠️ `RISK_PERCENT`: Risk per trade (2% is conservative)
- 📱 Telegram tokens are optional

### Step 4: Start All Services

```bash
docker-compose up -d --build
```

**What this does**:
- Builds the Docker image from `Dockerfile`
- Starts PostgreSQL database
- Starts FastAPI backend (port 8000)
- Starts Streamlit dashboard (port 8501)
- Starts PgAdmin database UI (port 5050)

**Expected output**:
```
Creating crypto-postgres ... done
Creating crypto-api ... done
Creating crypto-streamlit ... done
Creating crypto-pgadmin ... done
```

### Step 5: Access Services

Once services are running, open in your browser:

| Service | URL | Purpose |
|---------|-----|---------|
| **API Documentation** | http://localhost:8000/docs | Interactive API explorer |
| **API (Redoc)** | http://localhost:8000/redoc | Alternative API docs |
| **Streamlit Dashboard** | http://localhost:8501 | Trading dashboard |
| **PgAdmin** | http://localhost:5050 | Database management |

**Default credentials**:
- PgAdmin email: `admin@admin.com`
- PgAdmin password: `admin`

### Step 6: Verify Setup

```bash
# Check all containers are running
docker-compose ps

# View logs
docker-compose logs -f api

# Test API endpoint
curl http://localhost:8000/docs
```

✅ **Setup Complete!** Your bot is now running.

---

## 💻 Local Development Setup (15 minutes)

**Recommended for**: Developers who want to modify code and contribute.

### Prerequisites Check

```bash
python --version      # Must be 3.12+
git --version        # Must be 2.0+
# For Windows users, check you can access bash/powershell
```

### Step 1: Clone Repository

```bash
git clone https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot.git
cd MyTradingProject-crypto_trading_bot
```

### Step 2: Create Virtual Environment

**macOS/Linux**:
```bash
uv venv
source .venv/bin/activate
```

**Windows (PowerShell)**:
```powershell
uv venv
.venv\Scripts\Activate.ps1
```

**Windows (Command Prompt)**:
```cmd
uv venv
.venv\Scripts\activate.bat
```

**Verify activation**:
```bash
which python  # Should show path to .venv
# or on Windows: where python
```

### Step 3: Install UV Package Manager

```bash
pip install --upgrade pip
pip install uv
```

**Verify**:
```bash
uv --version
# Output: uv 0.x.x
```

### Step 4: Install Project Dependencies

```bash
uv pip install -e ".[dev]"
```

**What this installs**:
- ✅ Base dependencies: FastAPI, Streamlit, XGBoost, pandas, numpy, etc.
- ✅ Dev dependencies: pytest, mypy, ruff, black, etc.
- ✅ Optional dependencies for development

**Installation time**: ~2-3 minutes on first run

**Verify**:
```bash
uv pip list | grep -E "fastapi|streamlit|xgboost"
# Should show versions of each
```

### Step 5: Configure Environment

```bash
cp .env.example .env
```

Edit `.env` (same as Docker setup):
```env
BINANCE_API_KEY=your_key
BINANCE_API_SECRET=your_secret
POSTGRES_USER=postgres
POSTGRES_PASSWORD=password
POSTGRES_DB=crypto_trading_bot
INITIAL_BALANCE=10000.0
RISK_PERCENT=2.0
TELEGRAM_BOT_TOKEN=your_token
TELEGRAM_CHAT_ID=your_id
ENVIRONMENT=development
LOG_LEVEL=DEBUG
```

### Step 6: Start PostgreSQL Database

**Option A: Use Docker (Recommended)**

```bash
docker run --name crypto-postgres \
  -e POSTGRES_PASSWORD=password \
  -e POSTGRES_DB=crypto_trading_bot \
  -p 5432:5432 \
  -d postgres:16-alpine
```

**Verify**:
```bash
docker ps | grep postgres
# Should show running container
```

**Option B: Use Local PostgreSQL**

```bash
# macOS (homebrew)
brew services start postgresql

# Linux (ubuntu/debian)
sudo systemctl start postgresql

# Windows
# Start PostgreSQL service from Services app
```

### Step 7: Initialize Database

```bash
python src/db.py
```

**What this does**:
- Creates PostgreSQL connection
- Creates `trades` table
- Sets up database schema

**Expected output**:
```
Connected to database
Creating tables...
Database initialized successfully
```

### Step 8: Run Tests

```bash
uv run python -m pytest -v
```

**Expected output**:
```
collected 60 items
tests/test_settings.py::test_get_env_missing_required PASSED
tests/test_data_loader.py::test_load_and_preprocess_data_success PASSED
...
==================== 59 passed, 1 skipped in 17.45s ====================
```

**If tests fail**:
- Ensure PostgreSQL is running: `docker ps`
- Check DATABASE_URL in `.env`
- View logs: `docker-compose logs postgres`

### Step 9: Start Development Services

**Terminal 1 - API Server**:
```bash
uv run python src/main_api.py
# Output: Uvicorn running on http://127.0.0.1:8000
```

**Terminal 2 - Streamlit Dashboard**:
```bash
streamlit run src/streamlit_app.py
# Output: You can now view your Streamlit app in your browser.
```

**Terminal 3 - Trading Bot** (optional):
```bash
uv run python src/bot_runner.py
# Output: Bot starting...
```

**Access in browser**:
- API: http://localhost:8000/docs
- Dashboard: http://localhost:8501

---

## 🔧 Configuration Reference

### Environment Variables Complete List

```env
# ==========================================
# BINANCE EXCHANGE
# ==========================================
BINANCE_API_KEY=                    # Your Binance API key
BINANCE_API_SECRET=                 # Your Binance API secret
BINANCE_TESTNET=false               # Use testnet for testing

# ==========================================
# TRADING PARAMETERS
# ==========================================
INITIAL_BALANCE=10000.0             # Starting balance (USD)
RISK_PERCENT=2.0                    # Risk per trade (%)
TRADING_PAIR=BTCUSDT               # Currently hardcoded, will be configurable in v1.1.0

# ==========================================
# DATABASE
# ==========================================
DATABASE_URL=postgresql://postgres:password@localhost:5432/crypto_trading_bot
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_USER=postgres
POSTGRES_PASSWORD=password
POSTGRES_DB=crypto_trading_bot

# ==========================================
# NOTIFICATIONS - TELEGRAM
# ==========================================
TELEGRAM_ENABLED=true
TELEGRAM_BOT_TOKEN=                 # Get from @BotFather
TELEGRAM_CHAT_ID=                   # Your Telegram chat ID

# ==========================================
# NOTIFICATIONS - EMAIL
# ==========================================
SMTP_ENABLED=false
SMTP_SERVER=smtp.gmail.com
SMTP_PORT=587
SMTP_USERNAME=your_email@gmail.com
SMTP_PASSWORD=your_app_password    # Use Gmail app password, not account password
EMAIL_FROM=your_email@gmail.com
EMAIL_TO=recipient@gmail.com

# ==========================================
# APPLICATION
# ==========================================
ENVIRONMENT=development             # development or production
DEBUG=true
LOG_LEVEL=DEBUG                    # DEBUG, INFO, WARNING, ERROR, CRITICAL

# ==========================================
# MODEL (Optional)
# ==========================================
MODEL_SAVE_PATH=src/models/xgboost_model.json
USE_MODEL_REGISTRY=false           # Set true to use PostgreSQL model registry
```

### Getting Binance API Keys

1. **Create account** at [[binance.com](https://www.binance.com/)](https://www.binance.com/)
2. **Go to** [[API Management](https://www.binance.com/en/account/api-management)](https://www.binance.com/en/account/api-management)
3. **Create New Key**:
   - Name: e.g., "Crypto Trading Bot"
   - Click "Create"
4. **Set Restrictions**:
   - Select "IP Restricted"
   - Add your IP address (or your VPS/cloud IP)
5. **Enable Trading**:
   - Check "Enable Futures" if planning to use futures
   - For now, just "Enable Reading" is fine
6. **Copy Credentials**:
   - Copy API Key
   - Click "Show" next to Secret Key and copy it
7. **Add to .env**:
   ```env
   BINANCE_API_KEY=your_api_key_here
   BINANCE_API_SECRET=your_api_secret_here
   ```

⚠️ **Security Warning**:
- Never commit `.env` to Git
- Never share your API secret
- Use IP restrictions on Binance
- Rotate keys periodically

### Getting Telegram Bot Token (Optional)

1. **Open Telegram** and search for `@BotFather`
2. **Send** `/newbot`
3. **Follow prompts**:
   - Choose bot name (e.g., "Crypto Trading Bot")
   - Choose username (must end with "bot")
4. **Copy token**:
   ```
   Use this token to access the HTTP API:
   123456789:ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefgh
   ```
5. **Add to .env**:
   ```env
   TELEGRAM_BOT_TOKEN=123456789:ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefgh
   TELEGRAM_CHAT_ID=your_telegram_id  # Send /start to bot to get this
   ```

6. **Get your Chat ID**:
   - Send `/start` to your bot
   - Check logs or use a service to find your Chat ID

---

## ✅ Verification Checklist

### Verify Installation

```bash
# 1. Check Python
python --version        # Should be 3.12+

# 2. Check dependencies installed
uv pip list | wc -l    # Should show 100+ packages

# 3. Check main packages
python -c "import fastapi; import streamlit; import xgboost; print('✅ All imports OK')"

# 4. Check database connectivity
python -c "from src.settings import settings; print(f'Database: {settings.database_url}')"

# 5. Run tests
uv run pytest tests/ -v --tb=short
```

### Verify Services (Docker)

```bash
# 1. Check containers running
docker-compose ps
# All services should show "Up"

# 2. Check API is responding
curl http://localhost:8000/docs

# 3. Check database
psql -h localhost -U postgres -d crypto_trading_bot -c "SELECT 1;" 

# 4. Check logs for errors
docker-compose logs --tail=50
```

### Verify Services (Local Development)

```bash
# 1. Check PostgreSQL running
psql --version
psql -h localhost -U postgres -d crypto_trading_bot -c "SELECT 1;"

# 2. Check API server (in terminal 1)
curl http://localhost:8000/docs

# 3. Check Streamlit (in terminal 2)
curl http://localhost:8501
```

---

## 🐛 Troubleshooting

### Common Issues & Solutions

| Issue | Symptoms | Solution |
|-------|----------|----------|
| **Python version wrong** | `Error: Python 3.12+ required` | Install Python 3.12+ from [[python.org](https://www.python.org/downloads/)](https://www.python.org/downloads/) |
| **Port 8000 in use** | `Address already in use` | `lsof -i :8000` then `kill -9 PID` or change port in config |
| **PostgreSQL not running** | `Connection refused` | `docker run -d postgres:16-alpine` or start local PostgreSQL |
| **Database connection fails** | `FATAL: password authentication failed` | Check POSTGRES_PASSWORD in .env matches running container |
| **Dependencies won't install** | `Error building wheel for package` | `pip install --upgrade pip setuptools wheel` then retry |
| **Tests fail randomly** | Some tests pass, some fail | Ensure PostgreSQL is fully running before tests |
| **API won't start** | `ModuleNotFoundError` | Verify venv activated: `which python` should show `.venv` path |
| **Streamlit not found** | `command not found: streamlit` | Reinstall: `uv pip install streamlit` |

### Getting Help

**Step 1**: Check [[Troubleshooting](https://claude.ai/chat/troubleshooting)](troubleshooting) wiki page

**Step 2**: Search [[GitHub Issues](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/issues)](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/issues)

**Step 3**: Open new issue with:
- Python version (`python --version`)
- OS (Windows/macOS/Linux)
- Error message (full traceback)
- Steps to reproduce

**Step 4**: Ask in [[GitHub Discussions](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/discussions)](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/discussions)

---

## 📚 Next Steps

### For First-Time Users ✨

- [x] Complete this setup guide
- [ ] Run tests: `uv run pytest -v`
- [ ] Explore API: http://localhost:8000/docs
- [ ] Visit dashboard: http://localhost:8501
- [ ] Read [[README.md](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot)](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot)
- [ ] Understand [[ML Pipeline](https://claude.ai/chat/ml-pipeline)](ml-pipeline)

### For Developers 👨‍💻

- [ ] Read [[Local Development Guide](https://claude.ai/chat/local-development-guide)](local-development-guide)
- [ ] Read [[Contributing Guide](https://claude.ai/chat/contributing-guide)](contributing-guide)
- [ ] Pick an [[issue to work on](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)
- [ ] Set up [[Testing Framework](https://claude.ai/chat/testing-framework)](testing-framework)
- [ ] Make your first contribution!

### For ML Engineers 🧠

- [ ] Study [[ML Pipeline](https://claude.ai/chat/ml-pipeline)](ml-pipeline)
- [ ] Explore [[Feature Engineering](https://claude.ai/chat/feature-engineering)](feature-engineering)
- [ ] Run [[Backtesting Engine](https://claude.ai/chat/backtester.py)](backtester.py)
- [ ] Train models locally
- [ ] Improve model accuracy

---

## 📖 Additional Resources

- **FastAPI**: [[Official Docs](https://fastapi.tiangolo.com/)](https://fastapi.tiangolo.com/)
- **Streamlit**: [[Official Docs](https://docs.streamlit.io/)](https://docs.streamlit.io/)
- **PostgreSQL**: [[Official Docs](https://www.postgresql.org/docs/)](https://www.postgresql.org/docs/)
- **Docker**: [[Official Docs](https://docs.docker.com/)](https://docs.docker.com/)
- **XGBoost**: [[Documentation](https://xgboost.readthedocs.io/)](https://xgboost.readthedocs.io/)
- **Python**: [[Style Guide (PEP 8)](https://pep8.org/)](https://pep8.org/)

---

## 🆘 Need Help?

**Platform** | **Best For** | **Link**
---|---|---
GitHub [Issues](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/issues) | Bug reports, feature requests | [Issues](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/issues)
GitHub [Discussions](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/discussions) | Questions, ideas, general chat | [Discussions](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/discussions)
Wiki | Documentation, guides, how-tos | [[Wiki Pages](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/wiki)](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/wiki)
Email | Direct contact | [[oviemsaniyo30@gmail.com](mailto:oviemsaniyo30@gmail.com)](mailto:oviemsaniyo30@gmail.com)

---

## 🔗 Related Pages

- [[Roadmap](https://claude.ai/chat/roadmap)](roadmap) - Planned features and releases
- [[Local Development Guide](https://claude.ai/chat/local-development-guide)](local-development-guide) - Development workflow
- [[Testing Framework](https://claude.ai/chat/testing-framework)](testing-framework) - How to write tests
- [[ML Pipeline](https://claude.ai/chat/ml-pipeline)](ml-pipeline) - How the trading logic works
- [[Contributing Guide](https://claude.ai/chat/contributing-guide)](contributing-guide) - How to contribute

---

**Last Updated**: February 2026  
**Status**: Production Ready  
**Current Version**: v1.0.0-beta  
**Support**: Community-driven

✅ Setup verified and tested on: **Windows 11, macOS 13+, Ubuntu 22.04**
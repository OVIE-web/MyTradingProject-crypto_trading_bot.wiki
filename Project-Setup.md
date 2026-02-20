<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📦 Project Setup</h1>
<p>Complete guide to setting up the Crypto Trading Bot on your machine.</p>
<hr>
<h2>Prerequisites</h2>
<p>Before you start, ensure you have:</p>
<ul>
<li><strong>Python 3.12+</strong> - Download from <a href="https://www.python.org/downloads/">python.org</a></li>
<li><strong>Git</strong> - Download from <a href="https://git-scm.com/">git-scm.com</a></li>
<li><strong>Docker &amp; Docker Compose</strong> - Download from <a href="https://www.docker.com/products/docker-desktop">docker.com</a></li>
<li><strong>PostgreSQL 13+</strong> - Download from <a href="https://www.postgresql.org/download/">postgresql.org</a> (or use Docker)</li>
<li><strong>Binance Account</strong> - Free account at <a href="https://www.binance.com/">binance.com</a></li>
</ul>
<p>Check versions:</p>
<pre><code class="language-bash">python --version          # Should be 3.12+
git --version            # Should be 2.0+
docker --version         # Should be 20.0+
docker-compose --version # Should be 1.29+
</code></pre>
<hr>
<h2>🚀 Quick Start (Docker)</h2>
<p>Fastest way to get running - no local setup needed!</p>
<h3>Step 1: Clone Repository</h3>
<pre><code class="language-bash">git clone https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot.git
cd MyTradingProject-crypto_trading_bot
</code></pre>
<h3>Step 2: Configure Environment</h3>
<pre><code class="language-bash">cp .env.example .env
# Edit .env with your settings
nano .env  # or use your preferred editor
</code></pre>
<p>Required environment variables:</p>
<pre><code class="language-env"># Binance API
BINANCE_API_KEY=your_key_here
BINANCE_API_SECRET=your_secret_here

# Database
POSTGRES_USER=postgres
POSTGRES_PASSWORD=secure_password
POSTGRES_DB=crypto_trading_bot

# Trading
INITIAL_BALANCE=10000.0
RISK_PERCENT=2.0

# Notifications
TELEGRAM_BOT_TOKEN=your_bot_token
TELEGRAM_CHAT_ID=your_chat_id
</code></pre>
<h3>Step 3: Start Services</h3>
<pre><code class="language-bash">docker-compose up -d --build
</code></pre>
<h3>Step 4: Access Services</h3>
<ul>
<li><strong>API Docs</strong>: http://localhost:8000/docs</li>
<li><strong>Dashboard</strong>: http://localhost:8501</li>
<li><strong>Database Admin</strong>: http://localhost:5050 (PgAdmin)</li>
</ul>
<p>That's it! 🎉</p>
<hr>
<h2>💻 Local Development Setup</h2>
<p>For development work, set up a local Python environment.</p>
<h3>Step 1: Clone Repository</h3>
<pre><code class="language-bash">git clone https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot.git
cd MyTradingProject-crypto_trading_bot
</code></pre>
<h3>Step 2: Create Virtual Environment</h3>
<pre><code class="language-bash"> uv venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
</code></pre>
<h3>Step 3: Install UV</h3>
<pre><code class="language-bash">pip install uv
</code></pre>
<h3>Step 4: Install Dependencies</h3>
<pre><code class="language-bash">uv pip install -e ".[dev]"
</code></pre>
<p>This installs:</p>
<ul>
<li>Base dependencies (FastAPI, Streamlit, XGBoost, etc.)</li>
<li>Dev dependencies (pytest, mypy, ruff)</li>
</ul>
<h3>Step 5: Configure Environment</h3>
<pre><code class="language-bash">cp .env.example .env
# Edit .env file with your API keys
</code></pre>
<h3>Step 6: Start PostgreSQL</h3>
<pre><code class="language-bash"># Option A: Use Docker for database only
docker run --name crypto-postgres \
  -e POSTGRES_PASSWORD=password \
  -e POSTGRES_DB=crypto_bot_db \
  -p 5432:5432 \
  -d postgres:16-alpine

# Option B: Use local PostgreSQL installation
# Start your PostgreSQL service
</code></pre>
<h3>Step 7: Initialize Database</h3>
<pre><code class="language-bash">python src/db.py
</code></pre>
<h3>Step 8: Run Tests</h3>
<pre><code class="language-bash">uv run pytest -v
</code></pre>
<p>Should see: ✅ 59 passed, 1 skipped</p>
<h3>Step 9: Start Development</h3>
<pre><code class="language-bash"># Run API
uv run python src/main_api.py

# In another terminal, run Streamlit dashboard
streamlit run src/streamlit_app.py

# In another terminal, run trading bot
uv run python src/bot_runner.py
</code></pre>
<hr>
<h2>🔧 Configuration Details</h2>
<h3>.env File Explained</h3>
<pre><code class="language-env"># === EXCHANGE &amp; TRADING ===
BINANCE_API_KEY=your_api_key
BINANCE_API_SECRET=your_api_secret
INITIAL_BALANCE=10000          # Starting balance in USD
RISK_PERCENT=2.0               # Risk per trade (%)

# === DATABASE ===
DATABASE_URL=postgresql://postgres:password@localhost:5432/crypto_bot_db
POSTGRES_USER=postgres
POSTGRES_PASSWORD=your_password
POSTGRES_DB=crypto_trading_bot

# === NOTIFICATIONS ===
TELEGRAM_BOT_TOKEN=your_bot_token
TELEGRAM_CHAT_ID=your_chat_id
SMTP_SERVER=smtp.gmail.com
SMTP_PORT=587
EMAIL_USER=your_email@gmail.com
EMAIL_PASSWORD=your_app_password

# === ENVIRONMENT ===
ENVIRONMENT=development        # development, production
DEBUG=true
LOG_LEVEL=INFO
</code></pre>
<h3>Getting Binance API Keys</h3>
<ol>
<li>Go to <a href="https://www.binance.com/en/account/api-management">Binance API Management</a></li>
<li>Create New Key</li>
<li>Set restrictions to <strong>IP Restricted</strong></li>
<li>Copy <strong>API Key</strong> and <strong>Secret Key</strong></li>
<li>Add to .env file</li>
</ol>
<p>⚠️ <strong>Security</strong>: Never share your API secret!</p>
<h3>Getting Telegram Bot Token</h3>
<ol>
<li>Chat with <a href="https://t.me/botfather">@BotFather</a> on Telegram</li>
<li>Create new bot: <code>/newbot</code></li>
<li>Follow prompts to name your bot</li>
<li>Copy the token provided</li>
<li>Add to .env file</li>
</ol>
<hr>
<h2>✅ Verification</h2>
<h3>Verify Installation</h3>
<pre><code class="language-bash"># Check Python version
python --version

# Check dependencies
uv pip freeze | grep -E "fastapi|streamlit|xgboost"

# Check database connection
python -c "from sqlalchemy import create_engine; print('DB OK')"

# Run tests
uv run pytest --version
</code></pre>
<h3>Verify Services</h3>
<pre><code class="language-bash"># Check API
curl http://localhost:8000/docs

# Check Dashboard
curl http://localhost:8501

# Check Database
psql -h localhost -U postgres -d crypto_trading -c "SELECT 1;"
</code></pre>
<hr>
<h2>🐛 Troubleshooting</h2>

Issue | Solution
-- | --
Port already in use | Change port in .env or kill existing process
Database connection fails | Verify PostgreSQL is running, check .env
API keys invalid | Double-check API key and secret on Binance
Dependencies won't install | Try uv pip install --upgrade pip
Tests fail | Ensure PostgreSQL is running and DATABASE_URL is correct


<p>See: <strong><a href="https://claude.ai/chat/troubleshooting">Troubleshooting</a></strong> for more help.</p>
<hr>
<h2>📚 Next Steps</h2>
<h3>First Time Users</h3>
<ul>
<li>[ ] Complete this setup guide</li>
<li>[ ] Run tests to verify installation</li>
<li>[ ] Read <a href="https://claude.ai/chat/local-development-guide">Local Development Guide</a></li>
<li>[ ] Explore the API at http://localhost:8000/docs</li>
</ul>
<h3>Ready to Develop?</h3>
<ul>
<li>[ ] Create a feature branch: <code>git checkout -b feature/your-feature</code></li>
<li>[ ] Read <a href="https://claude.ai/chat/contributing-guide">Contributing Guide</a></li>
<li>[ ] Read <a href="https://claude.ai/chat/testing-framework">Testing Framework</a></li>
<li>[ ] Make your changes</li>
</ul>
<h3>Ready to Deploy?</h3>
<ul>
<li>[ ] Read <a href="https://claude.ai/chat/docker-deployment">Docker &amp; Deployment</a></li>
<li>[ ] Choose your cloud provider (GCP, AWS, Azure)</li>
<li>[ ] Follow deployment guide</li>
</ul>
<hr>
<h2>📖 Additional Resources</h2>
<ul>
<li><a href="https://fastapi.tiangolo.com/">FastAPI Documentation</a></li>
<li><a href="https://docs.streamlit.io/">Streamlit Documentation</a></li>
<li><a href="https://www.postgresql.org/docs/">PostgreSQL Documentation</a></li>
<li><a href="https://docs.docker.com/">Docker Documentation</a></li>
<li><a href="https://pep8.org/">Python Best Practices</a></li>
</ul>
<hr>
<h2>🆘 Need Help?</h2>
<ul>
<li><strong>Issues</strong>: <a href="https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/issues">GitHub Issues</a></li>
<li><strong>Discussions</strong>: <a href="https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/discussions">GitHub Discussions</a></li>
<li><strong>Email</strong>: oviemsaniyo30@gmail.com</li>
</ul>
<hr>
<p>Last updated: February 2026</p></body></html><!--EndFragment-->
</body>
</html># 📦 Project Setup

Complete guide to setting up the Crypto Trading Bot on your machine.

---

## Prerequisites

Before you start, ensure you have:

- **Python 3.12+** - Download from [[python.org](https://www.python.org/downloads/)](https://www.python.org/downloads/)
- **Git** - Download from [[git-scm.com](https://git-scm.com/)](https://git-scm.com/)
- **Docker & Docker Compose** - Download from [[docker.com](https://www.docker.com/products/docker-desktop)](https://www.docker.com/products/docker-desktop)
- **PostgreSQL 13+** - Download from [[postgresql.org](https://www.postgresql.org/download/)](https://www.postgresql.org/download/) (or use Docker)
- **Binance Account** - Free account at [[binance.com](https://www.binance.com/)](https://www.binance.com/)

Check versions:
```bash
python --version          # Should be 3.12+
git --version            # Should be 2.0+
docker --version         # Should be 20.0+
docker-compose --version # Should be 1.29+
```

---

## 🚀 Quick Start (Docker)

Fastest way to get running - no local setup needed!

### Step 1: Clone Repository
```bash
git clone https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot.git
cd MyTradingProject-crypto_trading_bot
```

### Step 2: Configure Environment
```bash
cp .env.example .env
# Edit .env with your settings
nano .env  # or use your preferred editor
```

Required environment variables:
```env
# Binance API
BINANCE_API_KEY=your_key_here
BINANCE_API_SECRET=your_secret_here

# Database
POSTGRES_USER=postgres
POSTGRES_PASSWORD=secure_password
POSTGRES_DB=crypto_bot_db

# Trading
INITIAL_BALANCE=10000.0
RISK_PERCENT=2.0

# Notifications
TELEGRAM_BOT_TOKEN=your_bot_token
TELEGRAM_CHAT_ID=your_chat_id
```

### Step 3: Start Services
```bash
docker-compose up -d --build
```

### Step 4: Access Services
- **API Docs**: http://localhost:8000/docs
- **Dashboard**: http://localhost:8501
- **Database Admin**: http://localhost:5050 (PgAdmin)

That's it! 🎉

---

## 💻 Local Development Setup

For development work, set up a local Python environment.

### Step 1: Clone Repository
```bash
git clone https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot.git
cd MyTradingProject-crypto_trading_bot
```

### Step 2: Create Virtual Environment
```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
```

### Step 3: Install UV
```bash
pip install uv
```

### Step 4: Install Dependencies
```bash
uv pip install -e ".[dev]"
```

This installs:
- Base dependencies (FastAPI, Streamlit, XGBoost, etc.)
- Dev dependencies (pytest, mypy, ruff)

### Step 5: Configure Environment
```bash
cp .env.example .env
# Edit .env file with your API keys
```

### Step 6: Start PostgreSQL
```bash
# Option A: Use Docker for database only
docker run --name crypto-postgres \
  -e POSTGRES_PASSWORD=password \
  -e POSTGRES_DB=crypto_bot_db \
  -p 5432:5432 \
  -d postgres:16-alpine

# Option B: Use local PostgreSQL installation
# Start your PostgreSQL service
```

### Step 7: Initialize Database
```bash
python src/db.py
```

### Step 8: Run Tests
```bash
uv run pytest -v
```

Should see: ✅ 59 passed, 1 skipped

### Step 9: Start Development
```bash
# Run API
uv run python src/main_api.py

# In another terminal, run Streamlit dashboard
streamlit run src/streamlit_app.py

# In another terminal, run trading bot
uv run python src/bot_runner.py
```

---

## 🔧 Configuration Details

### .env File Explained

```env
# === EXCHANGE & TRADING ===
BINANCE_API_KEY=your_api_key
BINANCE_API_SECRET=your_api_secret
INITIAL_BALANCE=10000          # Starting balance in USD
RISK_PERCENT=2.0               # Risk per trade (%)

# === DATABASE ===
DATABASE_URL=postgresql://postgres:password@localhost:5432/crypto_bot_db
POSTGRES_USER=postgres
POSTGRES_PASSWORD=your_password
POSTGRES_DB=crypto_bot_db

# === NOTIFICATIONS ===
TELEGRAM_BOT_TOKEN=your_bot_token
TELEGRAM_CHAT_ID=your_chat_id
SMTP_SERVER=smtp.gmail.com
SMTP_PORT=587
EMAIL_USER=your_email@gmail.com
EMAIL_PASSWORD=your_app_password

# === ENVIRONMENT ===
ENVIRONMENT=development        # development, production
DEBUG=true
LOG_LEVEL=INFO
```

### Getting Binance API Keys

1. Go to [[Binance API Management](https://www.binance.com/en/account/api-management)](https://www.binance.com/en/account/api-management)
2. Create New Key
3. Set restrictions to **IP Restricted**
4. Copy **API Key** and **Secret Key**
5. Add to .env file

⚠️ **Security**: Never share your API secret!

### Getting Telegram Bot Token

1. Chat with [[@BotFather](https://t.me/botfather)](https://t.me/botfather) on Telegram
2. Create new bot: `/newbot`
3. Follow prompts to name your bot
4. Copy the token provided
5. Add to .env file

---

## ✅ Verification

### Verify Installation

```bash
# Check Python version
python --version

# Check dependencies
uv pip freeze | grep -E "fastapi|streamlit|xgboost"

# Check database connection
python -c "from sqlalchemy import create_engine; print('DB OK')"

# Run tests
uv run pytest --version
```

### Verify Services

```bash
# Check API
curl http://localhost:8000/docs

# Check Dashboard
curl http://localhost:8501

# Check Database
psql -h localhost -U postgres -d crypto_bot_db -c "SELECT 1;"
```

---

## 🐛 Troubleshooting

| Issue | Solution |
|-------|----------|
| **Port already in use** | Change port in .env or kill existing process |
| **Database connection fails** | Verify PostgreSQL is running, check .env |
| **API keys invalid** | Double-check API key and secret on Binance |
| **Dependencies won't install** | Try `uv pip install --upgrade pip` |
| **Tests fail** | Ensure PostgreSQL is running and DATABASE_URL is correct |

See: **[[Troubleshooting](https://claude.ai/chat/troubleshooting)](troubleshooting)** for more help.

---

## 📚 Next Steps

### First Time Users
- [ ] Complete this setup guide
- [ ] Run tests to verify installation
- [ ] Read [[Local Development Guide](https://claude.ai/chat/local-development-guide)](local-development-guide)
- [ ] Explore the API at http://localhost:8000/docs

### Ready to Develop?
- [ ] Create a feature branch: `git checkout -b feature/your-feature`
- [ ] Read [[Contributing Guide](https://claude.ai/chat/contributing-guide)](contributing-guide)
- [ ] Read [[Testing Framework](https://claude.ai/chat/testing-framework)](testing-framework)
- [ ] Make your changes

### Ready to Deploy?
- [ ] Read [[Docker & Deployment](https://claude.ai/chat/docker-deployment)](docker-deployment)
- [ ] Choose your cloud provider (GCP, AWS, Azure)
- [ ] Follow deployment guide

---

## 📖 Additional Resources

- [[FastAPI Documentation](https://fastapi.tiangolo.com/)](https://fastapi.tiangolo.com/)
- [[Streamlit Documentation](https://docs.streamlit.io/)](https://docs.streamlit.io/)
- [[PostgreSQL Documentation](https://www.postgresql.org/docs/)](https://www.postgresql.org/docs/)
- [[Docker Documentation](https://docs.docker.com/)](https://docs.docker.com/)
- [[Python Best Practices](https://pep8.org/)](https://pep8.org/)

---

## 🆘 Need Help?

- **Issues**: [[GitHub Issues](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/issues)](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/issues)
- **Discussions**: [[GitHub Discussions](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/discussions)](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/discussions)
- **Email**: oviemsaniyo30@gmail.com

---

Last updated: February 2026
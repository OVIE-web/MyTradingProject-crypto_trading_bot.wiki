<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🤖 Crypto Trading Bot Wiki</h1>
<p>Welcome to the <strong>Crypto Trading Bot</strong> documentation hub! This wiki contains comprehensive guides for setup, development, deployment, and troubleshooting.</p>
<hr>
<h2>📚 Quick Navigation</h2>
<h3>🏠 Overview &amp; Getting Started</h3>
<ul>
<li><strong><a href="https://claude.ai/chat/home">Home</a></strong> - You are here</li>
<li><strong><a href="https://claude.ai/chat/roadmap">Roadmap</a></strong> - Future features and improvements</li>
<li><strong><a href="https://claude.ai/chat/project-setup">Project Setup</a></strong> - Initial installation and configuration</li>
</ul>
<h3>🤖 Machine Learning System</h3>
<ul>
<li><strong><a href="https://claude.ai/chat/model-registry">Model Registry</a></strong> - Managing trained models</li>
<li><strong><a href="https://claude.ai/chat/ml-pipeline">ML Pipeline</a></strong> - End-to-end machine learning workflow</li>
<li><strong><a href="https://claude.ai/chat/feature-engineering">Feature Engineering</a></strong> - Technical indicators and data processing</li>
<li><strong><a href="https://claude.ai/chat/model-training">Model Training</a></strong> - XGBoost training and optimization</li>
<li><strong><a href="https://claude.ai/chat/predictions-evaluation">Predictions &amp; Evaluation</a></strong> - Making predictions and evaluating performance</li>
</ul>
<h3>💬 Notification System</h3>
<ul>
<li><strong><a href="https://claude.ai/chat/telegram-alerts">Telegram Alerts</a></strong> - Real-time trade notifications</li>
<li><strong><a href="https://claude.ai/chat/email-alerts">Email Alerts</a></strong> - Email notification configuration</li>
<li><strong><a href="https://claude.ai/chat/unified-notifier">Unified Notifier</a></strong> - Coordinating multiple notification channels</li>
</ul>
<h3>⚙️ Infrastructure &amp; CI/CD</h3>
<ul>
<li><strong><a href="https://claude.ai/chat/github-actions-cicd">GitHub Actions CI/CD</a></strong> - Automated testing and deployment</li>
<li><strong><a href="https://claude.ai/chat/linting-code-quality">Linting &amp; Code Quality</a></strong> - Ruff, MyPy, and formatting standards</li>
<li><strong><a href="https://claude.ai/chat/dependency-management">Dependency Management</a></strong> - Managing Python packages with UV</li>
<li><strong><a href="https://claude.ai/chat/postgresql-model-registry">PostgreSQL Model Registry</a></strong> - Database setup and migrations</li>
<li><strong><a href="https://claude.ai/chat/secrets-management">Secrets Management</a></strong> - Secure API key handling</li>
</ul>
<h3>🧑‍💻 Development</h3>
<ul>
<li><strong><a href="https://claude.ai/chat/local-development-guide">Local Development Guide</a></strong> - Setting up your development environment</li>
<li><strong><a href="https://claude.ai/chat/testing-framework">Testing Framework</a></strong> - Writing and running tests with Pytest</li>
<li><strong><a href="https://claude.ai/chat/docker-deployment">Docker &amp; Deployment</a></strong> - Containerization and cloud deployment</li>
<li><strong><a href="https://claude.ai/chat/monitoring-logging">Monitoring &amp; Logging</a></strong> - Application monitoring and debugging</li>
</ul>
<h3>📄 Documentation</h3>
<ul>
<li><strong><a href="https://claude.ai/chat/api-reference-fastapi">API Reference (FastAPI)</a></strong> - REST API endpoints and schemas</li>
<li><strong><a href="https://claude.ai/chat/configuration-reference">Configuration Reference</a></strong> - Environment variables and settings</li>
<li><strong><a href="https://claude.ai/chat/error-handling">Error Handling</a></strong> - Exception handling and troubleshooting</li>
<li><strong><a href="https://claude.ai/chat/contributing-guide">Contributing Guide</a></strong> - How to contribute to the project</li>
<li><strong><a href="https://claude.ai/chat/license">License</a></strong> - MIT License information</li>
</ul>
<h3>💡 Extras</h3>
<ul>
<li><strong><a href="https://claude.ai/chat/troubleshooting">Troubleshooting</a></strong> - Common issues and solutions</li>
<li><strong><a href="https://claude.ai/chat/future-improvements">Future Improvements</a></strong> - Planned enhancements</li>
<li><strong><a href="https://claude.ai/chat/changelog">Changelog</a></strong> - Release history and updates</li>
</ul>
<hr>
<h2>🚀 Quick Start</h2>
<h3>For Users</h3>
<p>Want to run the trading bot?</p>
<pre><code class="language-bash"># Clone the repository
git clone https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot.git
cd MyTradingProject-crypto_trading_bot

# Start with Docker
docker-compose up -d --build

# Access the dashboard
# Streamlit: http://localhost:8501
# API Docs: http://localhost:8000/docs
</code></pre>
<p>See: <strong><a href="https://claude.ai/chat/project-setup">Project Setup</a></strong> for detailed instructions.</p>
<h3>For Developers</h3>
<p>Want to contribute?</p>
<pre><code class="language-bash"># Setup development environment
python -m venv .venv
source .venv/bin/activate
pip install uv
uv pip install -e ".[dev]"

# Run tests
uv run pytest -v

# Start developing
# See: Local Development Guide
</code></pre>
<p>See: <strong><a href="https://claude.ai/chat/local-development-guide">Local Development Guide</a></strong> for setup.</p>
<h3>For ML Engineers</h3>
<p>Want to work with models?</p>
<ul>
<li><strong><a href="https://claude.ai/chat/ml-pipeline">ML Pipeline</a></strong> - Complete workflow overview</li>
<li><strong><a href="https://claude.ai/chat/feature-engineering">Feature Engineering</a></strong> - Indicator calculations</li>
<li><strong><a href="https://claude.ai/chat/model-training">Model Training</a></strong> - Training XGBoost models</li>
<li><strong><a href="https://claude.ai/chat/predictions-evaluation">Predictions &amp; Evaluation</a></strong> - Making predictions</li>
</ul>
<hr>
<h2>📊 Project Overview</h2>
<h3>What is the Crypto Trading Bot?</h3>
<p>The <strong>Crypto Trading Bot</strong> is a production-ready cryptocurrency trading automation system that combines:</p>
<ul>
<li><strong>Real-time Market Analysis</strong> - Fetches OHLCV data from Binance</li>
<li><strong>Machine Learning</strong> - XGBoost models for trade signal prediction</li>
<li><strong>Technical Analysis</strong> - RSI, MACD, Bollinger Bands indicators</li>
<li><strong>Automated Trading</strong> - Market order execution on Binance</li>
<li><strong>Portfolio Management</strong> - Real-time balance and position tracking</li>
<li><strong>Notifications</strong> - Telegram and email alerts for trades</li>
<li><strong>Web Dashboard</strong> - Streamlit UI for monitoring</li>
<li><strong>REST API</strong> - FastAPI backend for integration</li>
</ul>
<h3>Key Statistics</h3>

Metric | Value
-- | --
Python Version | 3.12+
Tests | 59 passing, 1 skipped
Coverage | 45.44%
Type Checking | 100% mypy compliant
Code Quality | 100% ruff compliant
Database | PostgreSQL 16
ML Framework | XGBoost
Web Framework | FastAPI
Dashboard | Streamlit
Commits | 211
Version | v1.0.0-beta


<p>See: <strong><a href="https://claude.ai/chat/roadmap">Roadmap</a></strong> for full details.</p>
<hr>
<h2>⚡ Performance Metrics</h2>
<ul>
<li><strong>API Response</strong>: &lt; 200ms average</li>
<li><strong>Trade Execution</strong>: ≤ 500ms order placement</li>
<li><strong>Data Processing</strong>: 100+ instruments/minute</li>
<li><strong>Model Inference</strong>: &lt; 50ms per prediction</li>
<li><strong>Test Coverage</strong>: 45.44% (target: 85%+)</li>
</ul>
<hr>
<h2>🔒 Security</h2>
<ul>
<li>Environment variables for secrets</li>
<li>CodeQL security scanning</li>
<li>Type safety with MyPy</li>
<li>Input validation with Pydantic</li>
<li>Secure database connections</li>
<li>API key rotation support</li>
</ul>
<p>See: <strong><a href="https://claude.ai/chat/secrets-management">Secrets Management</a></strong> for details.</p>
<hr>
<h2>📖 Additional Resources</h2>
<h3>External Documentation</h3>
<ul>
<li><a href="https://fastapi.tiangolo.com/">FastAPI Docs</a></li>
<li><a href="https://docs.streamlit.io/">Streamlit Docs</a></li>
<li><a href="https://www.postgresql.org/docs/">PostgreSQL Docs</a></li>
<li><a href="https://docs.docker.com/">Docker Docs</a></li>
<li><a href="https://xgboost.readthedocs.io/">XGBoost Guide</a></li>
</ul>
<h3>Learning Resources</h3>
<ul>
<li><a href="https://semver.org/">Semantic Versioning</a></li>
<li><a href="https://keepachangelog.com/">Keep a Changelog</a></li>
<li><a href="https://pep8.org/">Python Best Practices</a></li>
<li><a href="https://git-scm.com/book/en/v2">Git Workflow</a></li>
</ul>
<hr>
<h2>🎯 Wiki Navigation Tips</h2>
<ol>
<li><strong>Use the sidebar</strong> - Quick access to all pages</li>
<li><strong>Search</strong> - Use Ctrl+F to find specific topics</li>
<li><strong>Breadcrumbs</strong> - Follow links to related pages</li>
<li><strong>Table of Contents</strong> - Each page has navigation</li>
<li><strong>Edit this wiki</strong> - Submit improvements!</li>
</ol>
<hr>
<h2>📝 Wiki Maintenance</h2>
<p>This wiki is maintained by the community. To:</p>
<ul>
<li><strong>Report an issue</strong> with documentation → <a href="https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/issues">GitHub Issues</a></li>
<li><strong>Suggest improvements</strong> → <a href="https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/discussions">GitHub Discussions</a></li>
<li><strong>Edit pages</strong> → Click "Edit" button on any wiki page</li>
</ul>
<hr>
<h2>🎓 Next Steps</h2>
<h3>New User?</h3>
<p>Start with: <strong><a href="https://claude.ai/chat/project-setup">Project Setup</a></strong> → <strong><a href="https://claude.ai/chat/local-development-guide">Local Development Guide</a></strong></p>
<h3>Want to Contribute?</h3>
<p>Start with: <strong><a href="https://claude.ai/chat/contributing-guide">Contributing Guide</a></strong> → <strong><a href="https://claude.ai/chat/testing-framework">Testing Framework</a></strong></p>
<h3>ML Enthusiast?</h3>
<p>Start with: <strong><a href="https://claude.ai/chat/ml-pipeline">ML Pipeline</a></strong> → <strong><a href="https://claude.ai/chat/model-training">Model Training</a></strong></p>
<h3>DevOps Engineer?</h3>
<p>Start with: <strong><a href="https://claude.ai/chat/docker-deployment">Docker &amp; Deployment</a></strong> → <strong><a href="https://claude.ai/chat/github-actions-cicd">GitHub Actions CI/CD</a></strong></p>
<hr>
<h2>❓ FAQ</h2>
<p><strong>Q: Can I use this bot for real trading?</strong>
A: Yes, but start with small amounts and thoroughly test with paper trading first.</p>
<p><strong>Q: What trading pairs does it support?</strong>
A: Currently Binance SPOT trading. See <a href="https://claude.ai/chat/roadmap">Roadmap</a> for expansion plans.</p>
<p><strong>Q: How often does it trade?</strong>
A: Configurable. Currently optimized for 1-hour intervals.</p>
<p><strong>Q: Can I add custom indicators?</strong>
A: Yes! See <a href="https://claude.ai/chat/feature-engineering">Feature Engineering</a>.</p>
<p><strong>Q: How do I deploy to the cloud?</strong>
A: See <a href="https://claude.ai/chat/docker-deployment">Docker &amp; Deployment</a> for GCP, AWS, Azure guides.</p>
<p><strong>Q: Where do I report bugs?</strong>
A: <a href="https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/issues">GitHub Issues</a></p>
<p>More FAQs in: <strong><a href="https://claude.ai/chat/troubleshooting">Troubleshooting</a></strong></p>
<hr>
<h2>📞 Contact &amp; Links</h2>
<ul>
<li><strong>GitHub Repository</strong>: <a href="https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot">MyTradingProject-crypto_trading_bot</a></li>
<li><strong>Issues &amp; Features</strong>: <a href="https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/issues">GitHub Issues</a></li>
<li><strong>Discussions</strong>: <a href="https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/discussions">GitHub Discussions</a></li>
<li><strong>Email</strong>: oviemsaniyo30@gmail.com</li>
</ul>
<hr>
<h2>📊 Last Updated</h2>
<p><strong>Date</strong>: February 19, 2026<br>
<strong>Status</strong>: Active Development<br>
<strong>Version</strong>: v1.0.0-beta<br>
<strong>Contributors</strong>: Community-driven</p>
<p>⭐ <strong>If you find this helpful, please star the repository!</strong></p>
<hr>
<p><strong>Made with ❤️ by the Crypto Trading Bot Team</strong></p></body></html><!--EndFragment-->
</body>
</html># 🤖 Crypto Trading Bot Wiki

Welcome to the **Crypto Trading Bot** documentation hub! This wiki contains comprehensive guides for setup, development, deployment, and troubleshooting.

---

## 📚 Quick Navigation

### 🏠 Overview & Getting Started
- **[[Home](https://claude.ai/chat/home)](home)** - You are here
- **[[Roadmap](https://claude.ai/chat/roadmap)](roadmap)** - Future features and improvements
- **[[Project Setup](https://claude.ai/chat/project-setup)](project-setup)** - Initial installation and configuration

### 🤖 Machine Learning System
- **[[Model Registry](https://claude.ai/chat/model-registry)](model-registry)** - Managing trained models
- **[[ML Pipeline](https://claude.ai/chat/ml-pipeline)](ml-pipeline)** - End-to-end machine learning workflow
- **[[Feature Engineering](https://claude.ai/chat/feature-engineering)](feature-engineering)** - Technical indicators and data processing
- **[[Model Training](https://claude.ai/chat/model-training)](model-training)** - XGBoost training and optimization
- **[[Predictions & Evaluation](https://claude.ai/chat/predictions-evaluation)](predictions-evaluation)** - Making predictions and evaluating performance

### 💬 Notification System
- **[[Telegram Alerts](https://claude.ai/chat/telegram-alerts)](telegram-alerts)** - Real-time trade notifications
- **[[Email Alerts](https://claude.ai/chat/email-alerts)](email-alerts)** - Email notification configuration
- **[[Unified Notifier](https://claude.ai/chat/unified-notifier)](unified-notifier)** - Coordinating multiple notification channels

### ⚙️ Infrastructure & CI/CD
- **[[GitHub Actions CI/CD](https://claude.ai/chat/github-actions-cicd)](github-actions-cicd)** - Automated testing and deployment
- **[[Linting & Code Quality](https://claude.ai/chat/linting-code-quality)](linting-code-quality)** - Ruff, MyPy, and formatting standards
- **[[Dependency Management](https://claude.ai/chat/dependency-management)](dependency-management)** - Managing Python packages with UV
- **[[PostgreSQL Model Registry](https://claude.ai/chat/postgresql-model-registry)](postgresql-model-registry)** - Database setup and migrations
- **[[Secrets Management](https://claude.ai/chat/secrets-management)](secrets-management)** - Secure API key handling

### 🧑‍💻 Development
- **[[Local Development Guide](https://claude.ai/chat/local-development-guide)](local-development-guide)** - Setting up your development environment
- **[[Testing Framework](https://claude.ai/chat/testing-framework)](testing-framework)** - Writing and running tests with Pytest
- **[[Docker & Deployment](https://claude.ai/chat/docker-deployment)](docker-deployment)** - Containerization and cloud deployment
- **[[Monitoring & Logging](https://claude.ai/chat/monitoring-logging)](monitoring-logging)** - Application monitoring and debugging

### 📄 Documentation
- **[[API Reference (FastAPI)](https://claude.ai/chat/api-reference-fastapi)](api-reference-fastapi)** - REST API endpoints and schemas
- **[[Configuration Reference](https://claude.ai/chat/configuration-reference)](configuration-reference)** - Environment variables and settings
- **[[Error Handling](https://claude.ai/chat/error-handling)](error-handling)** - Exception handling and troubleshooting
- **[[Contributing Guide](https://claude.ai/chat/contributing-guide)](contributing-guide)** - How to contribute to the project
- **[[License](https://claude.ai/chat/license)](license)** - MIT License information

### 💡 Extras
- **[[Troubleshooting](https://claude.ai/chat/troubleshooting)](troubleshooting)** - Common issues and solutions
- **[[Future Improvements](https://claude.ai/chat/future-improvements)](future-improvements)** - Planned enhancements
- **[[Changelog](https://claude.ai/chat/changelog)](changelog)** - Release history and updates

---

## 🚀 Quick Start

### For Users
Want to run the trading bot?

```bash
# Clone the repository
git clone https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot.git
cd MyTradingProject-crypto_trading_bot

# Start with Docker
docker-compose up -d --build

# Access the dashboard
# Streamlit: http://localhost:8501
# API Docs: http://localhost:8000/docs
```

See: **[[Project Setup](https://claude.ai/chat/project-setup)](project-setup)** for detailed instructions.

### For Developers
Want to contribute?

```bash
# Setup development environment
python -m venv .venv
source .venv/bin/activate
pip install uv
uv pip install -e ".[dev]"

# Run tests
uv run pytest -v

# Start developing
# See: [Local Development Guide](https://claude.ai/chat/local-development-guide)
```

See: **[Local Development Guide](local-development-guide)** for setup.

### For ML Engineers
Want to work with models?

- **[[ML Pipeline](https://claude.ai/chat/ml-pipeline)](ml-pipeline)** - Complete workflow overview
- **[[Feature Engineering](https://claude.ai/chat/feature-engineering)](feature-engineering)** - Indicator calculations
- **[[Model Training](https://claude.ai/chat/model-training)](model-training)** - Training XGBoost models
- **[[Predictions & Evaluation](https://claude.ai/chat/predictions-evaluation)](predictions-evaluation)** - Making predictions

---

## 📊 Project Overview

### What is the Crypto Trading Bot?

The **Crypto Trading Bot** is a production-ready cryptocurrency trading automation system that combines:

- **Real-time Market Analysis** - Fetches OHLCV data from Binance
- **Machine Learning** - XGBoost models for trade signal prediction
- **Technical Analysis** - RSI, MACD, Bollinger Bands indicators
- **Automated Trading** - Market order execution on Binance
- **Portfolio Management** - Real-time balance and position tracking
- **Notifications** - Telegram and email alerts for trades
- **Web Dashboard** - Streamlit UI for monitoring
- **REST API** - FastAPI backend for integration

### Key Statistics

| Metric | Value |
|--------|-------|
| **Python Version** | 3.12+ |
| **Tests** | 59 passing, 1 skipped |
| **Coverage** | 45.44% |
| **Type Checking** | 100% mypy compliant |
| **Code Quality** | 100% ruff compliant |
| **Database** | PostgreSQL 16 |
| **ML Framework** | XGBoost |
| **Web Framework** | FastAPI |
| **Dashboard** | Streamlit |
| **Commits** | 211 |
| **Version** | v1.0.0-beta |

---

## 🎯 Core Components

### Trading Engine
```
Market Data (Binance) 
    ↓
Feature Engineering (Indicators)
    ↓
ML Model (XGBoost)
    ↓
Signal Generation
    ↓
Risk Validation
    ↓
Order Execution (Binance)
    ↓
Notifications (Telegram/Email)
```

### System Architecture
```
┌─ FastAPI (REST API, Port 8000)
├─ Streamlit (Dashboard, Port 8501)
├─ Bot Runner (Trading Loop)
├─ PostgreSQL (Data Storage)
├─ XGBoost (ML Models)
└─ Notification System (Telegram/Email)
```

### Technology Stack

**Backend**: FastAPI, Python 3.12, AsyncIO  
**Database**: PostgreSQL 16, SQLAlchemy  
**ML**: XGBoost, Pandas, NumPy, Scikit-learn  
**Frontend**: Streamlit, Plotly  
**DevOps**: Docker, GitHub Actions, CodeQL  
**Testing**: Pytest, MyPy, Ruff  

---

## 📖 Documentation Tiers

### Level 1: User Documentation
For people who want to **run** the bot:
- [[Project Setup](https://claude.ai/chat/project-setup)](project-setup)
- [[Docker & Deployment](https://claude.ai/chat/docker-deployment)](docker-deployment)
- [[Configuration Reference](https://claude.ai/chat/configuration-reference)](configuration-reference)
- [[Troubleshooting](https://claude.ai/chat/troubleshooting)](troubleshooting)

### Level 2: Developer Documentation
For people who want to **develop** features:
- [[Local Development Guide](https://claude.ai/chat/local-development-guide)](local-development-guide)
- [[Testing Framework](https://claude.ai/chat/testing-framework)](testing-framework)
- [[Contributing Guide](https://claude.ai/chat/contributing-guide)](contributing-guide)
- [[API Reference](https://claude.ai/chat/api-reference-fastapi)](api-reference-fastapi)

### Level 3: Advanced Documentation
For people who want to **understand internals**:
- [[ML Pipeline](https://claude.ai/chat/ml-pipeline)](ml-pipeline)
- [[Feature Engineering](https://claude.ai/chat/feature-engineering)](feature-engineering)
- [[Model Training](https://claude.ai/chat/model-training)](model-training)
- [[Architecture Design](https://claude.ai/chat/docker-deployment)](docker-deployment)

---

## 🔄 Workflow: From Code to Production

```
1. DEVELOP
   ↓ (commit code)
2. TEST
   ↓ (pytest, mypy, ruff)
3. REVIEW
   ↓ (pull request)
4. CI/CD
   ↓ (GitHub Actions)
5. MERGE
   ↓ (to main)
6. RELEASE
   ↓ (create version tag)
7. DEPLOY
   ↓ (to cloud/VPS)
8. MONITOR
   ↓ (logging, alerts)
9. ITERATE
   ↓ (back to step 1)
```

---

## 📚 Common Tasks

### "I want to set up the bot locally"
→ [[Project Setup](https://claude.ai/chat/project-setup)](project-setup) + [[Local Development Guide](https://claude.ai/chat/local-development-guide)](local-development-guide)

### "I want to understand the ML pipeline"
→ [[ML Pipeline](https://claude.ai/chat/ml-pipeline)](ml-pipeline) + [[Feature Engineering](https://claude.ai/chat/feature-engineering)](feature-engineering)

### "I want to add a new trading indicator"
→ [[Feature Engineering](https://claude.ai/chat/feature-engineering)](feature-engineering) + [[Testing Framework](https://claude.ai/chat/testing-framework)](testing-framework)

### "I want to train a better model"
→ [[Model Training](https://claude.ai/chat/model-training)](model-training) + [[Predictions & Evaluation](https://claude.ai/chat/predictions-evaluation)](predictions-evaluation)

### "I want to add email alerts"
→ [[Email Alerts](https://claude.ai/chat/email-alerts)](email-alerts) + [[Unified Notifier](https://claude.ai/chat/unified-notifier)](unified-notifier)

### "I want to deploy to the cloud"
→ [[Docker & Deployment](https://claude.ai/chat/docker-deployment)](docker-deployment) + [[Secrets Management](https://claude.ai/chat/secrets-management)](secrets-management)

### "I want to contribute"
→ [[Contributing Guide](https://claude.ai/chat/contributing-guide)](contributing-guide) + [[Local Development Guide](https://claude.ai/chat/local-development-guide)](local-development-guide)

### "Something is broken"
→ [[Troubleshooting](https://claude.ai/chat/troubleshooting)](troubleshooting) + [[Error Handling](https://claude.ai/chat/error-handling)](error-handling)

---

## 🤝 Community & Support

### Getting Help

| Channel | Purpose | Link |
|---------|---------|------|
| **GitHub [Issues](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/issues)** | Report bugs, request features | [Issues](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/issues) |
| **GitHub [Discussions](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/discussions)** | Ask questions, share ideas | [Discussions](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/discussions) |
| **Wiki** | Documentation and guides | You are here! |
| **Email** | Direct contact | oviemsaniyo30@gmail.com |

### Contributing

Want to help improve the bot?

1. Read [[Contributing Guide](https://claude.ai/chat/contributing-guide)](contributing-guide)
2. Follow [[Local Development Guide](https://claude.ai/chat/local-development-guide)](local-development-guide)
3. Write tests (see [[Testing Framework](https://claude.ai/chat/testing-framework)](testing-framework))
4. Submit a pull request
5. See your code merged! 🎉

### Code of Conduct

All community members must follow our [[Code of Conduct](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/blob/main/CODE_OF_CONDUCT.md)](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/blob/main/CODE_OF_CONDUCT.md).

---

## 📅 Release Timeline

| Version | Status | Date | Features |
|---------|--------|------|----------|
| **v1.0.0-beta** | Current | Feb 2026 | Core trading bot, ML models, API, Dashboard |
| **v1.1.0** | Planned | Q2 2026 | Multi-pair trading, advanced risk management |
| **v2.0.0** | Planned | Q4 2026 | More exchanges, mobile app, advanced analytics |

See: **[[Roadmap](https://claude.ai/chat/roadmap)](roadmap)** for full details.

---

## ⚡ Performance Metrics

- **API Response**: < 200ms average
- **Trade Execution**: ≤ 500ms order placement
- **Data Processing**: 100+ instruments/minute
- **Model Inference**: < 50ms per prediction
- **Test Coverage**: 45.44% (target: 85%+)

---

## 🔒 Security

- Environment variables for secrets
- CodeQL security scanning
- Type safety with MyPy
- Input validation with Pydantic
- Secure database connections
- API key rotation support

See: **[[Secrets Management](https://claude.ai/chat/secrets-management)](secrets-management)** for details.

---

## 📖 Additional Resources

### External Documentation
- [[FastAPI Docs](https://fastapi.tiangolo.com/)](https://fastapi.tiangolo.com/)
- [[Streamlit Docs](https://docs.streamlit.io/)](https://docs.streamlit.io/)
- [[PostgreSQL Docs](https://www.postgresql.org/docs/)](https://www.postgresql.org/docs/)
- [[Docker Docs](https://docs.docker.com/)](https://docs.docker.com/)
- [[XGBoost Guide](https://xgboost.readthedocs.io/)](https://xgboost.readthedocs.io/)

### Learning Resources
- [[Semantic Versioning](https://semver.org/)](https://semver.org/)
- [[Keep a Changelog](https://keepachangelog.com/)](https://keepachangelog.com/)
- [[Python Best Practices](https://pep8.org/)](https://pep8.org/)
- [[Git Workflow](https://git-scm.com/book/en/v2)](https://git-scm.com/book/en/v2)

---

## 🎯 Wiki Navigation Tips

1. **Use the sidebar** - Quick access to all pages
2. **Search** - Use Ctrl+F to find specific topics
3. **Breadcrumbs** - Follow links to related pages
4. **Table of Contents** - Each page has navigation
5. **Edit this wiki** - Submit improvements!

---

## 📝 Wiki Maintenance

This wiki is maintained by the community. To:

- **Report an issue** with documentation → [[GitHub Issues](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/issues)](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/issues)
- **Suggest improvements** → [[GitHub Discussions](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/discussions)](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/discussions)
- **Edit pages** → Click "Edit" button on any wiki page

---

## 🎓 Next Steps

### New User?
Start with: **[[Project Setup](https://claude.ai/chat/project-setup)](project-setup)** → **[[Local Development Guide](https://claude.ai/chat/local-development-guide)](local-development-guide)**

### Want to Contribute?
Start with: **[[Contributing Guide](https://claude.ai/chat/contributing-guide)](contributing-guide)** → **[[Testing Framework](https://claude.ai/chat/testing-framework)](testing-framework)**

### ML Enthusiast?
Start with: **[[ML Pipeline](https://claude.ai/chat/ml-pipeline)](ml-pipeline)** → **[[Model Training](https://claude.ai/chat/model-training)](model-training)**

### DevOps Engineer?
Start with: **[[Docker & Deployment](https://claude.ai/chat/docker-deployment)](docker-deployment)** → **[[GitHub Actions CI/CD](https://claude.ai/chat/github-actions-cicd)](github-actions-cicd)**

---

## ❓ FAQ

**Q: Can I use this bot for real trading?**
A: Yes, but start with small amounts and thoroughly test with paper trading first.

**Q: What trading pairs does it support?**
A: Currently Binance SPOT trading. See [[Roadmap](https://claude.ai/chat/roadmap)](roadmap) for expansion plans.

**Q: How often does it trade?**
A: Configurable. Currently optimized for 1-hour intervals.

**Q: Can I add custom indicators?**
A: Yes! See [[Feature Engineering](https://claude.ai/chat/feature-engineering)](feature-engineering).

**Q: How do I deploy to the cloud?**
A: See [[Docker & Deployment](https://claude.ai/chat/docker-deployment)](docker-deployment) for GCP, AWS, Azure guides.

**Q: Where do I report bugs?**
A: [[GitHub Issues](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/issues)](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/issues)

More FAQs in: **[[Troubleshooting](https://claude.ai/chat/troubleshooting)](troubleshooting)**

---

## 📞 Contact & Links

- **GitHub Repository**: [[MyTradingProject-crypto_trading_bot](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot)](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot)
- **Issues & Features**: [[GitHub Issues](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/issues)](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/issues)
- **Discussions**: [[GitHub Discussions](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/discussions)](https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/discussions)
- **Email**: oviemsaniyo30@gmail.com

---

## 📊 Last Updated

**Date**: February 19, 2026  
**Status**: Active Development  
**Version**: v1.0.0-beta  
**Contributors**: Community-driven  

⭐ **If you find this helpful, please star the repository!**

---

**Made with ❤️ by the Crypto Trading Bot Team**
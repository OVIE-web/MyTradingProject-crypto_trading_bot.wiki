# 🧱 Local Development Guide

> **Complete guide to setting up and working in a local development environment**

---

## Quick Setup (15 minutes)

### Prerequisites Check

```bash
python --version      # Must be 3.12+
git --version        # Must be 2.0+
docker --version     # For Docker setup
```

### Setup Steps

**1. Clone Repository**

```bash
git clone https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot.git
cd MyTradingProject-crypto_trading_bot
```

**2. Create Virtual Environment**

```bash
uv venv
source .venv/bin/activate  # macOS/Linux
# or
.venv\Scripts\activate     # Windows
```

**3. Install UV**

```bash
pip install uv
```

**4. Install Dependencies**

```bash
uv pip install -e ".[dev]"
```

**5. Configure Environment**

```bash
cp .env.example .env


**6. Start PostgreSQL**

```bash
# Option A: Docker (recommended)
docker run --name crypto-postgres \
  -e POSTGRES_PASSWORD=password \
  -e POSTGRES_DB=crypto_trading_bot \
  -p 5432:5432 \
  -d postgres:16-alpine

# Option B: Local PostgreSQL service
# Start your PostgreSQL service
```

**7. Initialize Database**

```bash
python src/db.py
```

**8. Run Tests**

```bash
uv run pytest -v
# Expected: 59 passed, 1 skipped
```

**9. Start Services**

```bash
# Terminal 1: API
uvicorn src.main_api: --reload
# http://localhost:8000/docs

# Terminal 2: Dashboard
streamlit run src/streamlit_app.py
# http://localhost:8501

# Terminal 3: Bot (optional)
uv run python src/bot_runner.py
```

---

## Development Workflow

### Creating a Feature

**1. Create Feature Branch**

```bash
git checkout main
git pull origin main
git checkout -b feature/add-new-indicator
```

**Branch Naming Conventions**:
- `feature/add-rsi-indicator` - New feature
- `fix/database-connection-timeout` - Bug fix
- `docs/update-readme` - Documentation
- `refactor/simplify-model-training` - Code improvement

**2. Make Changes**

```bash
# Edit files in src/
# Add tests in tests/
# Update documentation
```

**3. Run Quality Checks**

```bash
# Format code
uv run ruff format src/ tests/

# Check linting
uv run ruff check src/ tests/

# Type checking
uv run mypy src/

# Run tests
uv run pytest -v
```

**4. Commit & Push**

```bash
git add .
git commit -m "feat: add new indicator

- Implement indicator calculation
- Add unit tests
- Update docs"

git push origin feature/add-new-indicator
```

**5. Create Pull Request**

Go to GitHub and create PR with description.

---

## Debugging

### Debug with Print Statements

```python
# In your code
logger = logging.getLogger(__name__)
logger.debug(f"Variable value: {variable}")
```

### View Logs

```bash
# Docker
docker-compose logs -f api

# Local (check console output)
# Or set LOG_LEVEL=DEBUG in .env
```

### Debug with Breakpoint

```python
# In your code
import pdb; pdb.set_trace()

# Or Python 3.7+
breakpoint()

# In debugger:
# p variable_name  - Print value
# n               - Next line
# c               - Continue
# h               - Help
```

---

## Common Tasks

### Run Specific Test

```bash
uv run pytest tests/test_settings.py::test_get_env_missing_required -v
```

### Check Code Coverage

```bash
uv run pytest --cov=src --cov-report=html
open htmlcov/index.html
```

### Update Dependencies

```bash
# Check for updates
uv pip list --outdated

# Update specific package
uv pip install --upgrade pandas

# Run tests after updating
uv run pytest -v
```

### Clean Up

```bash
# Remove cache
find . -type d -name __pycache__ -exec rm -rf {} +
rm -rf .pytest_cache .mypy_cache .ruff_cache

# Remove virtual environment (if starting fresh)
rm -rf .venv
```

---

## Pre-Commit Checklist

Before pushing your code:

- [ ] Code formatted with `uv run ruff format`
- [ ] Linting passes with `uv run ruff check`
- [ ] Type checking passes with `uv run mypy src/`
- [ ] All tests pass with `uv run pytest -v`
- [ ] No print statements (use logging instead)
- [ ] Type hints on all functions
- [ ] Docstrings added/updated
- [ ] Tests added for new functionality

---

## 🔗 Related Pages

- **[[Testing Framework]](testing-framework)** - How to write tests
- **[[Docker & Deployment]](docker-deployment)** - Container setup
- **[[GitHub Actions CI/CD]](github-actions-cicd)** - Automated testing
- **[[Linting & Code Quality]](linting-code-quality)** - Code standards

---

**Last Updated**: February 2026  
**Status**: Production Ready  
**Python Version**: 3.12+  
**Virtual Environment**: Required ✅

✅ Ready for local development
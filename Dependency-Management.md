# 🧩 Dependency Management

> **Manage project dependencies with UV package manager**

---

## Overview

The project uses **UV** as the package manager for fast, reliable dependency management. All dependencies are defined in `pyproject.toml` and locked in `uv.lock`.

**Current Setup**:
- ✅ UV: Ultra-fast Python package manager
- ✅ Python 3.12+: Required version
- ✅ 128 packages resolved
- ✅ Zero conflicts
- ✅ Reproducible builds

---

## 📦 UV Package Manager

### What is UV?

**UV** is a fast Python package installer and manager written in Rust.

**Benefits**:
- ⚡ 10-100x faster than pip
- 📦 Dependency resolution
- 🔒 Lock files for reproducibility
- 🚀 Drop-in pip replacement
- 🐍 Works with existing Python projects

### Installation

```bash
# Install UV
pip install uv

# Verify
uv --version
# Output: uv 0.x.x
```

### Basic Commands

```bash
# Install dependencies
uv pip install -e ".[dev]"

# Install specific package
uv pip install pandas

# List installed packages
uv pip list

# Check outdated packages
uv pip list --outdated

# Uninstall package
uv pip uninstall requests

# Update all packages
uv pip install --upgrade
```

---

## 📄 Project Configuration: pyproject.toml

**File**: `pyproject.toml`  
**Purpose**: Define project metadata and dependencies

### Project Metadata

```toml
[build-system]
requires = ["setuptools", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "crypto-trading-bot"
version = "1.0.0-beta"
description = "Modular cryptocurrency trading bot with FastAPI and ML"
readme = "README.md"
license = {text = "MIT"}
authors = [{name = "Ovie Saniyo", email = "oviemsaniyo30@gmail.com"}]
requires-python = ">=3.12"
```

**Key Settings**:
- `requires-python = ">=3.12"` - Minimum Python version
- `version = "1.0.0-beta"` - Current release version
- `name = "crypto-trading-bot"` - Project identifier

### Base Dependencies

```toml
dependencies = [
    "fastapi==0.111.0",
    "sqlalchemy==2.0.29",
    "psycopg2-binary==2.9.9",
    "python-dotenv==1.0.0",
    "requests==2.32.3",
    "pandas==2.2.1",
    "numpy==1.26.4",
    "xgboost==2.0.3",
    "scikit-learn==1.4.1",
    "ta==0.11.0",
    "streamlit==1.41.1",
    "plotly==5.22.0",
    "pytz==2024.1",
    "python-telegram-bot==20.7",
]
```

**Production packages**:
- **FastAPI** (0.111.0) - Web framework
- **SQLAlchemy** (2.0.29) - ORM
- **psycopg2-binary** (2.9.9) - PostgreSQL driver
- **pandas** (2.2.1) - Data processing
- **XGBoost** (2.0.3) - ML model
- **Streamlit** (1.41.1) - Dashboard
- **python-telegram-bot** (20.7) - Notifications

### Development Dependencies

```toml
[project.optional-dependencies]
dev = [
    "pytest==7.4.4",
    "pytest-asyncio==0.23.3",
    "pytest-cov==4.1.0",
    "mypy==1.8.0",
    "ruff==0.3.5",
    "black==24.2.0",
    "isort==5.13.2",
]
```

**Dev-only packages**:
- **pytest** (7.4.4) - Testing
- **pytest-asyncio** (0.23.3) - Async test support
- **pytest-cov** (4.1.0) - Coverage reporting
- **mypy** (1.8.0) - Type checking
- **ruff** (0.3.5) - Linting

### Install Options

```bash
# Base dependencies only
uv pip install -e .

# Base + dev dependencies
uv pip install -e ".[dev]"

# Only dev dependencies (after base install)
uv pip install -e ".[dev]"
```

---

## 🔒 Lock File: uv.lock

**File**: `uv.lock`  
**Purpose**: Freeze exact versions for reproducible builds

### What's in uv.lock

```
# Contains exact pinned versions of all 128 packages
# Includes hashes for verification
# Generated automatically by UV

[[package]]
name = "fastapi"
version = "0.111.0"
source = { registry = "https://pypi.org/simple" }
dependencies = [
    { name = "pydantic", version = ">=2.0.1,<3.0.0" },
    { name = "starlette", version = "0.40.0" },
    { name = "typing-extensions", version = ">=4.8.0" },
]
wheels = [
    { url = "...", hash = "sha256:..." },
]
```

### When to Update Lock File

**Automatic** (runs automatically):
```bash
uv pip install new-package  # uv.lock updated automatically
```

**Manual** (rebuild lock):
```bash
# Delete and regenerate lock file
rm uv.lock
uv pip install -e ".[dev]"  # Creates new uv.lock
```

### Committing Lock File

```bash
# uv.lock should be committed to Git
git add uv.lock
git commit -m "chore(deps): update dependency lock file"
```

**Why commit uv.lock**:
- Ensures all developers use same versions
- Prevents "works for me" bugs
- Enables reproducible CI/CD

---

## 📊 Current Dependency Status

### All Packages (128 total)

```bash
# View all packages
uv pip list
```

**Major dependencies**:
- Core: fastapi, sqlalchemy, psycopg2
- Data: pandas, numpy, scikit-learn
- ML: xgboost
- Frontend: streamlit, plotly
- Testing: pytest
- Quality: mypy, ruff

### Version Pinning

All versions are **pinned exactly**:

```toml
fastapi==0.111.0     # Exact version, no ^
pandas==2.2.1        # No ~
xgboost==2.0.3       # No >=
```

**Benefits**:
- ✅ Reproducible builds
- ✅ No surprise breaking changes
- ✅ Stable CI/CD

---

## 🆕 Adding New Dependencies

### Add a Package

```bash
# Install and update lock file
uv pip install requests

# Or in edit mode (development)
uv pip install -e ".[dev]"
```

### Update pyproject.toml Manually

```toml
[project]
dependencies = [
    "fastapi==0.111.0",
    "requests==2.32.3",  # NEW
    # ... other dependencies
]
```

Then run:
```bash
# Update lock file
uv pip install -e .
```

### Update Existing Package

```bash
# Update to latest version
uv pip install --upgrade pandas

# Update to specific version
uv pip install pandas==2.0.0
```

### Verify Changes

```bash
# Check new package
uv pip show requests
# Output: Name: requests, Version: 2.32.3, ...

# See what changed
git diff uv.lock
```

---

## 🔍 Checking Dependencies

### List All Packages

```bash
uv pip list
```

**Output**:
```
Package                 Version
-----------             -----------
fastapi                 0.111.0
pandas                  2.2.1
psycopg2-binary         2.9.9
pytest                  7.4.4
...
```

### Check Specific Package

```bash
uv pip show pandas
```

**Output**:
```
Name: pandas
Version: 2.2.1
Summary: Powerful data structures for data analysis, time series, ...
Location: /path/to/.venv/lib/python3.12/site-packages
```

### Check for Outdated Packages

```bash
uv pip list --outdated
```

**Output**:
```
Name          Current  Latest  Type
-----------   -------  ------  ----
pytest        7.4.4    7.5.0   minor
fastapi       0.111.0  0.112.0 minor
```

### Check Installed vs Required

```bash
# Show dependency tree
uv pip tree

# Output shows which packages depend on what
fastapi
  ├── pydantic
  ├── starlette
  └── typing-extensions
```

---

## 🐛 Troubleshooting Dependencies

### "ModuleNotFoundError: No module named 'X'"

**Cause**: Package not installed  
**Fix**: Install it

```bash
uv pip install package-name

# Or install from lock file
uv pip install -e ".[dev]"
```

### "ImportError: cannot import name 'Y' from module 'X'"

**Cause**: Wrong version or missing dependency  
**Fix**: Reinstall

```bash
uv pip uninstall X
uv pip install X
```

### "Conflicting dependency versions"

**Cause**: Two packages require different versions  
**Fix**: Check compatibility

```bash
# Remove uv.lock and rebuild
rm uv.lock
uv pip install -e ".[dev]"
```

### "UV command not found"

**Cause**: UV not installed  
**Fix**: Install it

```bash
pip install uv
uv --version
```

---

## 📈 Dependency Updates

### Check for Updates

```bash
# Show outdated packages
uv pip list --outdated
```

### Update Single Package

```bash
uv pip install --upgrade pandas
```

### Update All Packages

```bash
# Risky - may break things
uv pip install --upgrade

# Better - update specific ones
uv pip install --upgrade pandas numpy scikit-learn
```

### Dry Run (Simulate Update)

```bash
# See what would change
uv pip install --upgrade --dry-run
```

### After Update

1. **Run tests**:
   ```bash
   uv run pytest -v
   ```

2. **Check MyPy**:
   ```bash
   uv run mypy src/
   ```

3. **Commit lock file**:
   ```bash
   git add uv.lock
   git commit -m "chore(deps): update dependencies"
   ```

---

## 🔐 Security

### Check for Vulnerabilities

```bash
# Python built-in (limited)
pip list --outdated

# Use external service
pip-audit  # Requires: pip install pip-audit
```

### Keep Dependencies Current

- Update regularly (weekly/monthly)
- Check security advisories
- Test after updates
- Commit lock file

### Pinning Benefits

By pinning exact versions:
- ✅ Reproducible builds
- ✅ No surprise vulnerabilities
- ✅ Controlled updates
- ✅ Stable production

---

## 📚 Python Versions Supported

### Current Target

```toml
requires-python = ">=3.12"
```

**Supported**:
- ✅ Python 3.12
- ✅ Python 3.13 (future)

**Not Supported**:
- ❌ Python 3.11 (too old)
- ❌ Python 3.10 (too old)

### Check Python Version

```bash
python --version
# Output: Python 3.12.x
```

---

## 🔗 Related Pages

- **[[Project Setup](project-setup)** - Installation instructions
- **[[GitHub Actions CI/CD](github-actions-cicd)** - Automated dependency checks
- **[[Local Development Guide]](local-development-guide)** - Development setup

---

## 📖 Resources

- [[UV Documentation](https://docs.astral.sh/uv/)](https://docs.astral.sh/uv/)
- [[PyPI Package Index](https://pypi.org/)](https://pypi.org/)
- [[Semantic Versioning](https://semver.org/)](https://semver.org/)
- [[Python Packaging Guide](https://packaging.python.org/)](https://packaging.python.org/)

---

**Last Updated**: February 2026  
**Status**: Stable  
**Total Packages**: 128  
**Python Version**: 3.12+  
**Lock File**: Committed ✅

✅ All dependencies pinned and locked for reproducibility
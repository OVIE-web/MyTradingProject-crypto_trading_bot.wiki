<h1>🚀 GitHub Actions CI/CD</h1>
<h2>Overview</h2>
<p>GitHub Actions automatically runs quality checks and tests whenever code is pushed to the repository. This ensures code quality, security, and functionality before merging.</p>
<p><strong>Current Workflow</strong>: <code>.github/workflows/test.yml</code><br>
<strong>Trigger</strong>: Push to <code>main</code> and Pull Requests<br>
<strong>Status</strong>: Active and running<br>
<strong>Latest Status</strong>: <a href="https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/actions">View on GitHub Actions</a></p>
<h2>Workflow Architecture</h2>
<pre><code>Push to main / Open PR
        ↓
GitHub Actions Triggered
        ↓
    ├─→ Run Tests (pytest)
    │   ├─ 59 tests
    │   ├─ Generate coverage
    │   └─ Report results
    │
    ├─→ Code Quality (ruff)
    │   ├─ Lint check
    │   └─ Format check
    │
    ├─→ Type Checking (mypy)
    │   └─ Validate type hints
    │
    ├─→ Security Scanning (CodeQL)
    │   └─ Find vulnerabilities
    │
    └─→ All Pass? → Ready to Merge ✅
        All Fail? → Fix Required ❌
</code></pre>
<h2>Main Workflow: test.yml</h2>
<p><strong>File</strong>: <code>.github/workflows/test.yml</code><br>
<strong>Name</strong>: CI/CD Pipeline<br>
<strong>Trigger</strong>: <code>push</code> and <code>pull_request</code> events on <code>main</code> branch</p>
<h3>Workflow Steps</h3>

Step | Purpose | Command
-- | -- | --
Checkout | Get latest code from Git | actions/checkout@v4
Setup Python | Install Python 3.12 | actions/setup-python@v4
Install UV | Package manager | pip install uv
Install Dependencies | Project packages | uv pip install -e ".[dev]"
Run Tests | Execute pytest suite | uv run pytest -v --cov=src
Code Linting | Check code style | uv run ruff check src/
Type Checking | Validate type hints | uv run mypy src/
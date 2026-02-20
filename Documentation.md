<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📄 Documentation</h1>
<blockquote>
<p><strong>Complete reference for API, configuration, error handling, contributing, and licensing</strong></p>
</blockquote>
<hr>
<h2>📋 Table of Contents</h2>
<ol>
<li><a href=>API Reference (FastAPI)</a></li>
<li><a href=>Configuration Reference</a></li>
<li><a href=>Error Handling</a></li>
<li><a href=>Contributing Guide</a></li>
<li><a href=>License</a></li>
</ol>
<hr>
<h1>📘 API Reference (FastAPI)</h1>
<h2>Overview</h2>
<p>The Crypto Trading Bot exposes a REST API built with <strong>FastAPI</strong> for programmatic access to trading functionality, portfolio management, and trade history.</p>
<p><strong>Base URL</strong>: <code>http://localhost:8000</code><br>
<strong>Documentation</strong>: <code>http://localhost:8000/docs</code> (Swagger UI)<br>
<strong>Alternative Docs</strong>: <code>http://localhost:8000/redoc</code> (ReDoc)</p>
<h2>API Structure</h2>
<pre><code>src/main_api.py          # Main FastAPI application
└── routers/
    ├── predict.py      # Prediction endpoints
    └── trades.py       # Trade history endpoints
</code></pre>
<h2>Core Endpoints</h2>
<h3>Health Check</h3>
<p><strong>Endpoint</strong>: <code>GET /</code></p>
<p>Check API health status.</p>
<p><strong>Response</strong> (200 OK):</p>
<pre><code class="language-json">{
  "status": "ok",
  "version": "1.0.0-beta"
}
</code></pre>
<h3>Predictions</h3>
<p><strong>Endpoint</strong>: <code>POST /predict</code></p>
<p>Generate trading signal predictions.</p>
<p><strong>Request Body</strong>:</p>
<pre><code class="language-json">{
  "symbol": "BTCUSDT",
  "features": [65.2, 112.3, 108.2, 0.95, -0.12, ...]
}
</code></pre>
<p><strong>Response</strong> (200 OK):</p>
<pre><code class="language-json">{
  "signal": 1,
  "confidence": 0.75,
  "timestamp": "2026-02-19T14:30:00Z"
}
</code></pre>
<p><strong>Signal Values</strong>:</p>
<ul>
<li><code>-1</code>: SELL (Overbought)</li>
<li><code>0</code>: HOLD (Neutral)</li>
<li><code>1</code>: BUY (Oversold)</li>
</ul>
<p><strong>Error Responses</strong>:</p>
<pre><code class="language-json">// 400 Bad Request
{
  "detail": "Invalid features format"
}

// 422 Unprocessable Entity
{
  "detail": [
    {
      "loc": ["body", "features"],
      "msg": "Invalid input",
      "type": "value_error"
    }
  ]
}
</code></pre>
<h3>Trade History</h3>
<p><strong>Endpoint</strong>: <code>GET /trades</code></p>
<p>Retrieve trade history.</p>
<p><strong>Query Parameters</strong>:</p>
<ul>
<li><code>symbol</code> (string, optional): Filter by trading pair</li>
<li><code>limit</code> (integer, default=100): Number of records to return</li>
<li><code>offset</code> (integer, default=0): Number of records to skip</li>
</ul>
<p><strong>Example</strong>:</p>
<pre><code>GET /trades?symbol=BTCUSDT&amp;limit=50&amp;offset=0
</code></pre>
<p><strong>Response</strong> (200 OK):</p>
<pre><code class="language-json">{
  "trades": [
    {
      "id": 1,
      "symbol": "BTCUSDT",
      "side": "BUY",
      "quantity": 0.1,
      "price": 50000.0,
      "timestamp": "2026-02-19T10:30:00Z",
      "pnl": 234.50
    },
    {
      "id": 2,
      "symbol": "BTCUSDT",
      "side": "SELL",
      "quantity": 0.1,
      "price": 51234.50,
      "timestamp": "2026-02-19T14:30:00Z",
      "pnl": 234.50
    }
  ],
  "total": 2,
  "limit": 50,
  "offset": 0
}
</code></pre>
<h2>Authentication</h2>
<p><strong>Current</strong>: No authentication (development mode)</p>
<p><strong>Future</strong>: API key authentication planned for v1.1.0</p>
<h2>Rate Limiting</h2>
<p><strong>Current</strong>: None (development)</p>
<p><strong>Future</strong>: Rate limiting planned</p>
<h2>Pagination</h2>
<p>Endpoints support pagination with <code>limit</code> and <code>offset</code>:</p>
<pre><code>GET /trades?limit=50&amp;offset=0   # First 50 records
GET /trades?limit=50&amp;offset=50  # Next 50 records
</code></pre>
<h2>Error Handling</h2>
<p>All errors follow this format:</p>
<pre><code class="language-json">{
  "detail": "Error message",
  "status_code": 400,
  "timestamp": "2026-02-19T14:30:00Z"
}
</code></pre>
<p><strong>Common Status Codes</strong>:</p>
<ul>
<li><code>200</code>: Success</li>
<li><code>400</code>: Bad request</li>
<li><code>404</code>: Not found</li>
<li><code>422</code>: Validation error</li>
<li><code>500</code>: Server error</li>
</ul>
<hr>
<h1>🧩 Configuration Reference</h1>
<h2>Environment Variables</h2>
<h3>Exchange Configuration</h3>
<pre><code class="language-env"># Binance API
BINANCE_API_KEY=your_api_key
BINANCE_API_SECRET=your_api_secret
BINANCE_TESTNET=false
</code></pre>
<p><strong>Descriptions</strong>:</p>
<ul>
<li><code>BINANCE_API_KEY</code> (required): API key from Binance</li>
<li><code>BINANCE_API_SECRET</code> (required): API secret from Binance</li>
<li><code>BINANCE_TESTNET</code> (optional, default: false): Use testnet for testing</li>
</ul>
<h3>Trading Configuration</h3>
<pre><code class="language-env"># Trading parameters
INITIAL_BALANCE=10000.0
RISK_PERCENT=2.0
TRADING_PAIR=BTCUSDT
</code></pre>
<p><strong>Descriptions</strong>:</p>
<ul>
<li><code>INITIAL_BALANCE</code>: Starting balance in USD (simulation)</li>
<li><code>RISK_PERCENT</code>: Risk per trade in percentage</li>
<li><code>TRADING_PAIR</code>: Which pair to trade (hardcoded in v1.0.0)</li>
</ul>
<h3>Database Configuration</h3>
<pre><code class="language-env"># PostgreSQL
DATABASE_URL=postgresql://postgres:password@localhost:5432/crypto_trading_bot
POSTGRES_USER=postgres
POSTGRES_PASSWORD=password
POSTGRES_DB=crypto_trading_bot
</code></pre>
<p><strong>Descriptions</strong>:</p>
<ul>
<li><code>DATABASE_URL</code>: Full connection string</li>
<li><code>POSTGRES_USER</code>: Database username</li>
<li><code>POSTGRES_PASSWORD</code>: Database password</li>
<li><code>POSTGRES_DB</code>: Database name</li>
</ul>
<h3>Notifications</h3>
<pre><code class="language-env"># Telegram
TELEGRAM_BOT_TOKEN=your_token
TELEGRAM_CHAT_ID=your_chat_id

# Email/SMTP
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_app_password
EMAIL_TO=recipient@gmail.com
</code></pre>
<h3>Application Configuration</h3>
<pre><code class="language-env"># Environment
ENVIRONMENT=development  # development or production
DEBUG=true
LOG_LEVEL=DEBUG          # DEBUG, INFO, WARNING, ERROR, CRITICAL

# Model Registry
USE_MODEL_REGISTRY=false
MODEL_SAVE_PATH=src/models/xgboost_model.json
</code></pre>
<h2>Python Settings Class</h2>
<p><strong>File</strong>: <code>src/settings.py</code></p>
<p>Access configuration in code:</p>
<pre><code class="language-python">from src.settings import settings

# Access settings
api_key = settings.BINANCE_API_KEY
db_url = settings.DATABASE_URL
</code></pre>
<hr>
<h1>⚠️ Error Handling</h1>
<h2>Error Types</h2>
<h3>Validation Errors</h3>
<p><strong>Cause</strong>: Invalid input data</p>
<pre><code class="language-python"># Example: Invalid signal value
try:
    signal = predict_signal(features)
    if signal not in [-1, 0, 1]:
        raise ValueError("Invalid signal value")
except ValueError as e:
    logger.error(f"Validation error: {e}")
</code></pre>
<p><strong>Response</strong> (422):</p>
<pre><code class="language-json">{
  "detail": [
    {
      "loc": ["body", "features"],
      "msg": "Invalid input format",
      "type": "value_error"
    }
  ]
}
</code></pre>
<h3>Connection Errors</h3>
<p><strong>Cause</strong>: Database or API connection failure</p>
<pre><code class="language-python">try:
    db.connect()
except Exception as e:
    logger.error(f"Database connection failed: {e}")
    # Retry logic with backoff
</code></pre>
<p><strong>Recovery</strong>:</p>
<ol>
<li>Check database is running</li>
<li>Verify connection string</li>
<li>Retry with exponential backoff</li>
</ol>
<h3>Timeout Errors</h3>
<p><strong>Cause</strong>: Request takes too long</p>
<pre><code class="language-python"># Set timeout
import requests
response = requests.get(url, timeout=30)
</code></pre>
<p><strong>Recovery</strong>:</p>
<ol>
<li>Increase timeout</li>
<li>Check network connection</li>
<li>Verify API is responsive</li>
</ol>
<h3>API Errors</h3>
<p><strong>Cause</strong>: Binance API returns error</p>
<pre><code class="language-python">try:
    order = binance.place_order(...)
except BinanceOrderException as e:
    logger.error(f"Order failed: {e.status_code} - {e.message}")
    # Handle specific error codes
</code></pre>
<h2>Logging Best Practices</h2>
<h3>Correct Logging</h3>
<pre><code class="language-python">import logging

logger = logging.getLogger(__name__)

# ✅ Good
logger.info("Trading signal generated: BUY")
logger.warning(f"Low balance: ${balance:.2f}")
logger.error(f"Order failed: {error_code}")

# ❌ Bad
print(f"API Key: {api_key}")  # Never log secrets!
logger.debug(f"DB Password: {db_password}")  # Dangerous!
</code></pre>
<h3>Log Levels</h3>

Level | Use Case
-- | --
DEBUG | Detailed diagnostic info
INFO | Confirmation that things work
WARNING | Warning, something unexpected
ERROR | Error occurred, functionality impaired
CRITICAL | Serious error, system may fail


<h3>Example</h3>
<pre><code class="language-python">logger = logging.getLogger(__name__)

def execute_trade(symbol: str, side: str, qty: float) -&gt; bool:
    """Execute trade with proper error handling."""
    try:
        logger.info(f"Executing {side} order for {symbol}")
        
        order = binance.place_order(symbol, side, qty)
        
        logger.info(f"Order executed: {order['orderId']}")
        return True
        
    except InsufficientBalance:
        logger.warning(f"Insufficient balance for order")
        return False
        
    except ConnectionError as e:
        logger.error(f"Connection failed: {e}")
        # Retry logic
        return False
        
    except Exception as e:
        logger.critical(f"Unexpected error: {e}", exc_info=True)
        raise
</code></pre>
<hr>
<h1>📖 Contributing Guide</h1>
<h2>Code of Conduct</h2>
<p>This project and everyone participating in it is governed by our Code of Conduct. By participating, you are expected to uphold this code.</p>
<p><strong>Report unacceptable behavior</strong>: oviemsaniyo30@gmail.com</p>
<h2>Getting Started</h2>
<h3>Prerequisites</h3>
<ul>
<li>Python 3.12+</li>
<li>Git</li>
<li>Docker and Docker Compose (optional)</li>
<li>PostgreSQL 13+ (or use Docker)</li>
</ul>
<h3>Setup Development Environment</h3>
<pre><code class="language-bash"># Clone repository
git clone https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot.git
cd MyTradingProject-crypto_trading_bot

# Create virtual environment
uv venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# Install UV
pip install uv

# Install dependencies
uv pip install -e ".[dev]"

# Start services
docker-compose up -d
</code></pre>
<h2>Development Workflow</h2>
<h3>1. Create Feature Branch</h3>
<pre><code class="language-bash"># Update main
git checkout main
git pull origin main

# Create feature branch
git checkout -b feature/your-feature-name
# Or for bugs:
git checkout -b bugfix/your-bug-fix
</code></pre>
<p><strong>Branch Naming</strong>:</p>
<ul>
<li><code>feature/add-rsi-indicator</code> - New feature</li>
<li><code>fix/database-connection-timeout</code> - Bug fix</li>
<li><code>docs/update-readme</code> - Documentation</li>
<li><code>refactor/simplify-model-training</code> - Code improvement</li>
</ul>
<h3>2. Make Your Changes</h3>
<ul>
<li>Write clean, well-documented code</li>
<li>Follow PEP 8 and project conventions</li>
<li>Add type hints to all functions</li>
<li>Write or update tests for your changes</li>
</ul>
<h3>3. Run Tests Locally</h3>
<pre><code class="language-bash"># Run all tests
uv run pytest -v

# Run specific test
uv run pytest tests/test_settings.py -v

# Format code
uv run ruff format src/ tests/

# Check linting
uv run ruff check src/ tests/

# Type checking
uv run mypy src/

# Check coverage
uv run pytest --cov=src --cov-report=html
</code></pre>
<h3>4. Commit Your Changes</h3>
<pre><code class="language-bash">git add .
git commit -m "feat: add new trading feature

- Implement feature X
- Add tests
- Update documentation"
</code></pre>
<h3>5. Push and Create Pull Request</h3>
<pre><code class="language-bash">git push origin feature/your-feature-name
</code></pre>
<p>Then create a Pull Request on GitHub.</p>
<h2>Commit Message Guidelines</h2>
<p>Follow <strong>Conventional Commits</strong> standard:</p>
<pre><code>&lt;type&gt;(&lt;scope&gt;): &lt;subject&gt;

&lt;body&gt;

&lt;footer&gt;
</code></pre>
<p><strong>Types</strong>:</p>
<ul>
<li><code>feat</code>: New feature</li>
<li><code>fix</code>: Bug fix</li>
<li><code>docs</code>: Documentation changes</li>
<li><code>style</code>: Code style (formatting, etc.)</li>
<li><code>refactor</code>: Code refactoring</li>
<li><code>perf</code>: Performance improvements</li>
<li><code>test</code>: Test additions/modifications</li>
<li><code>ci</code>: CI/CD configuration</li>
<li><code>chore</code>: Build, dependencies, tooling</li>
</ul>
<p><strong>Examples</strong>:</p>
<pre><code class="language-bash"># Feature
git commit -m "feat(trading): add RSI indicator calculation

- Implement RSI with configurable period
- Add unit tests for edge cases
- Update documentation"

# Bug fix
git commit -m "fix(db): resolve connection timeout issues

- Increase timeout threshold
- Add retry logic with backoff
- Fixes #123"

# Documentation
git commit -m "docs: update README with setup guide"
</code></pre>
<h2>Coding Standards</h2>
<h3>Type Hints</h3>
<pre><code class="language-python">from typing import Optional, List

def process_data(
    file_path: str,
    threshold: float = 0.5,
    tags: Optional[List[str]] = None,
) -&gt; dict[str, float]:
    """Process data file and return results.
    
    Args:
        file_path: Path to input CSV file
        threshold: Minimum confidence threshold
        tags: Optional list of tags to filter
        
    Returns:
        Dictionary containing processed results
    """
</code></pre>
<h3>Docstrings</h3>
<pre><code class="language-python">def calculate_rsi(prices: List[float], period: int = 14) -&gt; float:
    """Calculate Relative Strength Index (RSI) for price data.
    
    Args:
        prices: List of closing prices
        period: RSI calculation period (default: 14)
        
    Returns:
        RSI value between 0 and 100
        
    Raises:
        ValueError: If prices list is too short
        
    Example:
        &gt;&gt;&gt; prices = [100, 101, 102, 101, 100]
        &gt;&gt;&gt; rsi = calculate_rsi(prices, period=3)
        &gt;&gt;&gt; 0 &lt;= rsi &lt;= 100
        True
    """
</code></pre>
<h2>Testing Requirements</h2>
<h3>Coverage Targets</h3>
<ul>
<li>Aim for 70%+ code coverage</li>
<li>Critical paths should have 90%+ coverage</li>
<li>All public APIs must be tested</li>
</ul>
<h3>Test Structure</h3>
<pre><code class="language-python">import pytest

class TestFeatureName:
    """Test suite for feature_name module."""
    
    @pytest.fixture
    def sample_data(self):
        """Provide sample data for tests."""
        return {"key": "value"}
    
    def test_happy_path(self, sample_data):
        """Test successful operation."""
        result = function_under_test(sample_data)
        assert result == expected_value
    
    def test_error_handling(self):
        """Test error conditions."""
        with pytest.raises(ValueError):
            function_under_test(invalid_input)
</code></pre>
<h3>Running Tests</h3>
<pre><code class="language-bash"># All tests
uv run pytest -v

# Specific test
uv run pytest tests/test_settings.py::test_function -v

# With coverage
uv run pytest --cov=src --cov-report=html
</code></pre>
<h2>Pull Request Process</h2>
<h3>Before Submitting</h3>
<ol>
<li>
<p>Update with latest main:</p>
<pre><code class="language-bash">git fetch origin
git rebase origin/main
</code></pre>
</li>
<li>
<p>Run full test suite:</p>
<pre><code class="language-bash">uv run pytest -v
uv run ruff check src/ tests/
uv run mypy src/
</code></pre>
</li>
<li>
<p>Update documentation if needed</p>
</li>
<li>
<p>Ensure all tests pass in GitHub Actions</p>
</li>
</ol>
<h3>PR Description Template</h3>
<pre><code class="language-markdown">## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Related Issues
Fixes #123

## Testing
- [ ] Unit tests added
- [ ] Integration tests added
- [ ] All tests passing locally

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Comments added for complex logic
- [ ] Documentation updated
- [ ] No breaking changes (or documented)
</code></pre>
<h3>Review Process</h3>
<ul>
<li>At least one maintainer review required</li>
<li>All conversations must be resolved</li>
<li>All checks (tests, linting, type checking) must pass</li>
<li>CI/CD pipeline must be green</li>
</ul>
<h2>Reporting Issues</h2>
<h3>Before Reporting</h3>
<ul>
<li>Check existing issues to avoid duplicates</li>
<li>Update to the latest version</li>
<li>Search closed issues for similar problems</li>
</ul>
<h3>Issue Format</h3>
<p>Include:</p>
<ul>
<li><strong>Title</strong>: Clear, descriptive summary</li>
<li><strong>Environment</strong>: Python version, OS, Docker version</li>
<li><strong>Reproduction Steps</strong>: Step-by-step to reproduce</li>
<li><strong>Expected Behavior</strong>: What should happen</li>
<li><strong>Actual Behavior</strong>: What actually happens</li>
<li><strong>Error Messages</strong>: Full stack traces</li>
<li><strong>Logs</strong>: Relevant log output</li>
<li><strong>Screenshots</strong>: If applicable</li>
</ul>
<h2>Recognition</h2>
<p>Contributors will be recognized in:</p>
<ul>
<li>Release notes</li>
<li>Contributors list in README</li>
<li>Commit history</li>
</ul>
<hr>
<h1>📜 License</h1>
<h2>MIT License</h2>
<p>Copyright (c) 2025 OVIE-web</p>
<p>Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:</p>
<p>The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.</p>
<p><strong>THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.</strong></p>
<p><strong>IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.</strong></p>
<h2>What This Means</h2>
<p>✅ <strong>You CAN</strong>:</p>
<ul>
<li>Use the software for any purpose</li>
<li>Copy, modify, and distribute the software</li>
<li>Use it in commercial projects</li>
<li>Use it in private projects</li>
</ul>
<p>❌ <strong>You CANNOT</strong>:</p>
<ul>
<li>Hold the authors liable for issues</li>
<li>Claim the software as your own</li>
<li>Remove the copyright notice</li>
<li>Use proprietary names without permission</li>
</ul>
<h2>How to Use This License</h2>
<p>When using this software, include the following notice in your project:</p>
<pre><code>Crypto Trading Bot
Copyright (c) 2025 OVIE-web

Licensed under the MIT License - see LICENSE file for details
</code></pre>
<h2>License File Location</h2>
<p><strong>File</strong>: <code>LICENSE</code></p>
<p>Full license text available in the repository root.</p>
<hr>
<h2>🔗 Related Pages</h2>
<ul>
<li><strong><a href=>GitHub Actions CI/CD</a></strong> - Automated testing</li>
<li><strong><a href=>Linting &amp; Code Quality</a></strong> - Code standards</li>
<li><strong><a href=>Testing Framework</a></strong> - How to write tests</li>
<li><strong><a href=>Project Setup</a></strong> - Installation guide</li>
</ul>
<hr>
<h2>📞 Get Help</h2>
<ul>
<li><strong>Issues</strong>: <a href="https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/issues">GitHub Issues</a></li>
<li><strong>Discussions</strong>: <a href="https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot/discussions">GitHub Discussions</a></li>
<li><strong>Email</strong>: oviemsaniyo30@gmail.com</li>
</ul>
<hr>
<p><strong>Last Updated</strong>: February 2026<br>
<strong>Status</strong>: Production Ready<br>
<strong>License</strong>: MIT<br>
<strong>Copyright</strong>: 2025 OVIE-web</p>
<p>✅ Open source, welcoming to contributors</p></body></html><!--EndFragment-->
</body>
</html>
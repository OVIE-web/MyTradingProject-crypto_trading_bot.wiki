<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🧰 Testing Framework</h1>
<blockquote>
<p><strong>Comprehensive testing guide using pytest with 59 tests and 45.44% coverage</strong></p>
</blockquote>
<hr>
<h2>Overview</h2>
<p>The project uses <strong>pytest</strong> for testing with comprehensive coverage for unit, integration, and database tests.</p>
<p><strong>Current Status</strong>:</p>
<ul>
<li>Tests: 59 passed, 1 skipped</li>
<li>Coverage: 45.44%</li>
<li>Target: 70%+ minimum, 85%+ goal</li>
</ul>
<hr>
<h2>Test Structure</h2>
<pre><code>tests/
├── __init__.py
├── test_settings.py               # Configuration tests
├── test_data_loader.py            # Data loading
├── test_feature_engineer.py       # Indicator calculations
├── test_model_manager.py          # ML pipeline
├── test_backtester.py             # Backtesting
├── test_binance_manager.py        # Exchange integration
├── test_bot_runner.py             # Bot orchestration
├── test_db.py                     # Database models
├── test_train_only.py             # Model training
├── test_wait_for_postgres.py      # Connection handling
└── notifications/
    ├── test_notification.py       # Email alerts
    └── test_notifier.py           # Telegram alerts
</code></pre>
<hr>
<h2>Running Tests</h2>
<h3>Basic Commands</h3>
<pre><code class="language-bash"># All tests with verbose output
uv run pytest -v

# Specific test file
uv run pytest tests/test_settings.py -v

# Specific test function
uv run pytest tests/test_settings.py::test_get_env_missing_required -v

# Tests matching pattern
uv run pytest -k "feature_engineer" -v

# Stop on first failure
uv run pytest -x

# Show print statements
uv run pytest -s
</code></pre>
<h3>Coverage Reports</h3>
<pre><code class="language-bash"># Generate coverage
uv run pytest --cov=src --cov-report=html

# View HTML report
open htmlcov/index.html

# Terminal report with missing lines
uv run pytest --cov=src --cov-report=term-missing
</code></pre>
<h3>Advanced Options</h3>
<pre><code class="language-bash"># Parallel execution (fast)

# Profile slow tests
uv run pytest --durations=10

# Run only failed tests
uv run pytest --lf

# Failed first, then others
uv run pytest --ff

# Very verbose output
uv run pytest -vv

# Stop on first failure
uv run pytest -x
</code></pre>
<hr>
<h2>Writing Tests</h2>
<h3>Test Template</h3>
<pre><code class="language-python">import pytest
from unittest.mock import patch, MagicMock

class TestFeatureName:
    """Test suite for feature_name module."""
    
    @pytest.fixture
    def sample_data(self):
        """Provide sample data for tests."""
        return {"price": 100, "volume": 1000}
    
    def test_happy_path(self, sample_data):
        """Test successful operation."""
        result = function_under_test(sample_data)
        assert result is not None
        assert result["status"] == "success"
    
    def test_error_handling(self):
        """Test error conditions."""
        with pytest.raises(ValueError):
            function_under_test(invalid_input)
    
    @pytest.mark.parametrize("input,expected", [
        (100, 2),
        (200, 4),
        (300, 6),
    ])
    def test_multiple_cases(self, input, expected):
        """Test multiple input cases."""
        assert function_under_test(input) == expected
</code></pre>
<hr>
<h2>Fixtures (Reusable Test Data)</h2>
<pre><code class="language-python">@pytest.fixture
def sample_ohlcv_data():
    """Provide sample OHLCV market data."""
    import pandas as pd
    import numpy as np
    
    np.random.seed(42)
    return pd.DataFrame({
        'open': np.random.uniform(100, 200, 50),
        'high': np.random.uniform(100, 200, 50),
        'low': np.random.uniform(100, 200, 50),
        'close': np.random.uniform(100, 200, 50),
        'volume': np.random.uniform(1000, 2000, 50),
    })

def test_calculate_indicators(sample_ohlcv_data):
    """Test indicator calculation with fixture."""
    result = calculate_technical_indicators(sample_ohlcv_data)
    assert 'rsi' in result.columns
    assert 'sma_20' in result.columns
</code></pre>
<hr>
<h2>Mocking External Dependencies</h2>
<pre><code class="language-python">from unittest.mock import Mock, patch

def test_api_call():
    """Test with mocked API."""
    with patch('requests.get') as mock_get:
        mock_get.return_value.status_code = 200
        mock_get.return_value.json.return_value = {'price': 50000}
        
        result = fetch_price('BTCUSDT')
        
        assert result == 50000
        mock_get.assert_called_once()

def test_database_save():
    """Test database operation with mock."""
    mock_db = MagicMock()
    
    save_trade(mock_db, trade_data)
    
    mock_db.add.assert_called_once()
    mock_db.commit.assert_called_once()
</code></pre>
<hr>
<h2>Async Tests</h2>
<pre><code class="language-python">@pytest.mark.asyncio
async def test_async_function():
    """Test async functions."""
    result = await async_function()
    assert result is not None
</code></pre>
<hr>
<h2>Test Categories</h2>
<h3>Unit Tests (Most Tests)</h3>
<p>Test individual functions in isolation.</p>
<pre><code class="language-python">def test_calculate_rsi():
    """Test RSI calculation."""
    prices = [100, 101, 102, 103, 102, 101]
    rsi = calculate_rsi(prices, period=3)
    assert 0 &lt;= rsi &lt;= 100
</code></pre>
<h3>Integration Tests</h3>
<p>Test multiple components working together.</p>
<pre><code class="language-python">def test_feature_engineering_pipeline():
    """Test complete feature engineering."""
    data = load_sample_data()
    features = calculate_technical_indicators(data)
    normalized = normalize_features(features)
    
    assert normalized.shape[0] &gt; 0
    assert 'rsi' in normalized.columns
</code></pre>
<h3>Database Tests</h3>
<pre><code class="language-python">def test_trade_storage_and_retrieval(db_session):
    """Test database operations."""
    trade = Trade(
        symbol="BTCUSDT",
        side="BUY",
        quantity=0.1,
        price=50000.0
    )
    db_session.add(trade)
    db_session.commit()
    
    retrieved = db_session.query(Trade).first()
    assert retrieved.symbol == "BTCUSDT"
</code></pre>
<hr>
<h2>Best Practices</h2>
<h3>DO ✅</h3>
<pre><code class="language-python"># ✅ Clear test names
def test_calculate_rsi_with_small_dataset():
    pass

# ✅ One assertion per test (or related assertions)
def test_position_sizing():
    size = calculate_position_size(10000, 2.0)
    assert size &gt; 0
    assert size &lt; 10000

# ✅ Use fixtures
@pytest.fixture
def market_data():
    return load_sample_data()

# ✅ Parametrize for multiple cases
@pytest.mark.parametrize("input,expected", [(1, 2), (2, 4)])

# ✅ Test error paths
with pytest.raises(ValueError):
    function(invalid_input)
</code></pre>
<h3>DON'T ❌</h3>
<pre><code class="language-python"># ❌ Vague test names
def test_stuff():
    pass

# ❌ Test multiple things
def test_features_and_model_and_trading():
    pass

# ❌ Hardcoded values (unclear purpose)
assert result == 42

# ❌ Tests dependent on order
# Tests should be independent

# ❌ Slow tests without reason
def test_that_takes_30_seconds():
    pass
</code></pre>
<hr>
<h2>Coverage Targets</h2>

Module | Current | Target
-- | -- | --
data_loader.py | 60%+ | 85%+
feature_engineer.py | 78%+ | 90%+
model_manager.py | 52%+ | 80%+
backtester.py | 83%+ | 95%+
Overall | 45.44% | 70%+


<hr>
<h2>Pre-Commit Testing</h2>
<p>Before committing, run:</p>
<pre><code class="language-bash"># All tests
uv run pytest -v

# With coverage
uv run pytest --cov=src --cov-report=html

# Quick check (fail fast)
uv run pytest -x
</code></pre>
<hr>
<h2>🔗 Related Pages</h2>
<ul>
<li><strong><a href="https://claude.ai/chat/local-development-guide">Local Development Guide</a></strong> - Development setup</li>
<li><strong><a href="https://claude.ai/chat/github-actions-cicd">GitHub Actions CI/CD</a></strong> - Automated testing</li>
<li><strong><a href="https://claude.ai/chat/linting-code-quality">Linting &amp; Code Quality</a></strong> - Code standards</li>
</ul>
<hr>
<p><strong>Last Updated</strong>: February 19, 2026<br>
<strong>Status</strong>: Production Ready<br>
<strong>Test Count</strong>: 60<br>
<strong>Coverage</strong>: 45.44%<br>
<strong>Target</strong>: 85%+</p>
<p>✅ Comprehensive test coverage with pytest</p></body></html><!--EndFragment-->
</body>
</html># 🧰 Testing Framework

> **Comprehensive testing guide using pytest with 59 tests and 45.44% coverage**

---

## Overview

The project uses **pytest** for testing with comprehensive coverage for unit, integration, and database tests.

**Current Status**:
- Tests: 59 passed, 1 skipped
- Coverage: 45.44%
- Target: 70%+ minimum, 85%+ goal

---

## Test Structure

```
tests/
├── __init__.py
├── test_settings.py               # Configuration tests
├── test_data_loader.py            # Data loading
├── test_feature_engineer.py       # Indicator calculations
├── test_model_manager.py          # ML pipeline
├── test_backtester.py             # Backtesting
├── test_binance_manager.py        # Exchange integration
├── test_bot_runner.py             # Bot orchestration
├── test_db.py                     # Database models
├── test_train_only.py             # Model training
├── test_wait_for_postgres.py      # Connection handling
└── notifications/
    ├── test_notification.py       # Email alerts
    └── test_notifier.py           # Telegram alerts
```

---

## Running Tests

### Basic Commands

```bash
# All tests with verbose output
uv run pytest -v

# Specific test file
uv run pytest tests/test_settings.py -v

# Specific test function
uv run pytest tests/test_settings.py::test_get_env_missing_required -v

# Tests matching pattern
uv run pytest -k "feature_engineer" -v

# Stop on first failure
uv run pytest -x

# Show print statements
uv run pytest -s
```

### Coverage Reports

```bash
# Generate coverage
uv run pytest --cov=src --cov-report=html

# View HTML report
open htmlcov/index.html

# Terminal report with missing lines
uv run pytest --cov=src --cov-report=term-missing
```

### Advanced Options

```bash

# Profile slow tests
uv run pytest --durations=10

# Run only failed tests
uv run pytest --lf

# Failed first, then others
uv run pytest --ff

# Very verbose output
uv run pytest -vv

# Stop on first failure
uv run pytest -x
```

---

## Writing Tests

### Test Template

```python
import pytest
from unittest.mock import patch, MagicMock

class TestFeatureName:
    """Test suite for feature_name module."""
    
    @pytest.fixture
    def sample_data(self):
        """Provide sample data for tests."""
        return {"price": 100, "volume": 1000}
    
    def test_happy_path(self, sample_data):
        """Test successful operation."""
        result = function_under_test(sample_data)
        assert result is not None
        assert result["status"] == "success"
    
    def test_error_handling(self):
        """Test error conditions."""
        with pytest.raises(ValueError):
            function_under_test(invalid_input)
    
    @pytest.mark.parametrize("input,expected", [
        (100, 2),
        (200, 4),
        (300, 6),
    ])
    def test_multiple_cases(self, input, expected):
        """Test multiple input cases."""
        assert function_under_test(input) == expected
```

---

## Fixtures (Reusable Test Data)

```python
@pytest.fixture
def sample_ohlcv_data():
    """Provide sample OHLCV market data."""
    import pandas as pd
    import numpy as np
    
    np.random.seed(42)
    return pd.DataFrame({
        'open': np.random.uniform(100, 200, 50),
        'high': np.random.uniform(100, 200, 50),
        'low': np.random.uniform(100, 200, 50),
        'close': np.random.uniform(100, 200, 50),
        'volume': np.random.uniform(1000, 2000, 50),
    })

def test_calculate_indicators(sample_ohlcv_data):
    """Test indicator calculation with fixture."""
    result = calculate_technical_indicators(sample_ohlcv_data)
    assert 'rsi' in result.columns
    assert 'sma_20' in result.columns
```

---

## Mocking External Dependencies

```python
from unittest.mock import Mock, patch

def test_api_call():
    """Test with mocked API."""
    with patch('requests.get') as mock_get:
        mock_get.return_value.status_code = 200
        mock_get.return_value.json.return_value = {'price': 50000}
        
        result = fetch_price('BTCUSDT')
        
        assert result == 50000
        mock_get.assert_called_once()

def test_database_save():
    """Test database operation with mock."""
    mock_db = MagicMock()
    
    save_trade(mock_db, trade_data)
    
    mock_db.add.assert_called_once()
    mock_db.commit.assert_called_once()
```

---

## Async Tests

```python
@pytest.mark.asyncio
async def test_async_function():
    """Test async functions."""
    result = await async_function()
    assert result is not None
```

---

## Test Categories

### Unit Tests (Most Tests)

Test individual functions in isolation.

```python
def test_calculate_rsi():
    """Test RSI calculation."""
    prices = [100, 101, 102, 103, 102, 101]
    rsi = calculate_rsi(prices, period=3)
    assert 0 <= rsi <= 100
```

### Integration Tests

Test multiple components working together.

```python
def test_feature_engineering_pipeline():
    """Test complete feature engineering."""
    data = load_sample_data()
    features = calculate_technical_indicators(data)
    normalized = normalize_features(features)
    
    assert normalized.shape[0] > 0
    assert 'rsi' in normalized.columns
```

### Database Tests

```python
def test_trade_storage_and_retrieval(db_session):
    """Test database operations."""
    trade = Trade(
        symbol="BTCUSDT",
        side="BUY",
        quantity=0.1,
        price=50000.0
    )
    db_session.add(trade)
    db_session.commit()
    
    retrieved = db_session.query(Trade).first()
    assert retrieved.symbol == "BTCUSDT"
```

---

## Best Practices

### DO ✅

```python
# ✅ Clear test names
def test_calculate_rsi_with_small_dataset():
    pass

# ✅ One assertion per test (or related assertions)
def test_position_sizing():
    size = calculate_position_size(10000, 2.0)
    assert size > 0
    assert size < 10000

# ✅ Use fixtures
@pytest.fixture
def market_data():
    return load_sample_data()

# ✅ Parametrize for multiple cases
@pytest.mark.parametrize("input,expected", [(1, 2), (2, 4)])

# ✅ Test error paths
with pytest.raises(ValueError):
    function(invalid_input)
```

### DON'T ❌

```python
# ❌ Vague test names
def test_stuff():
    pass

# ❌ Test multiple things
def test_features_and_model_and_trading():
    pass

# ❌ Hardcoded values (unclear purpose)
assert result == 42

# ❌ Tests dependent on order
# Tests should be independent

# ❌ Slow tests without reason
def test_that_takes_30_seconds():
    pass
```

---

## Coverage Targets

| Module | Current | Target |
|--------|---------|--------|
| data_loader.py | 60%+ | 85%+ |
| feature_engineer.py | 78%+ | 90%+ |
| model_manager.py | 52%+ | 80%+ |
| backtester.py | 83%+ | 95%+ |
| **Overall** | **45.44%** | **70%+** |

---

## Pre-Commit Testing

Before committing, run:

```bash
# All tests
uv run pytest -v

# With coverage
uv run pytest --cov=src --cov-report=html

# Quick check (fail fast)
uv run pytest -x
```

---

## 🔗 Related Pages

- **[[Local Development Guide]](local-development-guide)** - Development setup
- **[[GitHub Actions CI/CD]](github-actions-cicd)** - Automated testing
- **[[Linting & Code Quality]](linting-code-quality)** - Code standards

---

**Last Updated**: February 2026  
**Status**: Production Ready  
**Test Count**: 60  
**Coverage**: 45.44%  
**Target**: 85%+

✅ Comprehensive test coverage with pytest
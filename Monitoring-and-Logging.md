<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📈 Monitoring &amp; Logging</h1>
<blockquote>
<p><strong>Complete guide to monitoring, logging, debugging, and troubleshooting</strong></p>
</blockquote>
<hr>
<h2>Logging Architecture</h2>
<h3>Log Levels</h3>

Level | Severity | Use Case
-- | -- | --
DEBUG | 10 | Detailed diagnostic information
INFO | 20 | Confirmation of successful events
WARNING | 30 | Warning, something unexpected
ERROR | 40 | Error, but system continues
CRITICAL | 50 | Critical error, system may fail


<hr>
<h2>🔗 Related Pages</h2>
<ul>
<li><strong><a href=Local Development Guide</a></strong> - Development setup</li>
<li><strong><a href=Docker &amp; Deployment</a></strong> - Container management</li>
<li><strong><a href=GitHub Actions CI/CD</a></strong> - Automated testing</li>
</ul>
<hr>
<p><strong>Last Updated</strong>: February 19, 2026<br>
<strong>Status</strong>: Production Ready<br>
<strong>Log Format</strong>: Structured JSON support<br>
<strong>Monitoring</strong>: Real-time dashboard available</p>
<p>✅ Complete monitoring and logging system</p></body></html><!--EndFragment-->
</body>
</html># 📈 Monitoring & Logging

> **Complete guide to monitoring, logging, debugging, and troubleshooting**

---

## Logging Architecture

### Log Levels

| Level | Severity | Use Case |
|-------|----------|----------|
| DEBUG | 10 | Detailed diagnostic information |
| INFO | 20 | Confirmation of successful events |
| WARNING | 30 | Warning, something unexpected |
| ERROR | 40 | Error, but system continues |
| CRITICAL | 50 | Critical error, system may fail |

### Configuration

**File**: `src/settings.py`

```python
import logging

# Get logger
logger = logging.getLogger(__name__)

# Configure logging level
LOG_LEVEL = os.getenv("LOG_LEVEL", "INFO")
logging.basicConfig(level=LOG_LEVEL)
```

**Environment Variable**:

```env
LOG_LEVEL=DEBUG      # development
LOG_LEVEL=INFO       # production
```

---

## Logging Best Practices

### Correct Logging

```python
import logging

logger = logging.getLogger(__name__)

class BinanceManager:
    def place_order(self, symbol: str, side: str, qty: float) -> dict:
        """Place order with proper logging."""
        logger.info(f"Placing {side} order for {symbol}")
        
        try:
            order = self.api.create_order(symbol, side, qty)
            logger.info(f"Order placed: {order['orderId']}")
            return order
            
        except InsufficientBalance:
            logger.warning(f"Insufficient balance for {symbol}")
            return None
            
        except ConnectionError as e:
            logger.error(f"Connection failed: {e}")
            raise
            
        except Exception as e:
            logger.critical(f"Unexpected error: {e}", exc_info=True)
            raise
```

### What NOT to Log

```python
# ❌ Never log secrets
logger.debug(f"API Key: {api_key}")
logger.error(f"DB Password: {db_password}")

# ❌ Don't log sensitive user data
logger.info(f"User credit card: {card_number}")

# ✅ Log safely
logger.info(f"API Key: {api_key[:8]}...***")
logger.info("Connected to Binance API")
logger.info(f"Order placed: {order_id}")
```

---

## Docker Logging

### View Logs

```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f api

# Last 50 lines
docker-compose logs --tail=50 api

# With timestamps
docker-compose logs -f --timestamps

# Follow logs with grep
docker-compose logs -f api | grep "ERROR"
```

### Log Drivers

```yaml
# In docker-compose.yml
services:
  api:
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
```

---

## Application Monitoring

### Health Checks

```bash
# Check API health
curl http://localhost:8000/docs

# Check database
psql -h localhost -U postgres -d crypto_trading_bot -c "SELECT 1;"

# Check all services
docker-compose ps

# Check service logs for errors
docker-compose logs | grep -i error
```

### Performance Metrics

```python
import time
import logging

logger = logging.getLogger(__name__)

def log_performance(func):
    """Decorator to log function execution time."""
    def wrapper(*args, **kwargs):
        start = time.time()
        try:
            result = func(*args, **kwargs)
            elapsed = time.time() - start
            logger.info(f"{func.__name__} took {elapsed:.2f}s")
            return result
        except Exception as e:
            elapsed = time.time() - start
            logger.error(f"{func.__name__} failed after {elapsed:.2f}s: {e}")
            raise
    return wrapper

@log_performance
def calculate_indicators(data):
    """Calculate with performance logging."""
    return data.copy()
```

---

## Error Tracking

### Structured Logging

```python
import logging
import json
from datetime import datetime

logger = logging.getLogger(__name__)

def log_trade_execution(trade_data: dict, status: str, error: str = None):
    """Log trade with structured format."""
    log_entry = {
        "timestamp": datetime.now().isoformat(),
        "event": "trade_execution",
        "symbol": trade_data.get("symbol"),
        "side": trade_data.get("side"),
        "quantity": trade_data.get("quantity"),
        "status": status,
        "error": error,
    }
    
    if status == "success":
        logger.info(json.dumps(log_entry))
    else:
        logger.error(json.dumps(log_entry))
```

### Exception Logging

```python
def execute_trade(symbol: str, side: str, qty: float) -> bool:
    """Execute trade with proper exception logging."""
    try:
        logger.info(f"Executing {side} {symbol}")
        order = binance.place_order(symbol, side, qty)
        logger.info(f"✅ Trade executed: {order['orderId']}")
        return True
        
    except Exception as e:
        logger.exception(f"Trade execution failed")  # Logs full traceback
        return False
```

---

## Monitoring Dashboard

### Streamlit Dashboard Features

```python
# src/streamlit_app.py

import streamlit as st
import pandas as pd
from src.db import get_trades

st.title("Trading Bot Dashboard")

# Key metrics
col1, col2, col3 = st.columns(3)
with col1:
    st.metric("Balance", "$10,234.50")
with col2:
    st.metric("P&L", "+$234.50", "+2.3%")
with col3:
    st.metric("Win Rate", "52%")

# Trade history
st.subheader("Recent Trades")
trades = get_trades(limit=10)
st.dataframe(trades)

# Performance chart
st.subheader("Equity Curve")
st.line_chart(equity_data)
```

### Accessing Dashboard

```bash
# Local development
http://localhost:8501

# Docker
docker-compose logs -f streamlit
```

---

## Troubleshooting

### High Memory Usage

```bash
# Check container memory
docker stats

# Find memory-intensive process
docker-compose exec api top

# Limit memory in docker-compose
services:
  api:
    deploy:
      resources:
        limits:
          memory: 512M
        reservations:
          memory: 256M

# Restart container
docker-compose restart api
```

### Database Connection Issues

```bash
# Check PostgreSQL logs
docker-compose logs postgres

# Test connection
psql -h localhost -U postgres -d crypto_trading_bot -c "SELECT 1;"

# Inside container
docker-compose exec postgres psql -U postgres -c "SELECT 1;"

# Restart database
docker-compose restart postgres

# Check connection string
echo $DATABASE_URL
```

### API Not Responding

```bash
# Check API logs
docker-compose logs -f api

# Test endpoint
curl -v http://localhost:8000/docs

# Check if port is in use
lsof -i :8000

# Kill process on port
kill -9 <PID>

# Restart API
docker-compose restart api
```

### Tests Failing

```bash
# Run tests with verbose output
uv run pytest -vv

# Check database is running
docker-compose ps postgres

# Run single test
uv run pytest tests/test_settings.py::test_function -vv

# View full traceback
uv run pytest --tb=long
```

---

## Logging Tips

### Use Context Managers for Resources

```python
import logging

logger = logging.getLogger(__name__)

@contextmanager
def log_operation(operation: str):
    """Context manager for logging operations."""
    logger.info(f"Starting: {operation}")
    try:
        yield
        logger.info(f"✅ Completed: {operation}")
    except Exception as e:
        logger.error(f"❌ Failed: {operation} - {e}", exc_info=True)
        raise

# Usage
with log_operation("data processing"):
    process_data()
```

### Structured Exception Logging

```python
import traceback

try:
    risky_operation()
except Exception as e:
    logger.error(
        "Operation failed",
        extra={
            "error_type": type(e).__name__,
            "error_message": str(e),
            "traceback": traceback.format_exc(),
        }
    )
```

### Performance Logging

```python
import time

start = time.time()
result = expensive_operation()
duration = time.time() - start

if duration > 5.0:
    logger.warning(f"Slow operation took {duration:.2f}s")
else:
    logger.debug(f"Operation took {duration:.2f}s")
```

---

## Common Issues & Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| **No logs appearing** | LOG_LEVEL too high | Set `LOG_LEVEL=DEBUG` |
| **Too many logs** | LOG_LEVEL too low | Set `LOG_LEVEL=INFO` |
| **Secrets in logs** | Logging sensitive data | Use safe logging practices |
| **Logs not persisting** | Container removed | Use named volumes |
| **API errors not logged** | Exception not caught | Add try/except with logging |
| **Database not responding** | Connection timeout | Check PostgreSQL status |
| **Memory leak** | Resource not freed | Use context managers |

---

## 🔗 Related Pages

- **[[Local Development Guide]](local-development-guide)** - Development setup
- **[[Docker & Deployment]](docker-deployment)** - Container management
- **[[GitHub Actions CI/CD]](github-actions-cicd)** - Automated testing

---

**Last Updated**: February 19, 2026  
**Status**: Production Ready  
**Log Format**: Structured JSON support  
**Monitoring**: Real-time dashboard available

✅ Complete monitoring and logging system
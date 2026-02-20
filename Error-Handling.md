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
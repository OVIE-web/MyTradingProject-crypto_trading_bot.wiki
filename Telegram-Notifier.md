<hr>
<h2>📢 Telegram Alerts</h2>
<h3>Overview</h3>
<p>Asynchronous Telegram notifications using the Bot API with automatic retries and exponential backoff.</p>
<p><strong>File</strong>: <code>src/notifier.py::TelegramNotifier</code><br>
<strong>Type</strong>: Async (non-blocking)<br>
<strong>Retries</strong>: Up to 3 attempts with exponential backoff</p>
<h3>Setup</h3>
<h4>1. Create Telegram Bot</h4>
<ol>
<li><strong>Open Telegram</strong> and search for <code>@BotFather</code></li>
<li><strong>Send</strong> <code>/newbot</code></li>
<li><strong>Follow prompts</strong>:
<ul>
<li>Bot name: e.g., "Crypto Trading Bot"</li>
<li>Bot username: e.g., "my_crypto_trading_bot" (must end with "bot")</li>
</ul>
</li>
<li><strong>Copy token</strong> provided:
<pre><code>Use this token to access the HTTP API:123456789:ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefgh
</code></pre></li>
</ol>
<h4>2. Get Your Chat ID</h4>
<ol>
<li><strong>Send</strong> <code>/start</code> to your bot</li>
<li><strong>Find your ID</strong> from response or use:
<pre><code>https://api.telegram.org/bot{TOKEN}/getUpdates
</code></pre>Look for <code>"id":</code> in the response</li>
</ol>
<h4>3. Configure .env</h4>
<pre><code class="language-env">TELEGRAM_BOT_TOKEN=123456789:ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefgh
TELEGRAM_CHAT_ID=your_telegram_id_here
</code></pre>
<h3>Usage</h3>
<pre><code class="language-python">from src.notifier import TelegramNotifier
import asyncio

# Initialize notifier
notifier = TelegramNotifier(max_retries=3)

# Send async message (non-blocking)
success = await notifier.send_message("🟢 BUY signal: BTCUSDT @ $50000")

if success:
    print("Message sent!")
else:
    print("Failed to send message")
</code></pre>
<h3>Implementation Details</h3>
<h4>Class: TelegramNotifier</h4>
<pre><code class="language-python">class TelegramNotifier:
    """Handles asynchronous Telegram notifications with retries."""
    
    def __init__(self, max_retries: int = 3) -&gt; None:
        """
        Initialize Telegram notifier.
        
        Args:
            max_retries: Number of retry attempts (default: 3)
        """
        self.token = os.getenv("TELEGRAM_BOT_TOKEN")
        self.chat_id = os.getenv("TELEGRAM_CHAT_ID")
        self.enabled = bool(self.token and self.chat_id)
        self.bot = Bot(token=self.token) if self.enabled else None
        self.max_retries = max_retries
</code></pre>
<p><strong>Parameters</strong>:</p>
<ul>
<li><code>max_retries</code> (int): Number of retry attempts before giving up (default: 3)</li>
</ul>
<p><strong>Attributes</strong>:</p>
<ul>
<li><code>enabled</code> (bool): True if both token and chat_id are configured</li>
<li><code>bot</code> (Bot): Telegram Bot instance (None if disabled)</li>
</ul>
<h4>Method: send_message</h4>
<pre><code class="language-python">async def send_message(self, message: str) -&gt; bool:
    """
    Send Telegram message asynchronously with retry mechanism.
    
    Args:
        message: Message text to send
        
    Returns:
        bool: True if sent successfully, False otherwise
    """
</code></pre>
<p><strong>Behavior</strong>:</p>
<ol>
<li>Check if enabled</li>
<li>Attempt to send message</li>
<li>On failure, retry with exponential backoff</li>
<li>Log all attempts</li>
</ol>
<p><strong>Returns</strong>: <code>True</code> if sent, <code>False</code> if all retries exhausted</p>
<h4>Retry Logic with Exponential Backoff</h4>
<pre><code class="language-python">def _backoff_delay(attempt: int, base: float = 1.0, cap: float = 30.0) -&gt; float:
    """Calculate exponential backoff with jitter."""
    exp = min(cap, base * (2 ** (attempt - 1)))
    return float(exp / 2 + random.uniform(0, exp / 2))
</code></pre>
<p><strong>Backoff Schedule</strong>:</p>

Attempt | Formula | Delay Range | Example
-- | -- | -- | --
1 | 2^0 = 1s | 0-1s | ~0.5s
2 | 2^1 = 2s | 1-2s | ~1.5s
3 | 2^2 = 4s | 2-4s | ~3s
4+ | Capped at 30s | 15-30s | ~22s


<hr>
<p><strong>Last Updated</strong>: February 2026<br>
<strong>Status</strong>: Production Ready<br>
<strong>Telegram</strong>: Async with 3 retries<br>
<strong>Email</strong>: Sync with 3 retries<br>
<strong>Backoff</strong>: Exponential with jitter</p>
<p>✅ Both channels optional and non-blocking to bot operation</p></body></html><!--EndFragment-->
</body>
</html># 💬 Notification System

> **Real-time alerts for trade execution, errors, and important events**

---
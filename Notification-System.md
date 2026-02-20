<html>
<body>
<!--StartFragment--><html><head></head><body><h1>💬 Notification System</h1>
<blockquote>
<p><strong>Real-time alerts for trade execution, errors, and important events</strong></p>
</blockquote>
<hr>
<h2>Overview</h2>
<p>The Notification System keeps you informed about trading activity through multiple channels. Supports <strong>Telegram</strong> and <strong>Email</strong> with automatic retries and exponential backoff.</p>
<p><strong>Current Status</strong>:</p>
<ul>
<li>✅ Telegram alerts (async with retries)</li>
<li>✅ Email alerts (sync with retries)</li>
<li>✅ Exponential backoff on failures</li>
<li>✅ Optional channels (configure as needed)</li>
</ul>
<hr>
<h2>📊 Architecture</h2>
<pre><code>Trading Event (Trade, Error, Alert)
        ↓
Notifier (Routes to enabled channels)
        ↓
    ├─→ TelegramNotifier (Async + Retries)
    │
    └─→ Email Notifier (Sync + Retries)
        ↓
    User Receives Alert
</code></pre>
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

## Overview

The Notification System keeps you informed about trading activity through multiple channels. Supports **Telegram** and **Email** with automatic retries and exponential backoff.

**Current Status**: 
- ✅ Telegram alerts (async with retries)
- ✅ Email alerts (sync with retries)
- ✅ Exponential backoff on failures
- ✅ Optional channels (configure as needed)

---

## 📊 Architecture

```
Trading Event (Trade, Error, Alert)
        ↓
Notifier (Routes to enabled channels)
        ↓
    ├─→ TelegramNotifier (Async + Retries)
    │
    └─→ Email Notifier (Sync + Retries)
        ↓
    User Receives Alert
```

---

## 📢 Telegram Alerts

### Overview

Asynchronous Telegram notifications using the Bot API with automatic retries and exponential backoff.

**File**: `src/notifier.py::TelegramNotifier`  
**Type**: Async (non-blocking)  
**Retries**: Up to 3 attempts with exponential backoff

### Setup

#### 1. Create Telegram Bot

1. **Open Telegram** and search for `@BotFather`
2. **Send** `/newbot`
3. **Follow prompts**:
   - Bot name: e.g., "Crypto Trading Bot"
   - Bot username: e.g., "my_crypto_trading_bot" (must end with "bot")
4. **Copy token** provided:
   ```
   Use this token to access the HTTP API:
   123456789:ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefgh
   ```

#### 2. Get Your Chat ID

1. **Send** `/start` to your bot
2. **Find your ID** from response or use:
   ```
   https://api.telegram.org/bot{TOKEN}/getUpdates
   ```
   Look for `"id":` in the response

#### 3. Configure .env

```env
TELEGRAM_BOT_TOKEN=123456789:ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefgh
TELEGRAM_CHAT_ID=your_telegram_id_here
```

### Usage

```python
from src.notifier import TelegramNotifier
import asyncio

# Initialize notifier
notifier = TelegramNotifier(max_retries=3)

# Send async message (non-blocking)
success = await notifier.send_message("🟢 BUY signal: BTCUSDT @ $50000")

if success:
    print("Message sent!")
else:
    print("Failed to send message")
```

### Implementation Details

#### Class: TelegramNotifier

```python
class TelegramNotifier:
    """Handles asynchronous Telegram notifications with retries."""
    
    def __init__(self, max_retries: int = 3) -> None:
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
```

**Parameters**:
- `max_retries` (int): Number of retry attempts before giving up (default: 3)

**Attributes**:
- `enabled` (bool): True if both token and chat_id are configured
- `bot` (Bot): Telegram Bot instance (None if disabled)

#### Method: send_message

```python
async def send_message(self, message: str) -> bool:
    """
    Send Telegram message asynchronously with retry mechanism.
    
    Args:
        message: Message text to send
        
    Returns:
        bool: True if sent successfully, False otherwise
    """
```

**Behavior**:
1. Check if enabled
2. Attempt to send message
3. On failure, retry with exponential backoff
4. Log all attempts

**Returns**: `True` if sent, `False` if all retries exhausted

#### Retry Logic with Exponential Backoff

```python
def _backoff_delay(attempt: int, base: float = 1.0, cap: float = 30.0) -> float:
    """Calculate exponential backoff with jitter."""
    exp = min(cap, base * (2 ** (attempt - 1)))
    return float(exp / 2 + random.uniform(0, exp / 2))
```

**Backoff Schedule**:

| Attempt | Formula | Delay Range | Example |
|---------|---------|------------|---------|
| 1 | 2^0 = 1s | 0-1s | ~0.5s |
| 2 | 2^1 = 2s | 1-2s | ~1.5s |
| 3 | 2^2 = 4s | 2-4s | ~3s |
| 4+ | Capped at 30s | 15-30s | ~22s |

**With jitter** to prevent thundering herd

### Example Alerts

```python
# Trade execution alert
await notifier.send_message("🟢 BUY signal: BTCUSDT @ $50000\nQuantity: 0.1 BTC")

# Error alert
await notifier.send_message("❌ Trade failed: Insufficient balance")

# Portfolio update
await notifier.send_message("📊 Portfolio P&L: +$234.50 (+2.3%)")

# Risk alert
await notifier.send_message("⚠️ Daily loss limit reached: -$200")
```

---

## 📧 Email Alerts

### Overview

Synchronous email notifications using SMTP with automatic retries and exponential backoff.

**File**: `src/notifier.py::send_email_notification`  
**Type**: Sync (blocking)  
**Retries**: Up to 3 attempts with exponential backoff

### Setup

#### Using Gmail

1. **Enable 2-Factor Authentication** in Google Account
2. **Create App Password**:
   - Go to [[myaccount.google.com](https://myaccount.google.com/)](https://myaccount.google.com)
   - Security → App Passwords
   - Select "Mail" and "Windows Computer"
   - Copy password generated
3. **Configure .env**:
   ```env
   SMTP_HOST=smtp.gmail.com
   SMTP_PORT=587
   SMTP_USER=your_email@gmail.com
   SMTP_PASS=your_app_password  # Not your Gmail password!
   EMAIL_TO=recipient@gmail.com
   ```

#### Using Other Providers

**Outlook/Hotmail**:
```env
SMTP_HOST=smtp.outlook.com
SMTP_PORT=587
SMTP_USER=your_email@outlook.com
SMTP_PASS=your_password
EMAIL_TO=recipient@outlook.com
```

**SendGrid**:
```env
SMTP_HOST=smtp.sendgrid.net
SMTP_PORT=587
SMTP_USER=apikey
SMTP_PASS=your_sendgrid_api_key
EMAIL_TO=your_email@example.com
```

### Usage

```python
from src.notifier import send_email_notification

# Send email alert
success = send_email_notification(
    subject="Trading Alert: BUY Signal",
    message="🟢 BUY signal generated for BTCUSDT @ $50000\nQuantity: 0.1 BTC"
)

if success:
    print("Email sent!")
else:
    print("Failed to send email")
```

### Implementation Details

#### Function: send_email_notification

```python
def send_email_notification(
    subject: str,
    message: str,
    max_retries: int = 3
) -> bool:
    """
    Send email using SMTP with retry logic.
    
    Args:
        subject: Email subject line
        message: Email body content
        max_retries: Number of retry attempts (default: 3)
        
    Returns:
        bool: True if sent successfully, False otherwise
    """
```

**Parameters**:
- `subject` (str): Email subject line
- `message` (str): Email body text
- `max_retries` (int): Retry attempts (default: 3)

**Returns**: `True` if sent, `False` if all retries exhausted

#### Email Format

```python
msg = MIMEText(message)
msg["Subject"] = subject
msg["From"] = user
msg["To"] = to_email
```

**Headers**:
- Subject: Alert title
- From: Configured SMTP user
- To: Configured recipient email

#### [Retry Logic](https://claude.ai/chat/99b07d16-8bde-4167-9b01-50ea5e78d593#retry-logic-with-exponential-backoff)

Same exponential backoff as Telegram (see [Retry Logic](#retry-logic-with-exponential-backoff))

**Connection Process**:
1. Connect to SMTP host with TLS
2. Authenticate with credentials
3. Send email
4. Close connection

### Example Alerts

```python
# Trade execution
send_email_notification(
    subject="Trading Alert: BUY Signal Executed",
    message="Your BUY signal has been executed.\n\nDetails:\nSymbol: BTCUSDT\nPrice: $50000\nQuantity: 0.1 BTC"
)

# Error notification
send_email_notification(
    subject="Trading Error: Insufficient Balance",
    message="Trade execution failed due to insufficient balance.\n\nError: Need $5000, Have $3000"
)

# Daily summary
send_email_notification(
    subject="Daily Trading Summary",
    message="Today's Performance:\nTrades: 5\nWins: 3\nLosses: 2\nProfit: +$234.50"
)
```

---

## 🔔 Unified Notifier (notifier.py)

### Overview

The `notifier.py` module provides both async and sync notification functions integrated into the bot.

**File**: `src/notifier.py`  
**Exports**:
- `TelegramNotifier` class (async)
- `send_email_notification()` function (sync)

### Combined Usage

```python
from src.notifier import TelegramNotifier, send_email_notification
import asyncio

async def send_alerts(message: str, subject: str = "Trading Alert"):
    """Send alerts through all enabled channels."""
    
    # Initialize Telegram notifier
    telegram = TelegramNotifier(max_retries=3)
    
    # Send Telegram alert (async, non-blocking)
    telegram_ok = await telegram.send_message(message)
    
    # Send Email alert (sync, blocking)
    email_ok = send_email_notification(subject, message)
    
    return {
        "telegram": telegram_ok,
        "email": email_ok
    }

# Use in bot
results = await send_alerts(
    message="🟢 BUY signal: BTCUSDT @ $50000",
    subject="Trading Alert"
)

print(f"Telegram: {results['telegram']}, Email: {results['email']}")
```

---

## 📋 Fallback Notification (notification.py)

### Overview

The `notification.py` module provides fallback sync functions for simple notifications.

**File**: `src/notification.py`  
**Functions**:
- `send_telegram_notification(message)` - Sync Telegram (requests library)
- `send_email_notification(subject, message)` - Sync email (SMTP)

### Implementation

#### Telegram (Sync Fallback)

```python
def send_telegram_notification(message: str) -> bool:
    """Sync fallback Telegram notification via requests."""
    token = os.getenv("TELEGRAM_BOT_TOKEN")
    chat_id = os.getenv("TELEGRAM_CHAT_ID")
    
    if not token or not chat_id:
        logger.error("Missing Telegram configuration.")
        return False
    
    url = f"https://api.telegram.org/bot{token}/sendMessage"
    payload = {"chat_id": chat_id, "text": message}
    
    try:
        response = requests.post(url, json=payload)
        if response.status_code != 200:
            logger.error(f"Telegram API error: {response.status_code}")
            return False
        logger.info(f"Telegram notification sent: '{message}'")
        return True
    except Exception as e:
        logger.error(f"Failed to send Telegram notification: {e}")
        return False
```

**Uses**: `requests` library (simpler than python-telegram-bot)

#### Email (Sync)

```python
def send_email_notification(subject: str, message: str) -> bool:
    """Sync fallback email notification."""
    host = os.getenv("SMTP_HOST")
    port = int(os.getenv("SMTP_PORT", 587))
    user = os.getenv("SMTP_USER")
    password = os.getenv("SMTP_PASS")
    to_email = os.getenv("EMAIL_TO")
    
    if not (host and user and password and to_email):
        logger.error("Missing email configuration.")
        return False
    
    msg = MIMEText(message)
    msg["Subject"] = subject
    msg["From"] = user
    msg["To"] = to_email
    
    try:
        with smtplib.SMTP(host, port) as server:
            server.starttls()
            server.login(user, password)
            server.sendmail(user, to_email, msg.as_string())
        logger.info(f"✅ Email notification sent: {subject}")
        return True
    except Exception as e:
        logger.error(f"Failed to send email notification: {e}")
        return False
```

---

## ⚙️ Configuration Reference

### Environment Variables

```env
# ==========================================
# TELEGRAM
# ==========================================
TELEGRAM_BOT_TOKEN=123456789:ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefgh
TELEGRAM_CHAT_ID=your_telegram_id

# ==========================================
# EMAIL / SMTP
# ==========================================
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_app_password  # For Gmail, use app password
EMAIL_TO=recipient@gmail.com
```

### Required vs Optional

| Channel | Required | Optional | Default |
|---------|----------|----------|---------|
| **Telegram** | TELEGRAM_BOT_TOKEN | TELEGRAM_CHAT_ID | Disabled if missing |
| **Email** | SMTP_HOST, SMTP_USER, SMTP_PASS, EMAIL_TO | SMTP_PORT | 587 |

**Both channels are optional** - configure only what you need.

---

## 🚀 Usage Examples

### Trade Execution Notification

```python
from src.notifier import TelegramNotifier, send_email_notification

async def notify_trade_executed(symbol: str, side: str, price: float, qty: float):
    """Notify about trade execution."""
    
    message = f"🟢 {side} Order Executed\n\nSymbol: {symbol}\nPrice: ${price:,.2f}\nQuantity: {qty}"
    
    telegram = TelegramNotifier()
    await telegram.send_message(message)
    
    send_email_notification(
        subject=f"Trade Executed: {side} {symbol}",
        message=message
    )
```

### Error/Risk Alert

```python
async def notify_error(error_message: str):
    """Notify about critical errors."""
    
    message = f"❌ Error: {error_message}"
    
    telegram = TelegramNotifier()
    await telegram.send_message(message)
    
    send_email_notification(
        subject="Trading Bot Error",
        message=message
    )
```

### Portfolio Update

```python
async def notify_portfolio_update(pnl: float, pnl_pct: float):
    """Send portfolio update."""
    
    emoji = "🟢" if pnl > 0 else "🔴"
    message = f"{emoji} Portfolio Update\n\nP&L: ${pnl:,.2f} ({pnl_pct:+.2f}%)"
    
    telegram = TelegramNotifier()
    await telegram.send_message(message)
```

---

## 📊 Logging

Both notification systems log all attempts:

```python
logger.info("Telegram message sent: '...'")
logger.error("Attempt 1 failed to send Telegram message: ...")
logger.warning("Retrying in 1.50s...")
logger.error("All retry attempts exhausted for Telegram message.")
```

**Log levels**:
- `INFO`: Successful sends
- `WARNING`: Retry attempts
- `ERROR`: Configuration errors, API errors, final failures

**View logs**:
```bash
# Docker
docker-compose logs -f api

# Local development
# Check console output or log file
```

---

## ⚠️ Error Handling

### Configuration Errors

If Telegram token or email config is missing:
```python
logger.error("Missing Telegram configuration.")
logger.error("Missing SMTP configuration.")
```

Notifications gracefully disabled without crashing bot.

### API Errors

**Telegram API error**:
```python
logger.error(f"Telegram API error: {response.status_code} - {response.text}")
```

**Email SMTP error**:
```python
logger.error(f"Attempt 1 failed to send email: SMTP authentication failed")
logger.warning("Retrying email in 1.50s...")
```

### Retry Exhaustion

After max retries:
```python
logger.error("All retry attempts exhausted for Telegram message.")
logger.error("All retry attempts exhausted. Email not sent.")
```

Bot continues operating - notifications are non-critical.

---

## 🧪 Testing

### Manual Testing

**Test Telegram**:
```python
import asyncio
from src.notifier import TelegramNotifier

async def test():
    notifier = TelegramNotifier()
    result = await notifier.send_message("Test message")
    print(f"Sent: {result}")

asyncio.run(test())
```

**Test Email**:
```python
from src.notifier import send_email_notification

result = send_email_notification(
    subject="Test Email",
    message="This is a test message"
)
print(f"Sent: {result}")
```

### Verify Configuration

```bash
# Check if tokens/credentials are set
echo $TELEGRAM_BOT_TOKEN
echo $SMTP_HOST

# Or from Python
import os
print(os.getenv("TELEGRAM_BOT_TOKEN"))
print(os.getenv("SMTP_HOST"))
```

---

## 🔗 Related Pages

- **[[Project Setup](https://claude.ai/chat/project-setup)](project-setup)** - Configure Telegram and Email
- **[[Local Development Guide](https://claude.ai/chat/local-development-guide)](local-development-guide)** - Run notifications locally
- **[[Troubleshooting](https://claude.ai/chat/troubleshooting)](troubleshooting)** - Debug notification issues

---

## 🆘 Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| **Telegram not working** | Missing token or chat_id | Check .env, verify with @BotFather |
| **Email not sending** | Wrong SMTP credentials | Test with `telnet smtp.gmail.com 587` |
| **Gmail SMTP fails** | Using account password instead of app password | [[Create app password](https://myaccount.google.com/apppasswords)](https://myaccount.google.com/apppasswords) |
| **Port 587 refused** | ISP/Firewall blocking | Contact ISP or use port 25/465 |
| **All retries fail** | Network issue | Check internet connection, API status |
| **No logs appearing** | Log level too high | Set `LOG_LEVEL=DEBUG` in .env |

---

**Last Updated**: February 2026  
**Status**: Production Ready  
**Telegram**: Async with 3 retries  
**Email**: Sync with 3 retries  
**Backoff**: Exponential with jitter

✅ Both channels optional and non-blocking to bot operation
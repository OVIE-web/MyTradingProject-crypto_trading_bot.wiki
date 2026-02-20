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
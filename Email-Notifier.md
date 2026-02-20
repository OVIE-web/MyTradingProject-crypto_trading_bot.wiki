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

#### [Retry Logic](retry-logic-with-exponential-backoff)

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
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
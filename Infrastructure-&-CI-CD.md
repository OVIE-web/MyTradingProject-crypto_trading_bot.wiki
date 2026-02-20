<html>
<body>
<!--StartFragment--><html><head></head><body><h1>⚙️ Infrastructure &amp; CI/CD</h1>
<blockquote>
<p><strong>Complete guide to CI/CD pipeline, code quality, dependencies, secrets, and model registry</strong></p>
</blockquote>
<hr>
<h2>📋 Table of Contents</h2>
<ol>
<li><a href=>GitHub Actions CI/CD</a></li>
<li><a href=>Linting &amp; Code Quality</a></li>
<li><a href=>Dependency Management</a></li>
<li><a href=>PostgreSQL Model Registry</a></li>
<li><a href=>Secrets Management</a></li>
</ol>
<hr>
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


<h2>Configuration</h2>
<p><strong>Enable/Disable Registry</strong>:</p>
<pre><code class="language-env"># Disable (default)
USE_MODEL_REGISTRY=false

# Enable
USE_MODEL_REGISTRY=true
</code></pre>
<h2>Python API</h2>
<h3>Class: ModelRegistry</h3>
<p><strong>File</strong>: <code>src/model_registry.py</code></p>
<pre><code class="language-python">from src.model_registry import ModelRegistry

# Initialize registry
registry = ModelRegistry(dsn=None)  # Uses DATABASE_URL from .env
</code></pre>
<h3>Methods</h3>
<h4>register_model</h4>
<pre><code class="language-python">def register_model(
    model_name: str,
    model_path: str,
    accuracy: float,
    params: dict,
) -&gt; None:
    """Register a new model in the registry."""
</code></pre>
<p><strong>Usage</strong>:</p>
<pre><code class="language-python">registry = ModelRegistry()

registry.register_model(
    model_name="xgboost_signal_model",
    model_path="src/models/xgboost_model.json",
    accuracy=0.58,
    params={
        "n_estimators": 100,
        "max_depth": 6,
        "learning_rate": 0.1,
    }
)
</code></pre>
<h4>get_model</h4>
<pre><code class="language-python">def get_model(model_name: str) -&gt; dict | None:
    """Retrieve most recent model by name."""
</code></pre>
<p><strong>Usage</strong>:</p>
<pre><code class="language-python">model_data = registry.get_model("xgboost_signal_model")

if model_data:
    print(f"Model: {model_data['model_name']}")
    print(f"Accuracy: {model_data['accuracy']}")
else:
    print("Model not found")
</code></pre>
<p><strong>Returns</strong>:</p>
<pre><code class="language-python">{
    'id': 1,
    'model_name': 'xgboost_signal_model',
    'model_path': 'src/models/xgboost_model.json',
    'accuracy': 0.58,
    'params': {'n_estimators': 100, 'max_depth': 6},
    'created_at': datetime(2026, 2, 19, 14, 30, 0),
}
</code></pre>
<h4>list_models</h4>
<pre><code class="language-python">def list_models() -&gt; list[dict]:
    """List the most recent entry for each model name."""
</code></pre>
<p><strong>Usage</strong>:</p>
<pre><code class="language-python">all_models = registry.list_models()

for model in all_models:
    print(f"{model['model_name']}: {model['accuracy']:.4f}")
</code></pre>
<h4>delete_model</h4>
<pre><code class="language-python">def delete_model(model_name: str) -&gt; bool:
    """Delete all entries for a given model name."""
</code></pre>
<p><strong>Usage</strong>:</p>
<pre><code class="language-python">success = registry.delete_model("xgboost_signal_model")

if success:
    print("Model deleted")
else:
    print("Model not found")
</code></pre>
<h3>Context Manager Support</h3>
<pre><code class="language-python"># ✅ Recommended: Use context manager
with ModelRegistry() as registry:
    registry.register_model(
        model_name="my_model",
        model_path="path/to/model.json",
        accuracy=0.59,
        params={"key": "value"}
    )
    # Connection auto-closes
</code></pre>
<h2>Complete Workflow Example</h2>
<pre><code class="language-python">from src.model_registry import ModelRegistry
from src.model_manager import train_xgboost_model
import os

# 1. Train model
X_train, X_test, y_train, y_test = prepare_data()
model, metadata = train_xgboost_model(X_train, y_train, X_test, y_test)

# 2. Register in database
if os.getenv("USE_MODEL_REGISTRY") == "true":
    registry = ModelRegistry()
    
    registry.register_model(
        model_name=metadata["model_name"],
        model_path=metadata["model_path"],
        accuracy=metadata["accuracy"],
        params=model.get_params()
    )
    
    print("✅ Model registered in database")

# 3. Retrieve for inference
registry = ModelRegistry()
model_info = registry.get_model("xgboost_signal_model")

if model_info:
    print(f"Using model: {model_info['model_name']}")
    print(f"Accuracy: {model_info['accuracy']:.4f}")
</code></pre>
<h2>Querying the Database</h2>
<p><strong>Connect to database</strong>:</p>
<pre><code class="language-bash">psql -h localhost -U postgres -d crypto_trading_bot
</code></pre>
<p><strong>List all models</strong>:</p>
<pre><code class="language-sql">SELECT id, model_name, accuracy, created_at
FROM model_registry
ORDER BY created_at DESC;
</code></pre>
<p><strong>Get latest model per name</strong>:</p>
<pre><code class="language-sql">SELECT DISTINCT ON (model_name)
    id, model_name, accuracy, created_at
FROM model_registry
ORDER BY model_name, created_at DESC;
</code></pre>
<hr>
<h1>🔐 Secrets Management</h1>
<h2>Overview</h2>
<p>Secrets (API keys, passwords, tokens) are managed through environment variables defined in <code>.env</code> file. Never commit secrets to Git.</p>
<p><strong>Current Implementation</strong>:</p>
<ul>
<li>✅ Environment-based secrets</li>
<li>✅ .env.example template</li>
<li>✅ .env in .gitignore</li>
<li>✅ Python-dotenv for loading</li>
<li>✅ Type-safe settings</li>
</ul>
<h2>Secrets Categories</h2>
<h3>Exchange &amp; Trading</h3>
<pre><code class="language-env"># Binance API credentials
BINANCE_API_KEY=your_api_key_here
BINANCE_API_SECRET=your_api_secret_here
BINANCE_TESTNET=false
</code></pre>
<p><strong>⚠️ Security</strong>:</p>
<ul>
<li>Never share API keys</li>
<li>Use IP restrictions on Binance</li>
<li>Rotate quarterly</li>
<li>Use separate keys for dev/prod</li>
</ul>
<h3>Database &amp; Storage</h3>
<pre><code class="language-env"># PostgreSQL credentials
DATABASE_URL=postgresql://postgres:password@localhost:5432/crypto_trading_bot
POSTGRES_USER=postgres
POSTGRES_PASSWORD=secure_password
POSTGRES_DB=crypto_trading_bot
</code></pre>
<p><strong>⚠️ Security</strong>:</p>
<ul>
<li>Use strong passwords (16+ characters)</li>
<li>Different passwords for dev/prod</li>
<li>Never use default "postgres"</li>
<li>Restrict database access by IP</li>
</ul>
<h3>Notifications</h3>
<pre><code class="language-env"># Telegram Bot
TELEGRAM_BOT_TOKEN=123456789:ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefgh
TELEGRAM_CHAT_ID=your_telegram_id

# Email/SMTP
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_app_password
EMAIL_TO=recipient@gmail.com
</code></pre>
<p><strong>⚠️ Security</strong>:</p>
<ul>
<li>Use Gmail app password, not account password</li>
<li>Enable 2FA on email account</li>
<li>Restrict email access to specific recipients</li>
</ul>
<h2>.env vs .env.example</h2>
<h3>.env (Never Commit)</h3>
<p><strong>Contains</strong>: Real secrets<br>
<strong>Storage</strong>: Local machine only<br>
<strong>Committed</strong>: ❌ NO</p>
<pre><code class="language-env">BINANCE_API_KEY=abc123xyz789
POSTGRES_PASSWORD=MySecurePassword123!
TELEGRAM_BOT_TOKEN=actual_token_here
</code></pre>
<h3>.env.example (Template, Commit This)</h3>
<p><strong>Contains</strong>: Placeholder values<br>
<strong>Storage</strong>: Git repository<br>
<strong>Committed</strong>: ✅ YES</p>
<pre><code class="language-env">BINANCE_API_KEY=your_api_key_here
POSTGRES_PASSWORD=secure_password
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
</code></pre>
<h3>Setup Workflow</h3>
<pre><code class="language-bash"># 1. Copy template
cp .env.example .env

# 2. Edit with real values
nano .env

# 3. Never commit
git add -A
git commit -m "feat: add feature"
# .env is automatically excluded
</code></pre>
<h2>Loading Secrets: python-dotenv</h2>
<h3>Configuration</h3>
<p><strong>File</strong>: <code>src/settings.py</code></p>
<pre><code class="language-python">from dotenv import load_dotenv
import os

# Load .env file
load_dotenv()

class Settings:
    """Application settings from environment variables."""
    
    BINANCE_API_KEY = os.getenv("BINANCE_API_KEY")
    BINANCE_API_SECRET = os.getenv("BINANCE_API_SECRET")
    DATABASE_URL = os.getenv("DATABASE_URL")
    TELEGRAM_BOT_TOKEN = os.getenv("TELEGRAM_BOT_TOKEN")
</code></pre>
<h3>Accessing Secrets in Code</h3>
<pre><code class="language-python">from src.settings import settings

# ✅ Correct
api_key = settings.BINANCE_API_KEY
db_url = settings.DATABASE_URL

# ❌ Never
api_key = "hardcoded_key_123"  # Security disaster!
</code></pre>
<h2>Best Practices</h2>
<h3>DO ✅</h3>
<ul>
<li>✅ Use <code>.env.example</code> as template</li>
<li>✅ Use different secrets for dev/prod</li>
<li>✅ Rotate secrets quarterly</li>
<li>✅ Use strong passwords (16+ chars)</li>
<li>✅ Enable 2FA on accounts</li>
<li>✅ Restrict API key permissions</li>
<li>✅ Use environment variables in CI/CD</li>
</ul>
<h3>DON'T ❌</h3>
<ul>
<li>❌ Commit <code>.env</code> to Git</li>
<li>❌ Hardcode secrets in code</li>
<li>❌ Share secrets in chat/email</li>
<li>❌ Use same secrets for dev/prod</li>
<li>❌ Use weak passwords</li>
<li>❌ Log secret values</li>
<li>❌ Grant unnecessary permissions</li>
</ul>
<h2>Binance API Key Security</h2>
<h3>Setup with IP Restriction</h3>
<ol>
<li><strong>Go to</strong> <a href="https://www.binance.com/en/account/api-management">Binance API Management</a></li>
<li><strong>Create Key</strong>:
<ul>
<li>Label: "Crypto Trading Bot Dev"</li>
<li>Restrict this key to specified IPs</li>
</ul>
</li>
<li><strong>Add Your IP</strong>:
<ul>
<li>Home IP or VPS IP only</li>
<li>Update if IP changes</li>
</ul>
</li>
<li><strong>Restrict Permissions</strong>:
<ul>
<li>✅ Enable Reading</li>
<li>✅ Enable Spot &amp; Margin Trading (if needed)</li>
<li>❌ Disable Withdrawal</li>
</ul>
</li>
</ol>
<h3>Using Keys in Code</h3>
<pre><code class="language-python">from src.settings import settings

class BinanceManager:
    def __init__(self):
        self.api_key = settings.BINANCE_API_KEY
        self.api_secret = settings.BINANCE_API_SECRET
        # Never log these values!
</code></pre>
<h2>GitHub Secrets (CI/CD)</h2>
<h3>For GitHub Actions</h3>
<p>Store sensitive data in GitHub repository secrets:</p>
<ol>
<li><strong>Go to</strong> Repository Settings → Secrets and variables → Actions</li>
<li><strong>Add Secret</strong>:
<ul>
<li>Name: <code>BINANCE_API_KEY</code></li>
<li>Value: Your actual key</li>
</ul>
</li>
<li><strong>Use in Workflow</strong>:
<pre><code class="language-yaml">- run: |    export BINANCE_API_KEY=${{ secrets.BINANCE_API_KEY }}    python src/test.py
</code></pre></li>
</ol>
<p><strong>Benefits</strong>:</p>
<ul>
<li>✅ Encrypted storage</li>
<li>✅ Only accessible in workflows</li>
<li>✅ Visible in logs as <code>***</code></li>
</ul>
<h2>Environment-Based Configuration</h2>
<h3>Development</h3>
<pre><code class="language-env">ENVIRONMENT=development
DEBUG=true
LOG_LEVEL=DEBUG
BINANCE_TESTNET=true
</code></pre>
<h3>Production</h3>
<pre><code class="language-env">ENVIRONMENT=production
DEBUG=false
LOG_LEVEL=INFO
BINANCE_TESTNET=false
</code></pre>
<hr>
<h2>🔗 Related Pages</h2>
<ul>
<li><strong><a href="https://claude.ai/chat/project-setup">Project Setup</a></strong> - Initial configuration</li>
<li><strong><a href="https://claude.ai/chat/testing-framework">Testing Framework</a></strong> - Test standards</li>
<li><strong><a href="https://claude.ai/chat/local-development-guide">Local Development Guide</a></strong> - Development setup</li>
</ul>
<hr>
<p><strong>Last Updated</strong>: February 19, 2026<br>
<strong>Status</strong>: Production Ready<br>
<strong>Python Version</strong>: 3.12+<br>
<strong>Database</strong>: PostgreSQL 16</p>
<p>✅ All infrastructure components automated and secured</p></body></html><!--EndFragment-->
</body>
</html><html>
<body>
<!--StartFragment--><html><head></head><body><h1>⚙️ Infrastructure &amp; CI/CD</h1>
<blockquote>
<p><strong>Complete guide to CI/CD pipeline, code quality, dependencies, secrets, and model registry</strong></p>
</blockquote>
<hr>
<h2>📋 Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/99b07d16-8bde-4167-9b01-50ea5e78d593#github-actions-cicd">GitHub Actions CI/CD</a></li>
<li><a href="https://claude.ai/chat/99b07d16-8bde-4167-9b01-50ea5e78d593#linting--code-quality">Linting &amp; Code Quality</a></li>
<li><a href="https://claude.ai/chat/99b07d16-8bde-4167-9b01-50ea5e78d593#dependency-management">Dependency Management</a></li>
<li><a href="https://claude.ai/chat/99b07d16-8bde-4167-9b01-50ea5e78d593#postgresql-model-registry">PostgreSQL Model Registry</a></li>
<li><a href="https://claude.ai/chat/99b07d16-8bde-4167-9b01-50ea5e78d593#secrets-management">Secrets Management</a></li>
</ol>
<hr>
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


<h2>Configuration</h2>
<p><strong>Enable/Disable Registry</strong>:</p>
<pre><code class="language-env"># Disable (default)
USE_MODEL_REGISTRY=false

# Enable
USE_MODEL_REGISTRY=true
</code></pre>
<h2>Python API</h2>
<h3>Class: ModelRegistry</h3>
<p><strong>File</strong>: <code>src/model_registry.py</code></p>
<pre><code class="language-python">from src.model_registry import ModelRegistry

# Initialize registry
registry = ModelRegistry(dsn=None)  # Uses DATABASE_URL from .env
</code></pre>
<h3>Methods</h3>
<h4>register_model</h4>
<pre><code class="language-python">def register_model(
    model_name: str,
    model_path: str,
    accuracy: float,
    params: dict,
) -&gt; None:
    """Register a new model in the registry."""
</code></pre>
<p><strong>Usage</strong>:</p>
<pre><code class="language-python">registry = ModelRegistry()

registry.register_model(
    model_name="xgboost_signal_model",
    model_path="src/models/xgboost_model.json",
    accuracy=0.58,
    params={
        "n_estimators": 100,
        "max_depth": 6,
        "learning_rate": 0.1,
    }
)
</code></pre>
<h4>get_model</h4>
<pre><code class="language-python">def get_model(model_name: str) -&gt; dict | None:
    """Retrieve most recent model by name."""
</code></pre>
<p><strong>Usage</strong>:</p>
<pre><code class="language-python">model_data = registry.get_model("xgboost_signal_model")

if model_data:
    print(f"Model: {model_data['model_name']}")
    print(f"Accuracy: {model_data['accuracy']}")
else:
    print("Model not found")
</code></pre>
<p><strong>Returns</strong>:</p>
<pre><code class="language-python">{
    'id': 1,
    'model_name': 'xgboost_signal_model',
    'model_path': 'src/models/xgboost_model.json',
    'accuracy': 0.58,
    'params': {'n_estimators': 100, 'max_depth': 6},
    'created_at': datetime(2026, 2, 19, 14, 30, 0),
}
</code></pre>
<h4>list_models</h4>
<pre><code class="language-python">def list_models() -&gt; list[dict]:
    """List the most recent entry for each model name."""
</code></pre>
<p><strong>Usage</strong>:</p>
<pre><code class="language-python">all_models = registry.list_models()

for model in all_models:
    print(f"{model['model_name']}: {model['accuracy']:.4f}")
</code></pre>
<h4>delete_model</h4>
<pre><code class="language-python">def delete_model(model_name: str) -&gt; bool:
    """Delete all entries for a given model name."""
</code></pre>
<p><strong>Usage</strong>:</p>
<pre><code class="language-python">success = registry.delete_model("xgboost_signal_model")

if success:
    print("Model deleted")
else:
    print("Model not found")
</code></pre>
<h3>Context Manager Support</h3>
<pre><code class="language-python"># ✅ Recommended: Use context manager
with ModelRegistry() as registry:
    registry.register_model(
        model_name="my_model",
        model_path="path/to/model.json",
        accuracy=0.59,
        params={"key": "value"}
    )
    # Connection auto-closes
</code></pre>
<h2>Complete Workflow Example</h2>
<pre><code class="language-python">from src.model_registry import ModelRegistry
from src.model_manager import train_xgboost_model
import os

# 1. Train model
X_train, X_test, y_train, y_test = prepare_data()
model, metadata = train_xgboost_model(X_train, y_train, X_test, y_test)

# 2. Register in database
if os.getenv("USE_MODEL_REGISTRY") == "true":
    registry = ModelRegistry()
    
    registry.register_model(
        model_name=metadata["model_name"],
        model_path=metadata["model_path"],
        accuracy=metadata["accuracy"],
        params=model.get_params()
    )
    
    print("✅ Model registered in database")

# 3. Retrieve for inference
registry = ModelRegistry()
model_info = registry.get_model("xgboost_signal_model")

if model_info:
    print(f"Using model: {model_info['model_name']}")
    print(f"Accuracy: {model_info['accuracy']:.4f}")
</code></pre>
<h2>Querying the Database</h2>
<p><strong>Connect to database</strong>:</p>
<pre><code class="language-bash">psql -h localhost -U postgres -d crypto_trading_bot
</code></pre>
<p><strong>List all models</strong>:</p>
<pre><code class="language-sql">SELECT id, model_name, accuracy, created_at
FROM model_registry
ORDER BY created_at DESC;
</code></pre>
<p><strong>Get latest model per name</strong>:</p>
<pre><code class="language-sql">SELECT DISTINCT ON (model_name)
    id, model_name, accuracy, created_at
FROM model_registry
ORDER BY model_name, created_at DESC;
</code></pre>
<hr>
<h1>🔐 Secrets Management</h1>
<h2>Overview</h2>
<p>Secrets (API keys, passwords, tokens) are managed through environment variables defined in <code>.env</code> file. Never commit secrets to Git.</p>
<p><strong>Current Implementation</strong>:</p>
<ul>
<li>✅ Environment-based secrets</li>
<li>✅ .env.example template</li>
<li>✅ .env in .gitignore</li>
<li>✅ Python-dotenv for loading</li>
<li>✅ Type-safe settings</li>
</ul>
<h2>Secrets Categories</h2>
<h3>Exchange &amp; Trading</h3>
<pre><code class="language-env"># Binance API credentials
BINANCE_API_KEY=your_api_key_here
BINANCE_API_SECRET=your_api_secret_here
BINANCE_TESTNET=false
</code></pre>
<p><strong>⚠️ Security</strong>:</p>
<ul>
<li>Never share API keys</li>
<li>Use IP restrictions on Binance</li>
<li>Rotate quarterly</li>
<li>Use separate keys for dev/prod</li>
</ul>
<h3>Database &amp; Storage</h3>
<pre><code class="language-env"># PostgreSQL credentials
DATABASE_URL=postgresql://postgres:password@localhost:5432/crypto_trading_bot
POSTGRES_USER=postgres
POSTGRES_PASSWORD=secure_password
POSTGRES_DB=crypto_trading_bot
</code></pre>
<p><strong>⚠️ Security</strong>:</p>
<ul>
<li>Use strong passwords (16+ characters)</li>
<li>Different passwords for dev/prod</li>
<li>Never use default "postgres"</li>
<li>Restrict database access by IP</li>
</ul>
<h3>Notifications</h3>
<pre><code class="language-env"># Telegram Bot
TELEGRAM_BOT_TOKEN=123456789:ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefgh
TELEGRAM_CHAT_ID=your_telegram_id

# Email/SMTP
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_app_password
EMAIL_TO=recipient@gmail.com
</code></pre>
<p><strong>⚠️ Security</strong>:</p>
<ul>
<li>Use Gmail app password, not account password</li>
<li>Enable 2FA on email account</li>
<li>Restrict email access to specific recipients</li>
</ul>
<h2>.env vs .env.example</h2>
<h3>.env (Never Commit)</h3>
<p><strong>Contains</strong>: Real secrets<br>
<strong>Storage</strong>: Local machine only<br>
<strong>Committed</strong>: ❌ NO</p>
<pre><code class="language-env">BINANCE_API_KEY=abc123xyz789
POSTGRES_PASSWORD=MySecurePassword123!
TELEGRAM_BOT_TOKEN=actual_token_here
</code></pre>
<h3>.env.example (Template, Commit This)</h3>
<p><strong>Contains</strong>: Placeholder values<br>
<strong>Storage</strong>: Git repository<br>
<strong>Committed</strong>: ✅ YES</p>
<pre><code class="language-env">BINANCE_API_KEY=your_api_key_here
POSTGRES_PASSWORD=secure_password
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
</code></pre>
<h3>Setup Workflow</h3>
<pre><code class="language-bash"># 1. Copy template
cp .env.example .env

# 2. Edit with real values
nano .env

# 3. Never commit
git add -A
git commit -m "feat: add feature"
# .env is automatically excluded
</code></pre>
<h2>Loading Secrets: python-dotenv</h2>
<h3>Configuration</h3>
<p><strong>File</strong>: <code>src/settings.py</code></p>
<pre><code class="language-python">from dotenv import load_dotenv
import os

# Load .env file
load_dotenv()

class Settings:
    """Application settings from environment variables."""
    
    BINANCE_API_KEY = os.getenv("BINANCE_API_KEY")
    BINANCE_API_SECRET = os.getenv("BINANCE_API_SECRET")
    DATABASE_URL = os.getenv("DATABASE_URL")
    TELEGRAM_BOT_TOKEN = os.getenv("TELEGRAM_BOT_TOKEN")
</code></pre>
<h3>Accessing Secrets in Code</h3>
<pre><code class="language-python">from src.settings import settings

# ✅ Correct
api_key = settings.BINANCE_API_KEY
db_url = settings.DATABASE_URL

# ❌ Never
api_key = "hardcoded_key_123"  # Security disaster!
</code></pre>
<h2>Best Practices</h2>
<h3>DO ✅</h3>
<ul>
<li>✅ Use <code>.env.example</code> as template</li>
<li>✅ Use different secrets for dev/prod</li>
<li>✅ Rotate secrets quarterly</li>
<li>✅ Use strong passwords (16+ chars)</li>
<li>✅ Enable 2FA on accounts</li>
<li>✅ Restrict API key permissions</li>
<li>✅ Use environment variables in CI/CD</li>
</ul>
<h3>DON'T ❌</h3>
<ul>
<li>❌ Commit <code>.env</code> to Git</li>
<li>❌ Hardcode secrets in code</li>
<li>❌ Share secrets in chat/email</li>
<li>❌ Use same secrets for dev/prod</li>
<li>❌ Use weak passwords</li>
<li>❌ Log secret values</li>
<li>❌ Grant unnecessary permissions</li>
</ul>
<h2>Binance API Key Security</h2>
<h3>Setup with IP Restriction</h3>
<ol>
<li><strong>Go to</strong> <a href="https://www.binance.com/en/account/api-management">Binance API Management</a></li>
<li><strong>Create Key</strong>:
<ul>
<li>Label: "Crypto Trading Bot Dev"</li>
<li>Restrict this key to specified IPs</li>
</ul>
</li>
<li><strong>Add Your IP</strong>:
<ul>
<li>Home IP or VPS IP only</li>
<li>Update if IP changes</li>
</ul>
</li>
<li><strong>Restrict Permissions</strong>:
<ul>
<li>✅ Enable Reading</li>
<li>✅ Enable Spot &amp; Margin Trading (if needed)</li>
<li>❌ Disable Withdrawal</li>
</ul>
</li>
</ol>
<h3>Using Keys in Code</h3>
<pre><code class="language-python">from src.settings import settings

class BinanceManager:
    def __init__(self):
        self.api_key = settings.BINANCE_API_KEY
        self.api_secret = settings.BINANCE_API_SECRET
        # Never log these values!
</code></pre>
<h2>GitHub Secrets (CI/CD)</h2>
<h3>For GitHub Actions</h3>
<p>Store sensitive data in GitHub repository secrets:</p>
<ol>
<li><strong>Go to</strong> Repository Settings → Secrets and variables → Actions</li>
<li><strong>Add Secret</strong>:
<ul>
<li>Name: <code>BINANCE_API_KEY</code></li>
<li>Value: Your actual key</li>
</ul>
</li>
<li><strong>Use in Workflow</strong>:
<pre><code class="language-yaml">- run: |    export BINANCE_API_KEY=${{ secrets.BINANCE_API_KEY }}    python src/test.py
</code></pre></li>
</ol>
<p><strong>Benefits</strong>:</p>
<ul>
<li>✅ Encrypted storage</li>
<li>✅ Only accessible in workflows</li>
<li>✅ Visible in logs as <code>***</code></li>
</ul>
<h2>Environment-Based Configuration</h2>
<h3>Development</h3>
<pre><code class="language-env">ENVIRONMENT=development
DEBUG=true
LOG_LEVEL=DEBUG
BINANCE_TESTNET=true
</code></pre>
<h3>Production</h3>
<pre><code class="language-env">ENVIRONMENT=production
DEBUG=false
LOG_LEVEL=INFO
BINANCE_TESTNET=false
</code></pre>
<hr>
<h2>🔗 Related Pages</h2>
<ul>
<li><strong><a href="https://claude.ai/chat/project-setup">Project Setup</a></strong> - Initial configuration</li>
<li><strong><a href="https://claude.ai/chat/testing-framework">Testing Framework</a></strong> - Test standards</li>
<li><strong><a href="https://claude.ai/chat/local-development-guide">Local Development Guide</a></strong> - Development setup</li>
</ul>
<hr>
<p><strong>Last Updated</strong>: February 2026<br>
<strong>Status</strong>: Production Ready<br>
<strong>Python Version</strong>: 3.12+<br>
<strong>Database</strong>: PostgreSQL 16</p>
<p>✅ All infrastructure components automated and secured</p></body></html><!--EndFragment-->
</body>
</html>
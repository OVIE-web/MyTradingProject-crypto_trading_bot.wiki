<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🧠 Model Registry</h1>
<blockquote>
<p><strong>PostgreSQL-backed system for storing, versioning, and managing trained ML models</strong></p>
</blockquote>
<hr>
<h2>Overview</h2>
<p>The Model Registry is a centralized database for tracking trained models, their performance metrics, hyperparameters, and file locations. It enables model versioning, comparison, and reproducibility.</p>
<p><strong>Current Status</strong>:</p>
<ul>
<li>✅ PostgreSQL 16 database backend</li>
<li>✅ Complete CRUD operations</li>
<li>✅ Model versioning support</li>
<li>✅ Optional (disabled by default, enable via USE_MODEL_REGISTRY)</li>
</ul>
<hr>
<h2>Database Schema</h2>
<h3>model_registry Table</h3>
<pre><code class="language-sql">CREATE TABLE IF NOT EXISTS model_registry (
    id SERIAL PRIMARY KEY,
    model_name TEXT NOT NULL,
    model_path TEXT NOT NULL,
    accuracy DOUBLE PRECISION,
    params JSONB,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT now()
);
</code></pre>
<p><strong>Column Descriptions</strong>:</p>

Column | Type | Purpose | Example
-- | -- | -- | --
id | SERIAL | Unique identifier | 1, 2, 3
model_name | TEXT | Model identifier | "xgboost_signal_model"
model_path | TEXT | File path to model | "src/models/xgboost_model.json"
accuracy | DOUBLE PRECISION | Performance metric | 0.58
params | JSONB | Hyperparameters as JSON | {"n_estimators": 100, "max_depth": 6}
created_at | TIMESTAMP | Creation timestamp | 2026-02-19 14:30:00 UTC


<hr>
<h2>Configuration</h2>
<h3>Enable/Disable Registry</h3>
<p><strong>File</strong>: <code>.env</code></p>
<pre><code class="language-env"># Default: Registry disabled
USE_MODEL_REGISTRY=false

# Enable to use PostgreSQL registry
USE_MODEL_REGISTRY=true
</code></pre>
<h3>Database Connection</h3>
<pre><code class="language-env">DATABASE_URL=postgresql://postgres:password@localhost:5432/crypto_trading_bot
</code></pre>
<hr>
<h2>Python API</h2>
<h3>Class: ModelRegistry</h3>
<p><strong>File</strong>: <code>src/model_registry.py</code></p>
<pre><code class="language-python">from src.model_registry import ModelRegistry

# Initialize registry
registry = ModelRegistry(dsn=None)  # Uses DATABASE_URL from .env
</code></pre>
<h3>Methods</h3>
<h4>1. register_model</h4>
<p>Register a new model in the registry.</p>
<pre><code class="language-python">def register_model(
    model_name: str,
    model_path: str,
    accuracy: float,
    params: dict,
) -&gt; None:
    """Register a new model in the registry."""
</code></pre>
<p><strong>Example</strong>:</p>
<pre><code class="language-python">registry = ModelRegistry()

registry.register_model(
    model_name="xgboost_signal_model",
    model_path="src/models/xgboost_model.json",
    accuracy=0.58,
    params={
        "n_estimators": 100,
        "max_depth": 6,
        "learning_rate": 0.1,
        "subsample": 0.8,
        "colsample_bytree": 0.8,
    }
)
</code></pre>
<p><strong>Logging Output</strong>:</p>
<pre><code>Registered model 'xgboost_signal_model' at src/models/xgboost_model.json (accuracy=0.5800)
</code></pre>
<hr>
<h4>2. get_model</h4>
<p>Retrieve the most recent model by name.</p>
<pre><code class="language-python">def get_model(model_name: str) -&gt; dict | None:
    """Retrieve the most recent model entry by name."""
</code></pre>
<p><strong>Example</strong>:</p>
<pre><code class="language-python">model_data = registry.get_model("xgboost_signal_model")

if model_data:
    print(f"Model: {model_data['model_name']}")
    print(f"Accuracy: {model_data['accuracy']:.4f}")
    print(f"Created: {model_data['created_at']}")
    print(f"Path: {model_data['model_path']}")
else:
    print("Model not found")
</code></pre>
<p><strong>Return Value</strong>:</p>
<pre><code class="language-python">{
    'id': 1,
    'model_name': 'xgboost_signal_model',
    'model_path': 'src/models/xgboost_model.json',
    'accuracy': 0.58,
    'params': {
        'n_estimators': 100,
        'max_depth': 6,
        'learning_rate': 0.1
    },
    'created_at': datetime(2026, 2, 19, 14, 30, 0),
}
</code></pre>
<hr>
<h4>3. list_models</h4>
<p>List the most recent entry for each model name.</p>
<pre><code class="language-python">def list_models() -&gt; list[dict]:
    """List the most recent entry for each model name."""
</code></pre>
<p><strong>Example</strong>:</p>
<pre><code class="language-python">all_models = registry.list_models()

for model in all_models:
    print(f"{model['model_name']}: Accuracy={model['accuracy']:.4f}")
</code></pre>
<p><strong>Return Value</strong>:</p>
<pre><code class="language-python">[
    {
        'id': 2,
        'model_name': 'xgboost_signal_model',
        'accuracy': 0.60,
        'created_at': datetime(2026, 2, 20, 10, 15, 0),
    },
    {
        'id': 3,
        'model_name': 'lstm_model',
        'accuracy': 0.55,
        'created_at': datetime(2026, 2, 19, 9, 0, 0),
    },
]
</code></pre>
<hr>
<h4>4. delete_model</h4>
<p>Delete all entries for a given model name.</p>
<pre><code class="language-python">def delete_model(model_name: str) -&gt; bool:
    """Delete all entries for a given model name."""
</code></pre>
<p><strong>Example</strong>:</p>
<pre><code class="language-python">success = registry.delete_model("old_model")

if success:
    print("Model and all versions deleted")
else:
    print("Model not found")
</code></pre>
<hr>
<h3>Context Manager Pattern (Recommended)</h3>
<p>Always use context manager to ensure connection closes:</p>
<pre><code class="language-python"># ✅ Best practice
with ModelRegistry() as registry:
    registry.register_model(
        model_name="xgboost_signal_model",
        model_path="src/models/xgboost_model.json",
        accuracy=0.59,
        params={"n_estimators": 100}
    )
    models = registry.list_models()
# Connection auto-closes
</code></pre>
<hr>
<h2>Complete Workflow Example</h2>
<h3>Training and Registering a Model</h3>
<pre><code class="language-python">from src.model_registry import ModelRegistry
from src.model_manager import train_xgboost_model
import os

# 1. Train model
X_train, X_test, y_train, y_test = prepare_data()
model, metadata = train_xgboost_model(X_train, y_train, X_test, y_test)

# 2. Register in database (if enabled)
if os.getenv("USE_MODEL_REGISTRY") == "true":
    with ModelRegistry() as registry:
        registry.register_model(
            model_name=metadata["model_name"],
            model_path=metadata["model_path"],
            accuracy=metadata["accuracy"],
            params=model.get_params()
        )
    print("✅ Model registered in database")

# 3. Retrieve for inference
with ModelRegistry() as registry:
    model_info = registry.get_model("xgboost_signal_model")
    
    if model_info:
        print(f"Using model: {model_info['model_name']}")
        print(f"Accuracy: {model_info['accuracy']:.4f}")
        # Load and use model from model_info['model_path']
</code></pre>
<hr>
<h2>Querying the Database</h2>
<h3>Direct PostgreSQL Queries</h3>
<p><strong>Connect to database</strong>:</p>
<pre><code class="language-bash">psql -h localhost -U postgres -d crypto_trading_bot
</code></pre>
<h3>List All Models</h3>
<pre><code class="language-sql">SELECT id, model_name, accuracy, created_at
FROM model_registry
ORDER BY created_at DESC;
</code></pre>
<p><strong>Output</strong>:</p>
<pre><code> id |        model_name         | accuracy |        created_at
----+---------------------------+----------+-------------------
  2 | xgboost_signal_model      |     0.60 | 2026-02-20 14:30:00
  1 | xgboost_signal_model      |     0.58 | 2026-02-19 10:15:00
  3 | lstm_model                |     0.55 | 2026-02-19 09:00:00
</code></pre>
<h3>Get Latest Model Per Name</h3>
<pre><code class="language-sql">SELECT DISTINCT ON (model_name)
    id, model_name, accuracy, created_at
FROM model_registry
ORDER BY model_name, created_at DESC;
</code></pre>
<h3>Get Model Parameters</h3>
<pre><code class="language-sql">SELECT model_name, params
FROM model_registry
WHERE id = 2;
</code></pre>
<p><strong>Output</strong>:</p>
<pre><code>        model_name        |                 params
--------------------------+----------------------------------------
 xgboost_signal_model     | {"n_estimators": 100, "max_depth": 6}
</code></pre>
<hr>
<h2>Model Versioning</h2>
<h3>Multiple Versions of Same Model</h3>
<p>The registry automatically tracks all versions:</p>
<pre><code class="language-python">with ModelRegistry() as registry:
    # Version 1 - Initial model
    registry.register_model(
        model_name="xgboost_signal_model",
        model_path="src/models/xgboost_v1.json",
        accuracy=0.55,
        params={"n_estimators": 50}
    )
    
    # Version 2 - Improved model
    registry.register_model(
        model_name="xgboost_signal_model",
        model_path="src/models/xgboost_v2.json",
        accuracy=0.60,
        params={"n_estimators": 100}
    )
    
    # Get latest version
    latest = registry.get_model("xgboost_signal_model")
    # Returns Version 2 (most recent)
    
    # List all versions
    all_versions = registry.list_models()
</code></pre>
<h3>Comparing Versions</h3>
<pre><code class="language-python">with ModelRegistry() as registry:
    # Query all versions of specific model
    all_models = registry.list_models()
    
    for model in all_models:
        if model['model_name'] == 'xgboost_signal_model':
            print(f"ID: {model['id']}, Accuracy: {model['accuracy']:.4f}")
</code></pre>
<hr>
<h2>Error Handling</h2>
<h3>Missing Configuration</h3>
<pre><code class="language-python">try:
    registry = ModelRegistry()
except RuntimeError as e:
    print(f"Database connection failed: {e}")
    # Registry is optional, app continues without it
</code></pre>
<h3>Model Not Found</h3>
<pre><code class="language-python">with ModelRegistry() as registry:
    model = registry.get_model("nonexistent_model")
    
    if model is None:
        print("Model not found in registry")
</code></pre>
<hr>
<h2>Best Practices</h2>
<h3>DO ✅</h3>
<ul>
<li>✅ Always use context manager</li>
<li>✅ Store full model parameters in <code>params</code> field</li>
<li>✅ Include accuracy or other relevant metrics</li>
<li>✅ Use consistent model naming convention</li>
<li>✅ Archive old models instead of deleting</li>
<li>✅ Store model file path for easy retrieval</li>
</ul>
<h3>DON'T ❌</h3>
<ul>
<li>❌ Leave connection open</li>
<li>❌ Store credentials in params</li>
<li>❌ Use same model name for different models</li>
<li>❌ Delete production models</li>
<li>❌ Hardcode model paths</li>
</ul>
<hr>
<h2>Future Enhancements</h2>
<p><strong>Planned for v1.1.0+</strong>:</p>
<ul>
<li>[ ] Model deployment status tracking</li>
<li>[ ] A/B testing framework</li>
<li>[ ] Automatic model selection based on performance</li>
<li>[ ] Model rollback capability</li>
<li>[ ] Performance comparison dashboard</li>
</ul>
<hr>
<h2>🔗 Related Pages</h2>
<ul>
<li><strong><a href="https:>Feature Engineering</a></strong> - Input features for models</li>
<li><strong><a href="https:>Model Training</a></strong> - Hyperparameter tuning</li>
<li><strong><a href="https:>Predictions &amp; Evaluation</a></strong> - Using trained models</li>
<li><strong><a href="https:>Infrastructure &amp; CI/CD</a></strong> - Database setup</li>
</ul>
<hr>
<p><strong>Last Updated</strong>: February 2026<br>
<strong>Status</strong>: Optional Feature<br>
<strong>Default</strong>: Disabled (enable via USE_MODEL_REGISTRY=true)<br>
<strong>Database</strong>: PostgreSQL 16<br>
<strong>Storage</strong>: model_registry table</p>
<p>✅ Production-ready model versioning system
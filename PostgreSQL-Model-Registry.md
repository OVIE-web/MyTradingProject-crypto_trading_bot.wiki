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
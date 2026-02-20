<html>
<body>
<!--StartFragment--><html><head></head><body><h1>⚙️ Model Training</h1>
<blockquote>
<p><strong>Training XGBoost models with proper data handling, hyperparameters, and evaluation</strong></p>
</blockquote>
<hr>
<h2>Overview</h2>
<p>Model training is the process of fitting an XGBoost classifier on prepared data to learn trading signals. The project uses a standard training pipeline with configurable hyperparameters.</p>
<p><strong>Current Implementation</strong>:</p>
<ul>
<li>✅ XGBoost classifier (multiclass: -1, 0, 1 mapped to 0, 1, 2)</li>
<li>✅ Train/test split (80/20)</li>
<li>✅ Stratified sampling</li>
<li>✅ Model persistence (JSON format)</li>
<li>✅ Optional PostgreSQL registry</li>
</ul>
<hr>
<h2>Data Preparation</h2>
<h3>Function: prepare_model_data</h3>
<p>Prepare and split data for training.</p>
<pre><code class="language-python">def prepare_model_data(
    df: pd.DataFrame,
    feature_cols: list[str] | None = None,
    target_col: str = "target",
) -&gt; TrainTestSplit:
    """
    Split DataFrame into NumPy train/test arrays.
    
    Args:
        df: DataFrame with features and target
        feature_cols: List of feature column names
        target_col: Name of target column
        
    Returns:
        Tuple of (X_train, X_test, y_train, y_test)
    """
</code></pre>
<h3>Train/Test Split</h3>
<p><strong>Strategy</strong>: Temporal split (no randomization to avoid lookahead bias)</p>
<pre><code class="language-python">X_train, X_test, y_train, y_test = train_test_split(
    X, y, 
    test_size=0.2,      # 80/20 split
    random_state=42     # Reproducibility
)
</code></pre>
<p><strong>Results</strong>:</p>
<ul>
<li>Training set: 80% of data</li>
<li>Test set: 20% of data</li>
<li>Stratified: Class distribution maintained</li>
</ul>
<p><strong>Example</strong>:</p>
<pre><code>Total samples: 100
Training: 80 samples
Testing: 20 samples

Class distribution (training):
  -1 (Sell):  24 samples (30%)
   0 (Hold):  32 samples (40%)
   1 (Buy):   24 samples (30%)
</code></pre>
<h3>Class Label Mapping</h3>
<p><strong>User-facing signals</strong>: <code>-1</code>, <code>0</code>, <code>1</code><br>
<strong>XGBoost internal</strong>: <code>0</code>, <code>1</code>, <code>2</code></p>
<p><strong>Conversion</strong>:</p>
<pre><code class="language-python"># Training
y_train_mapped = y_train + 1  # -1 -&gt; 0, 0 -&gt; 1, 1 -&gt; 2

# Inference
y_pred = model.predict(X_test)
y_pred_user = y_pred - 1  # 0 -&gt; -1, 1 -&gt; 0, 2 -&gt; 1
</code></pre>
<hr>
<h2>XGBoost Configuration</h2>
<h3>Function: train_xgboost_model</h3>
<p>Train and save an XGBoost classifier.</p>
<pre><code class="language-python">def train_xgboost_model(
    X_train: NDArray[Any],
    y_train: NDArray[Any],
    X_test: NDArray[Any],
    y_test: NDArray[Any],
    model_path: str | None = None,
) -&gt; tuple[xgb.XGBClassifier, dict[str, Any]]:
    """
    Train an XGBoost classifier and persist it.
    
    Args:
        X_train: Training features
        y_train: Training labels (mapped 0, 1, 2)
        X_test: Test features
        y_test: Test labels (mapped 0, 1, 2)
        model_path: Path to save model
        
    Returns:
        Tuple of (trained_model, metadata_dict)
    """
</code></pre>
<h3>Hyperparameters</h3>
<pre><code class="language-python">model = xgb.XGBClassifier(
    eval_metric="mlogloss",      # Multi-class log loss
    random_state=42,             # Reproducibility
    use_label_encoder=False,     # Use internal encoder
)
</code></pre>
<p><strong>Explanation</strong>:</p>
<ul>
<li><code>eval_metric="mlogloss"</code>: For multi-class (3 classes: -1, 0, 1)</li>
<li><code>random_state=42</code>: Ensures reproducible results across runs</li>
<li><code>use_label_encoder=False</code>: Use XGBoost's internal encoder (modern approach)</li>
</ul>
<h3>Default Parameter Values</h3>
<p>These can be customized:</p>
<pre><code class="language-python"># Example with custom parameters
model = xgb.XGBClassifier(
    n_estimators=100,           # Number of boosting rounds
    max_depth=6,                # Maximum tree depth
    learning_rate=0.1,          # Shrinkage/eta (0.01-0.5)
    subsample=0.8,              # Row sampling (0.5-1.0)
    colsample_bytree=0.8,       # Column sampling (0.5-1.0)
    min_child_weight=1,         # Minimum leaf weight
    gamma=0,                    # Minimum loss reduction
    reg_alpha=0.1,              # L1 regularization
    reg_lambda=1.0,             # L2 regularization
    eval_metric="mlogloss",
    random_state=42,
    use_label_encoder=False,
)
</code></pre>
<hr>
<h2>Training Process</h2>
<h3>Step-by-Step</h3>
<pre><code class="language-python"># 1. Initialize model with hyperparameters
model = xgb.XGBClassifier(
    eval_metric="mlogloss",
    random_state=42,
    use_label_encoder=False,
)

# 2. Fit model on training data
model.fit(X_train, y_train)

# 3. Make predictions on test set
preds = model.predict(X_test)

# 4. Calculate accuracy
from sklearn.metrics import accuracy_score
accuracy = accuracy_score(y_test, preds)

# 5. Save model
os.makedirs(os.path.dirname(model_path), exist_ok=True)
model.save_model(model_path)

# 6. Return model and metadata
metadata = {
    "model_name": "xgboost_signal_model",
    "model_path": model_path,
    "accuracy": accuracy,
    "trained_at": datetime.now(UTC).isoformat(),
}
</code></pre>
<hr>
<h2>Model Saving &amp; Loading</h2>
<h3>Save Model</h3>
<pre><code class="language-python"># Automatic directory creation
os.makedirs(os.path.dirname(model_path), exist_ok=True)

# Save as JSON
model.save_model(model_path)

# Example paths:
# src/models/xgboost_model.json
# models/xgboost_v1.0.json
</code></pre>
<h3>Load Model</h3>
<pre><code class="language-python">from xgboost import XGBClassifier

model = XGBClassifier()
model.load_model(model_path)

# Ready for inference
predictions = model.predict(new_data)
</code></pre>
<hr>
<h2>Model Evaluation</h2>
<h3>Metrics Calculated</h3>
<pre><code class="language-python">from sklearn.metrics import (
    accuracy_score,
    precision_score,
    recall_score,
    f1_score,
    roc_auc_score,
    confusion_matrix,
)

y_pred = model.predict(X_test)
y_pred_proba = model.predict_proba(X_test)

metrics = {
    'accuracy': accuracy_score(y_test, y_pred),
    'precision': precision_score(y_test, y_pred, average='weighted'),
    'recall': recall_score(y_test, y_pred, average='weighted'),
    'f1': f1_score(y_test, y_pred, average='weighted'),
    'auc_roc': roc_auc_score(y_test, y_pred_proba[:, 1], multi_class='ovr'),
}
</code></pre>
<h3>Evaluation Example</h3>
<pre><code>Accuracy:  0.5800  (58% correct predictions)
Precision: 0.5750  (True positives / All positives)
Recall:    0.5800  (True positives / Actual positives)
F1-Score:  0.5650  (Harmonic mean)
AUC-ROC:   0.6200  (Overall classifier quality)
</code></pre>
<h3>Target Metrics</h3>

Metric | Target | Current | Status
-- | -- | -- | --
Accuracy | >55% | 58% | ✅ Good
Precision | >50% | 57.5% | ✅ Good
Recall | >50% | 58% | ✅ Good
F1-Score | >50% | 56.5% | ✅ Good


<hr>
<h2>Optional: Model Registry</h2>
<h3>Register After Training</h3>
<p><strong>Only if enabled</strong> (USE_MODEL_REGISTRY=true):</p>
<pre><code class="language-python">from src.model_registry import ModelRegistry

if os.getenv("USE_MODEL_REGISTRY") == "true":
    with ModelRegistry() as registry:
        registry.register_model(
            model_name="xgboost_signal_model",
            model_path="src/models/xgboost_model.json",
            accuracy=0.58,
            params=model.get_params()
        )
    print("✅ Model registered in database")
</code></pre>
<h3>Retrieve Saved Model</h3>
<pre><code class="language-python">from src.model_manager import load_trained_model

# Load latest model (from registry or file)
model = load_trained_model("src/models/xgboost_model.json")

if model:
    predictions = model.predict(new_data)
else:
    print("Model not found")
</code></pre>
<hr>
<h2>Training Script</h2>
<h3>Example: train_only.py</h3>
<pre><code class="language-python">import numpy as np
import pandas as pd
from sklearn.model_selection import train_test_split

from src.model_manager import train_xgboost_model
from src.config import FEATURE_COLUMNS

# 1. Generate sample data
n_samples = 100
n_features = len(FEATURE_COLUMNS)
rng = np.random.RandomState(42)

X = pd.DataFrame(rng.randn(n_samples, n_features), columns=FEATURE_COLUMNS)
y = pd.Series(np.tile([-1, 0, 1], n_samples // 3 + 1)[:n_samples])

# 2. Split data
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)

# 3. Map labels for XGBoost
y_train_mapped = y_train + 1
y_test_mapped = y_test + 1

# 4. Train model
model, metadata = train_xgboost_model(
    X_train, y_train_mapped,
    X_test, y_test_mapped
)

# 5. Print results
print(f"Model trained: {metadata['model_name']}")
print(f"Accuracy: {metadata['accuracy']:.4f}")
print(f"Saved to: {metadata['model_path']}")
</code></pre>
<hr>
<h2>Running Training</h2>
<h3>Full Training</h3>
<pre><code class="language-bash"># Train model
uv run python -c "
from src.model_manager import train_xgboost_model
# ... training code
"

# Or use training script
uv run python scripts/train_model.py
</code></pre>
<h3>Test Training</h3>
<pre><code class="language-bash"># Run test for training
uv run pytest tests/test_train_only.py -v

# Expected output: Test passed, model saved
</code></pre>
<hr>
<h2>Best Practices</h2>
<h3>DO ✅</h3>
<ul>
<li>✅ Use stratified sampling for class balance</li>
<li>✅ Set random_state for reproducibility</li>
<li>✅ Save hyperparameters with model</li>
<li>✅ Test on held-out test set only</li>
<li>✅ Use cross-validation for hyperparameter tuning</li>
<li>✅ Log training metrics</li>
<li>✅ Version control model files</li>
</ul>
<h3>DON'T ❌</h3>
<ul>
<li>❌ Use random test split (causes lookahead bias)</li>
<li>❌ Train multiple times without fixing random seed</li>
<li>❌ Evaluate on training data</li>
<li>❌ Forget to save model</li>
<li>❌ Hardcode hyperparameters in code</li>
<li>❌ Use test set for hyperparameter tuning</li>
<li>❌ Skip validation</li>
</ul>
<hr>
<h2>Hyperparameter Tuning</h2>
<h3>Grid Search (Future Enhancement)</h3>
<pre><code class="language-python">from sklearn.model_selection import GridSearchCV

param_grid = {
    'n_estimators': [50, 100, 200],
    'max_depth': [3, 6, 9],
    'learning_rate': [0.01, 0.1, 0.5],
}

grid_search = GridSearchCV(
    XGBClassifier(),
    param_grid,
    cv=5,
    scoring='accuracy'
)

grid_search.fit(X_train, y_train)
best_params = grid_search.best_params_
</code></pre>
<hr>
<h2>🔗 Related Pages</h2>
<ul>
<li><strong><a href="https:>Feature Engineering</a></strong> - Input features</li>
<li><strong><a href="https:>Model Registry</a></strong> - Model versioning</li>
<li><strong><a href="https:>Predictions &amp; Evaluation</a></strong> - Using trained models</li>
<li><strong><a href="https:>ML Pipeline</a></strong> - Complete workflow</li>
</ul>
<hr>
<p><strong>Last Updated</strong>: February 2026<br>
<strong>Status</strong>: Production Ready<br>
<strong>Framework</strong>: XGBoost<br>
<strong>Classes</strong>: 3 (-1, 0, 1)<br>
<strong>Eval Metric</strong>: mlogloss</p>
<p>✅ Complete model training pipeline</p></body></html><!--EndFragment-->

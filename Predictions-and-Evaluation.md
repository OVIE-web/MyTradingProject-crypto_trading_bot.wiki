<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🔍 Predictions &amp; Evaluation</h1>
<blockquote>
<p><strong>Making predictions with trained models and evaluating performance</strong></p>
</blockquote>
<hr>
<h2>Overview</h2>
<p>Once a model is trained, it's used to make predictions on new data. The prediction system handles data conversion, ensures compatibility with the trained model, and provides confidence scores.</p>
<p><strong>Current Implementation</strong>:</p>
<ul>
<li>✅ Async and sync prediction functions</li>
<li>✅ Support for DataFrame and NumPy array inputs</li>
<li>✅ Automatic type conversion</li>
<li>✅ Confidence scoring</li>
<li>✅ Error handling with informative messages</li>
</ul>
<hr>
<h2>Inference Process</h2>
<h3>Function: make_predictions</h3>
<p>Generate trading signal predictions from features.</p>
<pre><code class="language-python">def make_predictions(
    model: xgb.XGBClassifier,
    X: pd.DataFrame | NDArray[Any],
    threshold: float = 0.5,
) -&gt; PredictionResult:
    """
    Generate class predictions and confidence scores.
    
    Handles both DataFrame and NumPy array inputs. Automatically filters
    out datetime and object columns that XGBoost cannot process.
    
    Args:
        model: Trained XGBoost classifier
        X: Feature data (DataFrame or NDArray)
        threshold: Confidence threshold (reserved for future use)
        
    Returns:
        Tuple of (predictions, confidence_scores)
        - predictions: Array of class labels [-1, 0, 1]
        - confidence_scores: Array of max probabilities per sample
        
    Raises:
        ValueError: If no numeric features or prediction fails
    """
</code></pre>
<hr>
<h2>Prediction Workflow</h2>
<h3>Step-by-Step Process</h3>
<p><strong>1. Load Model</strong></p>
<pre><code class="language-python">from src.model_manager import load_trained_model

model = load_trained_model("src/models/xgboost_model.json")
if model is None:
    print("Model not found")
</code></pre>
<p><strong>2. Prepare Features</strong></p>
<pre><code class="language-python"># Get features from calculated indicators
features = df[FEATURE_COLUMNS]

# Or load from database
from src.db import get_latest_features
features = get_latest_features()
</code></pre>
<p><strong>3. Make Predictions</strong></p>
<pre><code class="language-python">from src.model_manager import make_predictions

predictions, confidence = make_predictions(model, features)
</code></pre>
<p><strong>4. Interpret Results</strong></p>
<pre><code class="language-python">for i, (pred, conf) in enumerate(zip(predictions, confidence)):
    signal_name = {-1: "SELL", 0: "HOLD", 1: "BUY"}[pred]
    print(f"Signal: {signal_name}, Confidence: {conf:.2%}")
</code></pre>
<hr>
<h2>Input Data Handling</h2>
<h3>DataFrame Input</h3>
<pre><code class="language-python">import pandas as pd

# Create DataFrame with mixed types
df = pd.DataFrame({
    'rsi': [65.2, 58.1, 72.5],
    'sma_20': [108.2, 109.1, 110.0],
    'timestamp': pd.date_range('2026-02-19', periods=3),  # datetime column
    'symbol': ['BTCUSDT', 'BTCUSDT', 'BTCUSDT'],  # object column
})

# Automatic filtering
predictions, confidence = make_predictions(model, df)
# Datetime and object columns automatically excluded
</code></pre>
<p><strong>Automatic Filtering</strong>:</p>
<pre><code class="language-python"># Only numeric columns used
X_numeric = X.select_dtypes(include=["int64", "int32", "float64", "float32", "bool"])
X_array = X_numeric.to_numpy()
</code></pre>
<h3>NumPy Array Input</h3>
<pre><code class="language-python">import numpy as np

# Direct NumPy array
X = np.array([[65.2, 108.2, 0.95], [58.1, 109.1, -0.22]])

predictions, confidence = make_predictions(model, X)
</code></pre>
<hr>
<h2>Output Format</h2>
<h3>Return Values</h3>
<pre><code class="language-python">predictions, confidence = make_predictions(model, features)

# Type: Tuple[NDArray, NDArray]
</code></pre>
<p><strong>Predictions Array</strong>:</p>
<pre><code class="language-python">predictions = array([-1, 1, 0, 1, -1])
# -1: SELL
#  0: HOLD
#  1: BUY
</code></pre>
<p><strong>Confidence Array</strong>:</p>
<pre><code class="language-python">confidence = array([0.95, 0.72, 0.58, 0.88, 0.91])
# Values between 0.0 and 1.0
# Higher = more confident in prediction
</code></pre>
<h3>Example Output</h3>
<pre><code>Sample 0: SELL (-1) with 95% confidence
Sample 1: BUY  (+1) with 72% confidence
Sample 2: HOLD (0)  with 58% confidence
Sample 3: BUY  (+1) with 88% confidence
Sample 4: SELL (-1) with 91% confidence
</code></pre>
<hr>
<h2>Class Label System</h2>
<h3>Three-Class Classification</h3>

Signal | Value | Meaning | RSI Range
-- | -- | -- | --
SELL | -1 | Overbought | RSI >= 70
HOLD | 0 | Neutral | 30 < RSI < 70
BUY | 1 | Oversold | RSI <= 30


<h3>Internal vs External Labels</h3>
<p><strong>External (User-facing)</strong>: <code>-1</code>, <code>0</code>, <code>1</code><br>
<strong>Internal (XGBoost)</strong>: <code>0</code>, <code>1</code>, <code>2</code></p>
<pre><code class="language-python"># Conversion happens automatically in make_predictions()
# argmax([prob_0, prob_1, prob_2]) - 1

# Example:
# Probabilities: [0.1, 0.2, 0.7]
# argmax = 2
# user_signal = 2 - 1 = 1 (BUY)
</code></pre>
<hr>
<h2>Confidence Scores</h2>
<h3>How Confidence is Calculated</h3>
<pre><code class="language-python"># Get probability for all 3 classes
proba = model.predict_proba(X)
# Shape: (n_samples, 3)

# Confidence = max probability
confidence = np.max(proba, axis=1)
# Each value between 0.0 and 1.0
</code></pre>
<h3>Example Probability Distribution</h3>
<pre><code>Sample: [0.7, 0.2, 0.1]  (probabilities for classes 0, 1, 2)

Interpretation:
- 70% probability of class 0 (SELL, -1)
- 20% probability of class 1 (HOLD, 0)
- 10% probability of class 2 (BUY, 1)

Prediction: SELL (-1)
Confidence: 70%
</code></pre>
<hr>
<h2>Error Handling</h2>
<h3>Missing Numeric Features</h3>
<pre><code class="language-python"># DataFrame with no numeric columns
df = pd.DataFrame({
    'symbol': ['BTCUSDT'],
    'timestamp': ['2026-02-19'],
})

try:
    predictions, confidence = make_predictions(model, df)
except ValueError as e:
    print(f"Error: {e}")
    # Output: "No numeric features available for prediction"
</code></pre>
<h3>Handling Errors</h3>
<pre><code class="language-python">from src.model_manager import make_predictions

try:
    predictions, confidence = make_predictions(model, features)
except ValueError as e:
    logger.error(f"Prediction failed: {e}")
    # Handle error (e.g., skip this sample)
except Exception as e:
    logger.critical(f"Unexpected error: {e}")
    raise
</code></pre>
<hr>
<h2>Evaluation Metrics</h2>
<h3>Classification Metrics</h3>
<pre><code class="language-python">from sklearn.metrics import (
    accuracy_score,
    precision_score,
    recall_score,
    f1_score,
    confusion_matrix,
    roc_auc_score,
)

y_true = y_test        # Actual labels
y_pred = predictions   # Predicted labels

# Calculate metrics
accuracy = accuracy_score(y_true, y_pred)
precision = precision_score(y_true, y_pred, average='weighted')
recall = recall_score(y_true, y_pred, average='weighted')
f1 = f1_score(y_true, y_pred, average='weighted')

print(f"Accuracy:  {accuracy:.4f}")
print(f"Precision: {precision:.4f}")
print(f"Recall:    {recall:.4f}")
print(f"F1-Score:  {f1:.4f}")
</code></pre>
<h3>Confusion Matrix</h3>
<pre><code class="language-python">cm = confusion_matrix(y_true, y_pred)

# Rows: actual classes, Columns: predicted classes
#          Pred -1  Pred 0  Pred 1
# Actual -1    [15     3      2]
# Actual 0     [2     32      1]
# Actual 1     [1      2     14]
</code></pre>
<h3>Trading-Specific Metrics</h3>
<pre><code class="language-python"># Win Rate
wins = sum((y_true == y_pred) &amp; (y_true != 0))
total_trades = sum(y_true != 0)
win_rate = wins / total_trades if total_trades &gt; 0 else 0

# Precision per signal type
precision_buy = precision_score(y_true, y_pred, labels=[1], average='micro')
precision_sell = precision_score(y_true, y_pred, labels=[-1], average='micro')
precision_hold = precision_score(y_true, y_pred, labels=[0], average='micro')
</code></pre>
<hr>
<h2>Real-Time Prediction Example</h2>
<h3>Trading Bot Integration</h3>
<pre><code class="language-python">import asyncio
from src.model_manager import load_trained_model, make_predictions
from src.feature_engineer import calculate_technical_indicators
from src.data_loader import load_and_preprocess_data

async def predict_signal(symbol: str) -&gt; dict:
    """Get latest trading signal."""
    
    # 1. Load latest market data
    data = load_and_preprocess_data(f"data/{symbol}.csv")
    
    # 2. Calculate indicators
    features = calculate_technical_indicators(data)
    
    # 3. Get latest row
    latest_features = features.iloc[[-1]]
    
    # 4. Load model
    model = load_trained_model()
    
    # 5. Make prediction
    predictions, confidence = make_predictions(model, latest_features)
    
    # 6. Return result
    signal = predictions[0]
    conf = confidence[0]
    
    return {
        'symbol': symbol,
        'signal': signal,
        'confidence': conf,
        'signal_name': {-1: 'SELL', 0: 'HOLD', 1: 'BUY'}[signal],
        'timestamp': datetime.now(),
    }

# Usage
result = asyncio.run(predict_signal('BTCUSDT'))
print(f"Signal: {result['signal_name']}, Confidence: {result['confidence']:.2%}")
</code></pre>
<hr>
<h2>Batch Predictions</h2>
<h3>Predict on Multiple Samples</h3>
<pre><code class="language-python"># Load features for multiple samples
features = pd.DataFrame({
    'rsi': [65.2, 58.1, 72.5, 45.0, 80.1],
    'sma_20': [108.2, 109.1, 110.0, 107.5, 111.2],
    'atr': [2.34, 1.89, 2.67, 2.10, 2.55],
})

# Predict all at once
predictions, confidence = make_predictions(model, features)

# Display results
for i, (pred, conf) in enumerate(zip(predictions, confidence)):
    signal_name = {-1: "SELL", 0: "HOLD", 1: "BUY"}[pred]
    print(f"Sample {i}: {signal_name:4} ({conf:5.1%})")
</code></pre>
<p><strong>Output</strong>:</p>
<pre><code>Sample 0: SELL  (95.0%)
Sample 1: BUY   (72.0%)
Sample 2: SELL  (70.1%)
Sample 3: HOLD  (58.3%)
Sample 4: SELL  (89.2%)
</code></pre>
<hr>
<h2>Filtering by Confidence</h2>
<h3>Only Trade High-Confidence Signals</h3>
<pre><code class="language-python">MIN_CONFIDENCE = 0.70

predictions, confidence = make_predictions(model, features)

for pred, conf in zip(predictions, confidence):
    if conf &gt;= MIN_CONFIDENCE:
        signal_name = {-1: "SELL", 0: "HOLD", 1: "BUY"}[pred]
        print(f"Trade: {signal_name} ({conf:.2%})")
    else:
        print(f"Signal too weak ({conf:.2%}), skip")
</code></pre>
<hr>
<h2>Testing Predictions</h2>
<h3>Unit Tests</h3>
<pre><code class="language-bash"># Test prediction function
uv run pytest tests/test_model_manager.py::test_make_predictions -v

# Run all model tests
uv run pytest tests/test_model_manager.py -v
</code></pre>
<h3>Manual Testing</h3>
<pre><code class="language-python">from src.model_manager import load_trained_model, make_predictions
import numpy as np

# Load model
model = load_trained_model()

# Create test data
X_test = np.random.randn(5, 11)

# Make predictions
predictions, confidence = make_predictions(model, X_test)

# Check results
assert len(predictions) == 5
assert len(confidence) == 5
assert all(-1 &lt;= p &lt;= 1 for p in predictions)
assert all(0 &lt;= c &lt;= 1 for c in confidence)

print("✅ Predictions working correctly")
</code></pre>
<hr>
<h2>Best Practices</h2>
<h3>DO ✅</h3>
<ul>
<li>✅ Always load model before predicting</li>
<li>✅ Check confidence scores</li>
<li>✅ Log predictions for auditing</li>
<li>✅ Use confidence threshold for trading</li>
<li>✅ Validate predictions on test data</li>
<li>✅ Monitor prediction accuracy over time</li>
<li>✅ Handle prediction errors gracefully</li>
</ul>
<h3>DON'T ❌</h3>
<ul>
<li>❌ Predict with untrained model</li>
<li>❌ Ignore low confidence predictions</li>
<li>❌ Trade on every prediction</li>
<li>❌ Trust predictions without evaluation</li>
<li>❌ Ignore errors during prediction</li>
<li>❌ Use stale model without retraining</li>
<li>❌ Predict with wrong feature format</li>
</ul>
<hr>
<h2>🔗 Related Pages</h2>
<ul>
<li><strong><a href="https:Feature Engineering</a></strong> - Input features</li>
<li><strong><a href="Model Training</a></strong> - Training process</li>
<li><strong><a href="https:Model Registry</a></strong> - Model versioning</li>
<li><strong><a href="https:ML Pipeline</a></strong> - Complete workflow</li>
</ul>
<hr>
<p><strong>Last Updated</strong>: February 2026<br>
<strong>Status</strong>: Production Ready<br>
<strong>Classes</strong>: 3 (-1=Sell, 0=Hold, 1=Buy)<br>
<strong>Output</strong>: Predictions + Confidence scores<br>
<strong>Error Handling</strong>: Comprehensive</p>
<p>✅ Complete prediction and evaluation system</p></body></html><!--EndFragment-->
</body>

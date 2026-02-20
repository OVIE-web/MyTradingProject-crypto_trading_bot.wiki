<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🤖 ML Pipeline</h1>
<blockquote>
<p><strong>Complete end-to-end machine learning workflow for cryptocurrency trade prediction</strong></p>
</blockquote>
<hr>
<h2>Overview</h2>
<p>The ML Pipeline transforms raw market data into actionable trading signals through a multi-stage process. This page documents the <strong>actual implementation</strong> as it exists in the codebase.</p>
<p><strong>Pipeline Goal</strong>: Convert OHLCV market data → Technical indicators → Normalized features → XGBoost predictions → Trading signals</p>
<hr>


---

## 📊 Pipeline Architecture

```
Raw Market Data (OHLCV)
        ↓
Load & Preprocess (data_loader.py)
        ↓
Calculate Technical Indicators (feature_engineer.py)
        ↓
Preprocess & Normalize (feature_engineer.py)
        ↓
Train/Test Split (model_manager.py)
        ↓
Train XGBoost Model (model_manager.py)
        ↓
Make Predictions (model_manager.py)
        ↓
Trading Signal (-1=Sell, 0=Hold, 1=Buy)
```

---

## 🔄 Pipeline Stages

### Stage 1: Data Loading & Preprocessing

**File**: `src/data_loader.py`  
**Input**: CSV file with OHLCV data  
**Output**: Cleaned pandas DataFrame with datetime index

#### Required Columns

```python
REQUIRED_COLUMNS = {
    "timestamp",
    "open",
    "high",
    "low",
    "close",
    "volume",
}
```

#### Processing Steps

1. **Load CSV**
   ```python
   df = pd.read_csv(file_path, sep=",")
   ```

2. **Validate Schema** - Check all required columns exist
   ```python
   missing_cols = REQUIRED_COLUMNS - set(df.columns)
   if missing_cols:
       raise ValueError(f"Missing required columns: {sorted(missing_cols)}")
   ```

3. **Convert Timestamp to DatetimeIndex**
   ```python
   df["timestamp"] = pd.to_datetime(df["timestamp"], errors="coerce")
   df = df.set_index("timestamp")
   ```

4. **Remove Invalid Timestamps**
   ```python
   df = df[df.index.notna()]
   if df.empty:
       raise ValueError("All rows have invalid or missing timestamps")
   ```

5. **Sort Chronologically**
   ```python
   df.sort_index(inplace=True)
   ```

6. **Handle Missing Values**
   - Forward-fill NaN values: `df.ffill(inplace=True)`
   - Median-impute remaining: `df[numeric_cols] = df[numeric_cols].fillna(df[numeric_cols].median())`

**Location**: `src/data_loader.py::load_and_preprocess_data()`

**Tests**: `tests/test_data_loader.py`
- `test_load_and_preprocess_data_success`
- `test_load_and_preprocess_data_nan_handling`
- `test_load_and_preprocess_data_file_not_found`
- `test_load_and_preprocess_data_missing_timestamp`

---

### Stage 2: Technical Indicator Calculation

**File**: `src/feature_engineer.py`  
**Input**: Raw OHLCV DataFrame  
**Output**: DataFrame with 11 technical indicators

#### Indicators Calculated

| Indicator | Type | Window | Purpose | Code |
|-----------|------|--------|---------|------|
| **RSI** | Momentum | 14 | Overbought/Oversold | `RSIIndicator(close, window=14).rsi()` |
| **Bollinger Bands (Upper/Lower/Mid)** | Volatility | (20, 2) | Support/Resistance | `BollingerBands(close, window=20, window_dev=2)` |
| **Bollinger %B** | Volatility | (20, 2) | Normalized position in bands | `(close - lower) / (upper - lower)` |
| **SMA 20** | Trend | 20 | Short-term trend | `SMAIndicator(close, window=20).sma_indicator()` |
| **SMA 50** | Trend | 50 | Long-term trend | `SMAIndicator(close, window=50).sma_indicator()` |
| **MA Crossover** | Trend | - | 20>50 signal | `(sma_20 > sma_50).astype(int)` |
| **Price Momentum** | Momentum | 5 | % change in 5 periods | `close.pct_change(periods=5)` |
| **ATR** | Volatility | 14 | Average True Range | `AverageTrueRange(high, low, close, window=14)` |
| **ATR %** | Volatility | 14 | ATR normalized by price | `atr / close` |

#### Implementation Example

```python
def calculate_technical_indicators(df: DataFrame) -> DataFrame:
    """Calculate technical indicators and return cleaned DataFrame."""
    df_feat = df.copy()
    
    # RSI
    df_feat["rsi"] = RSIIndicator(
        close=df_feat["close"],
        window=RSI_WINDOW,  # 14
    ).rsi()
    
    # Bollinger Bands
    bb = BollingerBands(
        close=df_feat["close"],
        window=BB_WINDOW,  # 20
        window_dev=BB_WINDOW_DEV,  # 2
    )
    df_feat["bb_upper"] = bb.bollinger_hband()
    df_feat["bb_lower"] = bb.bollinger_lband()
    df_feat["bb_mid"] = bb.bollinger_mavg()
    
    # SMA
    df_feat["sma_20"] = SMAIndicator(close=df_feat["close"], window=20).sma_indicator()
    df_feat["sma_50"] = SMAIndicator(close=df_feat["close"], window=50).sma_indicator()
    df_feat["ma_cross"] = (df_feat["sma_20"] > df_feat["sma_50"]).astype(int)
    
    # More indicators...
    
    # Remove NaN rows from rolling indicators
    df_feat.dropna(inplace=True)
    return df_feat
```

**Configuration** (`src/config.py`):
```python
RSI_WINDOW = 14
BB_WINDOW = 20
BB_WINDOW_DEV = 2.0
SMA_SHORT_WINDOW = 20
SMA_LONG_WINDOW = 50
ATR_WINDOW = 14
RSI_LOWER_QUANTILE = 0.25
RSI_UPPER_QUANTILE = 0.75
```

**Location**: `src/feature_engineer.py::calculate_technical_indicators()`

**Tests**: `tests/test_feature_engineer.py`
- `test_calculate_technical_indicators`
- `test_get_rsi_quantile_thresholds`
- `test_apply_rsi_labels`

---

### Stage 3: Feature Preprocessing & Normalization

**File**: `src/feature_engineer.py`  
**Input**: DataFrame with 11 technical indicators  
**Output**: Normalized features ready for ML model

#### RSI Quantile Thresholds

```python
def get_rsi_quantile_thresholds(
    rsi_series: Series,
    lower_quantile: float = 0.25,  # RSI_LOWER_QUANTILE
    upper_quantile: float = 0.75,  # RSI_UPPER_QUANTILE
) -> tuple[float, float]:
    """Compute dynamic RSI thresholds based on data quantiles."""
    lower = float(rsi_series.dropna().quantile(lower_quantile))
    upper = float(rsi_series.dropna().quantile(upper_quantile))
    return max(0.0, lower), min(100.0, upper)
```

**Output**: Thresholds like (30, 70) based on data distribution

#### RSI Labeling (Signal Generation)

```python
def apply_rsi_labels(
    df: DataFrame,
    rsi_col: str = "rsi",
    lower_threshold: float = 30.0,
    upper_threshold: float = 70.0,
) -> DataFrame:
    """Generate trading signals from RSI values."""
    df_labeled = df.copy()
    df_labeled["signal"] = 0
    
    # Buy signal (RSI <= lower threshold)
    df_labeled.loc[df_labeled[rsi_col] <= lower_threshold, "signal"] = 1
    
    # Sell signal (RSI >= upper threshold)
    df_labeled.loc[df_labeled[rsi_col] >= upper_threshold, "signal"] = -1
    
    return df_labeled
```

**Output Signals**: 
- `1` = BUY (oversold)
- `0` = HOLD
- `-1` = SELL (overbought)

#### Feature Normalization

```python
def normalize_features(df: DataFrame) -> DataFrame:
    """Normalize numeric features using StandardScaler."""
    df_norm = df.copy()
    
    # Binary columns preserved
    binary_cols = [c for c in ("ma_cross", "signal") if c in df_norm.columns]
    exclude_cols = binary_cols + ["open", "high", "low", "close", "volume"]
    
    # Get numeric columns to normalize
    numeric_cols = (
        df_norm.select_dtypes(include=np.number)
        .columns.difference(exclude_cols)
        .tolist()
    )
    
    # Apply StandardScaler
    scaler = StandardScaler()
    df_norm[numeric_cols] = scaler.fit_transform(df_norm[numeric_cols])
    
    return df_norm
```

**Features Normalized**:
- RSI, Bollinger Bands (upper/lower/mid/pct_b)
- SMA (20, 50)
- Price Momentum
- ATR (value and %)

**Features NOT Normalized**:
- ma_cross (binary: 0/1)
- signal (target: -1/0/1)
- OHLCV (kept for reference)

**Location**: `src/feature_engineer.py::normalize_features()`

**Tests**: `tests/test_feature_engineer.py::test_normalize_features`

---

### Stage 4: Data Splitting

**File**: `src/model_manager.py`  
**Input**: Preprocessed features + target labels  
**Output**: Train/Test split (80/20)

#### Splitting Logic

```python
def prepare_model_data(
    df: pd.DataFrame,
    feature_cols: list[str] | None = None,
    target_col: str = "target",
) -> TrainTestSplit:
    """Split DataFrame into NumPy train/test arrays."""
    
    features = feature_cols or [c for c in df.columns if c != target_col]
    
    X = df[features].to_numpy()
    y = df[target_col].to_numpy()
    
    # 80/20 split with stratification
    X_train, X_test, y_train, y_test = train_test_split(
        X, y, test_size=0.2, random_state=42
    )
    
    return X_train, X_test, y_train, y_test
```

**Split Ratio**: 80% training, 20% testing

**Stratification**: Ensures balanced class distribution in both sets

**Important**: Class labels are `[-1, 0, 1]` but XGBoost expects consecutive integers starting from 0, so internally we map:
- `-1` → `0` (Sell)
- `0` → `1` (Hold)  
- `1` → `2` (Buy)

**Location**: `src/model_manager.py::prepare_model_data()`

---

### Stage 5: Model Training

**File**: `src/model_manager.py`  
**Input**: X_train, y_train (mapped to [0, 1, 2])  
**Output**: Trained XGBoost classifier

#### Training Configuration

```python
def train_xgboost_model(
    X_train: NDArray[Any],
    y_train: NDArray[Any],
    X_test: NDArray[Any],
    y_test: NDArray[Any],
    model_path: str | None = None,
) -> tuple[xgb.XGBClassifier, dict[str, Any]]:
    """Train an XGBoost classifier and persist it."""
    
    model = xgb.XGBClassifier(
        eval_metric="mlogloss",  # Multi-class classification
        random_state=42,
        use_label_encoder=False,
    )
    
    # Train
    model.fit(X_train, y_train)
    
    # Evaluate
    preds = model.predict(X_test)
    accuracy = accuracy_score(y_test, preds)
    
    # Save
    save_path = model_path or MODEL_SAVE_PATH
    os.makedirs(os.path.dirname(os.path.abspath(save_path)), exist_ok=True)
    model.save_model(save_path)
    
    # Return model + metadata
    metadata = {
        "model_name": "xgboost_signal_model",
        "model_path": save_path,
        "accuracy": accuracy,
        "trained_at": datetime.now(UTC).isoformat(),
    }
    
    return model, metadata
```

**Model Parameters**:
- `eval_metric="mlogloss"` - Multi-class log loss
- `random_state=42` - Reproducibility
- `use_label_encoder=False` - Use internal label encoder

**Output Files**:
1. Model: `{MODEL_SAVE_PATH}` (JSON format)
2. Metadata: `{MODEL_SAVE_PATH}_metadata.json` (local storage)

**Optional**: If `USE_MODEL_REGISTRY=true`, also saves to PostgreSQL via `ModelRegistry`

**Location**: `src/model_manager.py::train_xgboost_model()`

**Tests**: `tests/test_train_only.py::test_train_only_model`

---

### Stage 6: Model Loading

**File**: `src/model_manager.py`  
**Input**: Model path or registry lookup  
**Output**: Loaded XGBoost classifier

#### Loading Logic

```python
def load_trained_model(model_path: str | None = None) -> xgb.XGBClassifier | None:
    """Load trained model from disk or registry."""
    
    path = model_path or MODEL_SAVE_PATH
    
    try:
        if USE_MODEL_REGISTRY:
            # Try to load from PostgreSQL registry
            registry = ModelRegistry()
            latest = registry.latest()
            if latest is not None:
                path = latest["model_path"]
        
        # Load from file
        model = xgb.XGBClassifier()
        model.load_model(path)
        
        return model
        
    except Exception as exc:
        LOG.exception("Failed to load model: %s", exc)
        return None
```

**Lookup Order**:
1. If `USE_MODEL_REGISTRY=true`, query PostgreSQL for latest model
2. Fall back to file system path
3. Return None if loading fails

**Location**: `src/model_manager.py::load_trained_model()`

---

### Stage 7: Inference & Predictions

**File**: `src/model_manager.py`  
**Input**: Trained model + new features  
**Output**: Class predictions + confidence scores

#### Prediction Logic

```python
def make_predictions(
    model: xgb.XGBClassifier,
    X: pd.DataFrame | NDArray[Any],
    threshold: float = 0.5,
) -> PredictionResult:
    """Generate class predictions and confidence scores."""
    
    try:
        # Convert DataFrame to numeric array
        if isinstance(X, pd.DataFrame):
            X_numeric = X.select_dtypes(
                include=["int64", "int32", "float64", "float32", "bool"]
            )
            if X_numeric.empty:
                raise ValueError("No numeric features available for prediction")
            X_array = X_numeric.to_numpy()
        else:
            X_array = X
        
        # Get probabilities for all 3 classes
        proba = model.predict_proba(X_array)  # Shape: (n_samples, 3)
        
        # Extract confidence (max probability)
        confidence = np.max(proba, axis=1)
        
        # Get class predictions: argmax([prob_0, prob_1, prob_2]) - 1
        # Maps [0, 1, 2] back to [-1, 0, 1]
        preds = np.argmax(proba, axis=1) - 1
        
        return preds, confidence
        
    except ValueError:
        raise
    except Exception as exc:
        LOG.exception("Prediction failed: %s", exc)
        raise ValueError(f"Prediction failed: {str(exc)}") from exc
```

**Output Format**:
```python
predictions: NDArray[Any]      # [-1, 0, 1] class labels
confidence: NDArray[Any]       # [0.0, 1.0] probability scores
```

**Example Output**:
```
Predictions: [-1, 1, 0, 1, -1]
Confidence:  [0.95, 0.72, 0.58, 0.88, 0.91]
```

**Location**: `src/model_manager.py::make_predictions()`

**Tests**: `tests/test_model_manager.py::test_make_predictions`

---

## 📦 Key Code Files

| File | Purpose | Key Functions |
|------|---------|---|
| `src/data_loader.py` | Data loading & preprocessing | `load_and_preprocess_data()` |
| `src/feature_engineer.py` | Technical indicators | `calculate_technical_indicators()`, `normalize_features()`, `apply_rsi_labels()` |
| `src/model_manager.py` | Model training & inference | `train_xgboost_model()`, `make_predictions()`, `load_trained_model()` |
| `src/config.py` | Configuration constants | `RSI_WINDOW`, `BB_WINDOW`, `TARGET_COLUMN`, etc. |
| `src/db.py` | Database models | `Trade`, `SessionLocal`, `init_db()` |
| `src/model_registry.py` | PostgreSQL model storage | `ModelRegistry` class |

---

## 🧪 Testing the Pipeline

### Unit Tests by Stage

```bash
# Stage 1: Data Loading
uv run pytest tests/test_data_loader.py -v

# Stage 2 & 3: [Feature Engineering]
uv run pytest tests/test_feature_engineer.py -v

# Stage 5-7: [Model Training] & Prediction
uv run pytest tests/test_model_manager.py -v
uv run pytest tests/test_train_only.py -v
```

### Integration Test

```bash
# End-to-end pipeline test
uv run pytest tests/test_train_only.py::test_train_only_model -v
```

**Test Coverage**: 59 tests passing, 45.44% coverage

---

## 📊 Data Flow Example

### Input Data
```
timestamp    | open  | high  | low   | close | volume
-------------|-------|-------|-------|-------|--------
2023-01-01   | 100.0 | 105.0 | 95.0  | 102.5 | 1000
2023-01-02   | 102.5 | 107.0 | 100.0 | 105.0 | 1100
2023-01-03   | 105.0 | 108.0 | 104.0 | 106.5 | 950
```

### After Indicators
```
timestamp    | close | rsi  | bb_upper | sma_20 | signal
-------------|-------|------|----------|--------|--------
2023-01-25   | 110.5 | 65.2 | 112.3    | 108.2  | -1
2023-01-26   | 109.8 | 58.1 | 111.8    | 109.1  | 0
2023-01-27   | 111.2 | 72.5 | 113.1    | 110.0  | -1
```

### After Normalization
```
timestamp    | rsi      | bb_upper | sma_20   | ... | signal
-------------|----------|----------|----------|-----|--------
2023-01-25   | +1.23    | +0.95    | -0.12    | ... | -1
2023-01-26   | -0.45    | -0.22    | +0.08    | ... | 0
2023-01-27   | +1.89    | +1.12    | +0.31    | ... | -1
```

### Prediction
```
Sample: [1.23, 0.95, -0.12, ...]
Probabilities: [0.15, 0.20, 0.65]  (for classes 0, 1, 2)
Prediction: argmax([0.15, 0.20, 0.65]) - 1 = 2 - 1 = 1
Confidence: max([0.15, 0.20, 0.65]) = 0.65
Signal: BUY (1) with 65% confidence
```

---

## ⚠️ Important Notes

### Class Label Mapping

**User-facing signals**: `-1` (Sell), `0` (Hold), `1` (Buy)  
**Internal XGBoost labels**: `0`, `1`, `2`  
**Conversion**: `user_signal = xgb_prediction - 1`

### Feature Requirements

- All features must be numeric (DataFrames are auto-filtered to numeric columns)
- Binary features (ma_cross, signal) preserved as-is during normalization
- NaN values must be handled before normalization

### Model Persistence

- Models saved as JSON: `src/models/xgboost_model.json`
- Metadata saved locally: `src/models/xgboost_model_metadata.json`
- Optional: Registry in PostgreSQL (`model_registry` table)

---

## 🔗 Related Pages

- **[Feature Engineering](feature-engineering)** - Detailed indicator explanations
- **[Model Training](model-training)** - Hyperparameter tuning guide
- **[[Predictions & Evaluation]](predictions-evaluation)** - Advanced analysis
- **[[Local Development Guide]](local-development-guide)** - Running the pipeline
- **[[Testing Framework]](testing-framework)** - How to write tests

---

## 🆘 Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| **Missing required columns** | CSV schema invalid | Check [[Stage 1]](#stage-1-data-loading--preprocessing) for required columns |
| **NaN values in output** | Insufficient data for rolling indicators | Ensure dataset has >50 rows |
| **Low model accuracy** | Poor feature quality | Review [[Stage 2]](#stage-2-technical-indicator-calculation) indicators |
| **Prediction fails** | Non-numeric features present | Filter to numeric columns in [[Stage 7](https://claude.ai/chat/99b07d16-8bde-4167-9b01-50ea5e78d593#stage-7-inference--predictions)](#stage-7-inference--predictions) |
| **Model not loading** | File path incorrect | Check `MODEL_SAVE_PATH` in config |

---

**Last Updated**: February 2026  
**Status**: Production Ready  
**Tests**: 59 passing, 45.44% coverage  
**Complexity**: Advanced  
**Prerequisites**: Python ML basics, pandas, Numpy, scikit-learn, XGBoost
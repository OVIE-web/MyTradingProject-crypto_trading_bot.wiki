CHANGELOG
Current Refactor Milestone — App Architecture Stabilization
Improved

The project has been significantly refactored from a src/-based structure into a cleaner production-style app/ architecture. The codebase is now organized around clear responsibilities:

app/
├── api/
├── core/
├── db/
├── domain/
├── guardrails/
├── middleware/
├── models/
├── schemas/
├── services/
├── tools/
├── utils/
└── workers/

The biggest improvement is that the system now has a cleaner separation between the FastAPI backend, the trading worker, the machine learning services, the database layer, and the trading safety logic.

Key Changes Completed
1. FastAPI API Layer Improved

The FastAPI backend is now separated from the trading bot runner.

Before, the project had logic mixed together across main.py, bot execution, model loading, and API routes.

Now:

app/main.py

is focused on running the FastAPI API, while:

app/workers/bot_runner.py

handles the background trading loop.

This is a major production-readiness improvement because the API and worker can now be deployed as separate cloud services.

2. Core Configuration Refactored

The configuration layer has been cleaned up under:

app/core/
├── config.py
├── env_loader.py
├── security.py
├── settings.py
└── logging.py

The model and data paths were corrected so the system no longer depends on old src/models/... paths.

Current model path standard:

models/xgboost_model.json

Current data path standard:

data/test_df_features.csv

This improves portability across local development, Docker, testing, and future cloud deployment.

3. Database Layer Refactored

The database layer has been split into a cleaner production structure:

app/db/
├── database.py
├── session.py
├── init_db.py
└── wait_for_postgres.py

Improvements include:

database.py          → engine, Base, SessionLocal
session.py           → FastAPI get_db dependency
init_db.py           → table initialization
wait_for_postgres.py → Docker/cloud startup readiness check

The Trade model was moved out of the database connection file and into:

app/models/trade.py

This is the correct production pattern.

4. Services Layer Refactored

The service layer is now much cleaner.

Completed or improved services include:

app/services/backtesting_service.py
app/services/binance_service.py
app/services/data_loader.py
app/services/model_registry.py
app/services/model_service.py
app/services/training_service.py
app/services/trade_execution_service.py
app/services/notifications/

Major improvements:

backtesting logic separated
Binance API logic separated
data loading centralized
model loading/training separated
model registry cleaned
training pipeline moved into service
notifications separated
trade execution logic tested

This makes the codebase easier to test, debug, and extend.

5. ML Model Handling Improved

The XGBoost model handling is now cleaner.

The model service now supports:

model preparation
training
evaluation
saving
loading
metadata storage
prediction
confidence scoring
optional model registry

The old fallback path:

src/models/xgboost_model.json

has been replaced with the correct production path:

models/xgboost_model.json

This fixes one of the main model path problems from the earlier structure.

6. Worker Layer Improved

The trading worker is now located at:

app/workers/bot_runner.py

It includes:

async lifespan management
Binance market data fetching
feature calculation
model prediction
trade decision handling
database persistence
notification fallback
run-once mode
continuous loop mode
graceful shutdown

The tests confirm that the worker handles expected failure cases properly, including Binance failure, missing features, prediction errors, and database persistence failures. These appeared as error logs during testing, but the tests passed because the system handled them correctly.

7. Test Suite Is Green

Current test result:

420 passed
1 skipped
4 warnings
Total coverage: 85.52%

That means the refactor did not break the project. The full test suite passed successfully.

This is a very strong position for the project.

Where We Are Right Now

At this moment, the project is in a stable refactor checkpoint.

Current Status
Project structure:        Strongly improved
FastAPI backend:          Working and tested
Database layer:           Refactored and tested
Services layer:           Mostly refactored
Worker layer:             Working and tested
ML model path:            Corrected
Test suite:               Passing
Coverage:                 85.52%
Production readiness:     In progress, but much stronger than before

The project is no longer just a basic trading bot script. It is becoming a modular AI-powered trading platform.

What Has Improved Since Last Time
Before

The project had:

mixed src imports
unclear file responsibilities
model files mixed with app models
main.py doing too much
database model mixed into database connection file
old model paths pointing to src/models
unclear FastAPI vs bot runner separation
Now

The project has:

clean app/ architecture
FastAPI separated from worker logic
database layer separated properly
services organized by responsibility
XGBoost model stored in root models/
.env paths corrected
bot runner moved into workers
pytest suite passing
85.52% coverage
cloud deployment structure becoming clear

This is a big architectural improvement.

Remaining Work

The next work should be small and controlled.

Priority 1: Clean old references

Search and remove any remaining old imports:

Select-String -Path .\app\**\*.py,.\tests\**\*.py -Pattern "src\."

Goal:

No active src imports
Priority 2: Fix hardcoded worker values

In app/workers/bot_runner.py, there is still evidence that the worker is using:

binance.get_latest_ohlcv("BTCUSDT", "4h", limit=limit)

This should use config values instead:

binance.get_latest_ohlcv(
    TRADE_SYMBOL,
    TRADE_INTERVAL,
    limit=limit,
)

This is not breaking tests, but it is important for production flexibility.

Priority 3: Inspect warnings

The tests passed, but there are still:

4 warnings

Run:

python.exe -m pytest tests -q -ra

or:

python.exe -m pytest tests -q -W default

Then we can clean the warnings.

Priority 4: Prepare Docker/cloud deployment

The project is close to being ready for this structure:

api service      → uvicorn app.main:app
worker service   → python -m app.workers.bot_runner
postgres service → PostgreSQL
frontend service → Streamlit or React dashboard
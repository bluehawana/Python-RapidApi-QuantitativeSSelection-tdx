# Convertible bond selector

A personal research project on Chinese convertible bonds (可转债). It has two parts:

- **Intraday T+0 scripts** that pull 1-minute bond prices, look for a MACD golden cross together with a volume spike, simulate same-day entries and exits, and can send alerts to Telegram during market hours.
- **An unfinished full-stack screener**: a FastAPI and PostgreSQL backend where users save screening formulas such as `price < 130 AND premium_rate < 20`, and a Next.js frontend that is still a placeholder.

It is a study tool, not a trading system, and nothing here is investment advice.

## Scripts (`backend/`)

| Script | What it does |
|---|---|
| `realtime_scanner.py` | Runs from 9:30 to 15:00, scans convertible bonds every 60 seconds for MACD golden cross plus high volume, and sends a Telegram message when it finds one. |
| `unified_scanner.py` | Shows each bond's current MACD state and simulates the day's T+0 trades. |
| `find_tomorrow_bonds.py`, `analyze_bonds.py` | Review the day's signals bond by bond to choose candidates for the next session. |
| `macd_t0_strategy.py`, `macd_t0_simple.py`, `macd_strategy_111012.py` | Single-bond backtests (bond 111012) of time-based and MACD-based same-day rules. |

The scripts read market data with `efinance` (East Money); the backend services also wrap AkShare, Baostock, qstock and RQData.

## Screener backend (`backend/app/`)

- FastAPI app with routes under `/api/health`, `/api/formulas`, `/api/screening` and `/api/data`.
- Formula CRUD and validation are implemented: a small lexer and parser (`services/formula_parser.py`) checks expressions, and formulas are stored in PostgreSQL through SQLAlchemy (async) with Alembic migrations.
- Screening execution, results, history, compare, export and the bond data endpoints still return placeholders.
- Tests with pytest and Hypothesis in `backend/tests/`.

The design and task list are in `.kiro/specs/convertible-bond-selector/`.

## Tech stack

Python, FastAPI, SQLAlchemy 2 (asyncpg), Alembic, PostgreSQL, pandas, NumPy, pytest, Hypothesis; Next.js 16, React 19, Tailwind CSS 4.

## Run it

Scanner scripts:

```bash
cd backend
pip install -r requirements.txt efinance
python realtime_scanner.py
```

Telegram alerts need `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` in `backend/.env` or the environment; without them messages are printed to the console.

Backend API:

```bash
cd backend
cp .env.example .env        # set DATABASE_URL to your PostgreSQL database
alembic upgrade head
uvicorn app.main:app --reload
pytest
```

Other settings: `DEBUG`, `CORS_ORIGINS`, `DATA_REFRESH_INTERVAL`.

Frontend:

```bash
cd frontend
npm install
npm run dev
```

## Known issues

- `mcp-baostock`, `qmt-mcp-temp` and `qstock` are recorded as Git submodules, but the repository has no `.gitmodules` file, so they cannot be cloned and appear as empty folders.
- `efinance` is used by the scripts but is not listed in `requirements.txt`.
- The repository name mentions RapidAPI and TDX (通达信), but the current code uses neither.

# Dev Setup — IPUL Intake System

> How to set up a development environment from scratch.

## Prerequisites

- Python 3.11+
- Git
- Docker and Docker Compose (for container testing)
- A text editor / IDE

## Setup

```bash
# Clone the repo
git clone <repo-url>
cd ipul-intake

# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
# or: .venv\Scripts\activate  # Windows

# Install with dev dependencies
pip install -e ".[dev]"

# Copy environment config
cp .env.example .env
# Edit .env — for dev, you can use test/dummy values for most things
```

## Running Tests

```bash
# All tests
pytest

# With coverage
pytest --cov=src

# Specific test file
pytest tests/test_db.py

# Verbose output
pytest -v
```

## Code Quality

```bash
# Linting
ruff check src/ tests/

# Type checking
mypy src/

# Auto-format
ruff format src/ tests/
```

## Project Structure

```
src/
  config.py         — Environment config (all env vars loaded here)
  main.py           — Entry point
  poller/           — Gmail polling
  classifier/       — AI classification + extraction
  dispatcher/       — Assignment + dispatch
  slack_bot/        — Slack commands + review
  formassembly/     — FormAssembly submission
  db/               — SQLite schema + queries
tests/
  conftest.py       — Shared fixtures + mock data
  mock_data/        — Sample emails (JSON)
  test_*.py         — Test files matching src modules
```

## Key Design Rules

1. **All config via `src/config.py`** — no env var reads anywhere else
2. **All SQL in `src/db/queries.py`** — no SQL strings in other modules
3. **All prompts in `src/classifier/prompts.py`** — one file for AI audit
4. **Tests use mocks** — no real API calls in tests

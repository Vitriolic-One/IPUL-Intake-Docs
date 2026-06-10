# Testing Guide — IPUL Intake System

> How to run tests, add test data, and interpret results.

## Running Tests

```bash
# All tests
pytest

# Verbose
pytest -v

# Single file
pytest tests/test_db.py

# Single test
pytest tests/test_db.py::test_database_initializes_with_all_tables

# With coverage report
pytest --cov=src --cov-report=html
# Open htmlcov/index.html in browser
```

## Test Data

Mock email samples live in `tests/mock_data/`:
- `website_form.json` — Structured form submission
- `voicemail.json` — Voicemail transcription
- `freeform_email.json` — Unstructured parent email

To add new test data, create a JSON file with:
```json
{
  "message_id": "unique-id",
  "subject": "Email subject",
  "sender": "sender@example.com",
  "sender_name": "Sender Name",
  "date": "2026-03-09T10:00:00-07:00",
  "body": "Full email body text"
}
```

## Test Fixtures

Shared fixtures in `tests/conftest.py`:
- `test_config` — AppConfig with fake credentials
- `test_db` — In-memory SQLite database (fresh per test)
- `sample_website_form` — Sample website form email dict
- `sample_voicemail` — Sample voicemail email dict
- `sample_freeform_email` — Sample freeform email dict

## What's Tested

| Module | Test file | What's covered |
|--------|----------|---------------|
| Database | `test_db.py` | Schema creation, constraints, idempotency |
| Classifier | `test_classifier.py` | Classification, extraction, prompt formatting |
| Dispatcher | `test_dispatcher.py` | Rotation, availability, overrides |
| Poller | `test_poller.py` | Dedup, parsing, interval |
| Slack Bot | `test_slack_bot.py` | Permissions, commands, role management |

## Adding Tests

Follow the pattern:
1. Put test functions in the matching `test_*.py` file
2. Use fixtures from `conftest.py` for config and database
3. Mock external APIs — never make real calls in tests
4. Test both happy path and error cases

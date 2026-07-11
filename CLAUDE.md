# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Activate virtual environment (required before running any Python commands)
source venv/bin/activate

# Install dependencies
uv pip install -r requirements.txt

# Run the app (from repo root)
python src/app.py
# Visit http://127.0.0.1:5000

# Run all tests
python -m unittest discover -s tests

# Run a single test
python -m unittest tests.test_app.AppTestCase.test_index
```

## Architecture

Minimal Flask app with no database. Course data lives as a hardcoded Python list of `Course` objects in [src/models.py](src/models.py).

Request flow:

- `GET /` → `index()` in [src/views.py](src/views.py) → passes the full `courses` list to `index.html`
- `GET /course/<course_id>` → `course()` in [src/views.py](src/views.py) → looks up `courses[int(course_id)]` (0-based index), aborts 404 on out-of-range or non-integer input → renders `course.html`

Routes are registered in [src/app.py](src/app.py) via `add_url_rule`. Templates extend a shared base in [src/templates/layout.html](src/templates/layout.html).

Tests in [tests/test_app.py](tests/test_app.py) insert `src/` into `sys.path` directly so the package doesn't need to be installed. They use Flask's built-in test client.

## Development Notes

- Add unit tests for every change and confirm they pass before finishing.
- `venv/` is gitignored; create it with `python -m venv venv` on first setup.
- `course_id` in the URL is a positional list index, not a slug or UUID. Adding or reordering courses in `models.py` changes which URL resolves to which course.

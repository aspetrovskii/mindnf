# AGENTS.md

## Cursor Cloud specific instructions

This is **mindnf** — a client-side educational tool for minimizing DNF (Disjunctive Normal Form) using the Harvard algorithm, served by a Python FastAPI backend.

### Running the dev server

```bash
.venv/bin/uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

The app is then available at `http://127.0.0.1:8000`. See `README.md` for full instructions.

### Key notes

- The `python3.12-venv` system package is required to create the virtualenv. The update script handles venv creation and dependency installation.
- There is **no linter, formatter, or test suite** configured in this repository. The only Python file is `app/main.py`.
- All application logic (truth tables, game, profile) runs entirely **client-side in vanilla JavaScript**; the server only serves HTML templates and static assets.
- Two routes exist: `/` (index) and `/profile`.
- No database, cache, or external API is required.

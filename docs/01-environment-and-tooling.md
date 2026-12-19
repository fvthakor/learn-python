# Day 1: Python Environment & Tooling Setup

## Tools Used
- **`uv`** — Fast Python version, virtual environment, and package manager (replaces `pyenv`, `venv`, `pip`, `poetry`).
- **`ruff`** — Fast linter and code formatter.
- **`pytest`** — Standard testing framework.
- **VS Code** — Editor with Python, Pylance, and Ruff extensions.

## Setup Steps

### 1. Install `uv` & Python
```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
uv python install 3.12
```

### 2. Initialize Project
```powershell
mkdir my-python-app
cd my-python-app
uv init
```

### 3. Manage Dependencies
```powershell
uv add httpx
uv add --dev ruff pytest
```
This creates `.venv/` and `uv.lock`.

### 4. Run Scripts Inside `.venv`
- **Recommended (no activation needed):**
  ```powershell
  uv run python main.py
  ```
- **Manual activation:**
  ```powershell
  .\.venv\Scripts\Activate.ps1
  python main.py
  deactivate
  ```

### 5. Lint, Format & Test
```powershell
uv run ruff check .
uv run ruff format .
uv run pytest
```

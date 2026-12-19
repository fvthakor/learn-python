# Day 1: Python Environment & Tooling Setup

## Tools Used
- **`uv`** — Fast Python version, virtual environment, and package manager (replaces `pyenv`, `venv`, `pip`, `poetry`).
- **`ruff`** — Fast linter and code formatter.
- **`pytest`** — Standard testing framework.
- **VS Code** — Editor with Python, Pylance, and Ruff extensions.

---

## Step 1: Install `uv`
Open PowerShell and run:
```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```
Restart your terminal, then verify:
```powershell
uv --version
```

---

## Step 2: Install Python via `uv`
```powershell
uv python install 3.12
```

---

## Step 3: Create Your First Project
```powershell
mkdir my-python-app
cd my-python-app
uv init
```
This creates:
- `pyproject.toml` — defines dependencies & project config
- `.python-version` — pins the Python version
- `main.py` — entry point

---

## Step 4: Add Dependencies & Virtual Environment
```powershell
uv add httpx
uv add --dev ruff pytest
```
`uv` automatically creates `.venv/` and `uv.lock`.

### Run Scripts Inside `.venv`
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
  *(If PowerShell blocks `Activate.ps1`, run once: `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`)*

---

## Step 5: Lint & Format (`ruff`)
```powershell
uv run ruff check .
uv run ruff format .
```

---

## Step 6: Set Up VS Code
1. Install the **Python** and **Ruff** extensions.
2. Open Command Palette (`Ctrl+Shift+P`) → **Python: Select Interpreter** → choose `.venv\Scripts\python.exe` inside `my-python-app`.
3. Open User Settings JSON (`Ctrl+Shift+P` → **Preferences: Open User Settings (JSON)**) and add:
   ```json
   "[python]": {
     "editor.defaultFormatter": "charliermarsh.ruff",
     "editor.formatOnSave": true,
     "editor.codeActionsOnSave": {
       "source.fixAll": "explicit",
       "source.organizeImports": "explicit"
     }
   }
   ```

---

## Step 7: Run Your First Test (`pytest`)
Create `test_sample.py`:
```python
def add(a: int, b: int) -> int:
    return a + b


def test_add() -> None:
    assert add(2, 3) == 5
```
Run it:
```powershell
uv run pytest
```

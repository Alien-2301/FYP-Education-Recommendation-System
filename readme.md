## Setup

This project uses **Python 3.13** in a virtual environment (`.venv`) inside the
project folder. Each computer has its own `.venv`. Never copy it between
machines or commit it to git: only the code moves, through GitHub.

### 1. Install Python 3.13

**Windows**

```powershell
py install 3.13
```

If the installer asks you to add `C:\Users\<you>\AppData\Local\Python\bin` to
PATH, do it, then reopen the terminal:

```powershell
[Environment]::SetEnvironmentVariable("Path", $env:Path + ";C:\Users\<you>\AppData\Local\Python\bin", "User")
```

**macOS**

Use Python 3.13 from python.org or Anaconda. If you use Anaconda, stop the
`(base)` environment from switching on by itself, so packages do not end up in
the wrong place:

```bash
conda config --set auto_activate_base false
```

Check the version (either 3.13 patch release is fine):

```bash
python3 --version      # macOS
py -V:3.13 --version   # Windows
```

### 2. Get the code

Keep the project **outside OneDrive or iCloud**, because syncing `.venv` and the
database causes locked and corrupted files.

```bash
git clone https://github.com/<your-username>/fyp-recsys.git
cd fyp-recsys
```

### 3. Create the virtual environment (once per computer)

**Windows (PowerShell)**

```powershell
py -V:3.13 -m venv .venv
```

**macOS**

```bash
python3.13 -m venv .venv
```

### 4. Turn the virtual environment on (every new terminal)

| | Windows (PowerShell) | macOS |
|---|---|---|
| Turn on | `.venv\Scripts\Activate.ps1` | `source .venv/bin/activate` |
| Turn off | `deactivate` | `deactivate` |

When it is on, the prompt starts with `(.venv)`. Check for it before running
`pip`, `pytest` or `mooc-ingest`.

If Windows says scripts are disabled, run this once and try again:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

**VS Code:** press Ctrl+Shift+P (Cmd+Shift+P on a Mac), choose
**Python: Select Interpreter** and pick the one inside `.venv`. New VS Code
terminals then turn the environment on for you.

### 5. Install the project

```bash
python -m pip install --upgrade pip
python -m pip install -e ".[dev]"
pre-commit install
```

### 6. Check it works

```bash
python --version   # 3.13.x
pytest             # all tests should pass
```

### Working across two computers

```bash
git pull                          # when you start
git add .
git commit -m "what you changed"
git push                          # before you stop
```

`.venv/` and `data/` are in `.gitignore`, so each computer keeps its own copy.
If you add a library, add it to `pyproject.toml`,
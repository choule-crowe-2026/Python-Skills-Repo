# Python-Skills-Repo
Repo to practice/learn Git through experience.

## Local Python setup

Create a virtual environment so this project's packages stay isolated from other
Python projects on your computer.

### Windows PowerShell

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

When you return to the project later, activate the existing environment with:

```powershell
.\.venv\Scripts\Activate.ps1
```

Run `deactivate` when you want to leave the virtual environment.

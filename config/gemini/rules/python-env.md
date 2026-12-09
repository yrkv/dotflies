---
trigger: always_on
description: "Enforce using .venv/bin/python and forbid modifying Python environments or packages."
---

# Python Environment Rules

When working in any Python project:

1. **Python interpreter selection**:
   - If `.venv/bin/python` exists in the workspace, invoke Python exclusively via `.venv/bin/python` (never bare `python`, `python3`, or system Python).
   - If `.venv/bin/python` does not exist, check whether the workspace is a Python project (e.g. has `pyproject.toml`, `uv.lock`, `requirements.txt`, or `setup.py`). If so, stop and ask the user rather than falling back to system Python or creating a venv.
   - Otherwise (e.g. standalone scripts with no project manifest), falling back to `python3` is fine.

2. **Never modify packages or environments**:
   - Do not run `uv sync`, `uv run`, `uv add`, `uv remove`, `uv lock`, `uv pip`, `uv venv`, `pip install`, `pip uninstall`, or any other environment/package-management command.
   - Do not create, recreate, or alter `.venv`, `pyproject.toml` dependencies, or `uv.lock` unless the user explicitly asks you to.
   - If a required package is missing or an import fails, report the error to the user and stop—do not attempt to install it.

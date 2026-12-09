---
trigger: always_on
description: "Enforce using .venv/bin/python and forbid modifying Python environments or packages."
---

# Python Environment Rules

When working in any Python project:

1. **Always use `.venv/bin/python`**:
   - Invoke Python exclusively via `.venv/bin/python` (e.g. `.venv/bin/python script.py`, `.venv/bin/python -m pytest`).
   - Never run bare `python`, `python3`, or system Python.
   - If `.venv/bin/python` does not exist in the workspace, stop and ask the user rather than falling back to another interpreter or creating a venv.

2. **Never modify packages or environments**:
   - Do not run `uv sync`, `uv run`, `uv add`, `uv remove`, `uv lock`, `uv pip`, `uv venv`, `pip install`, `pip uninstall`, or any other environment/package-management command.
   - Do not create, recreate, or alter `.venv`, `pyproject.toml` dependencies, or `uv.lock` unless the user explicitly asks you to.
   - If a required package is missing or an import fails, report the error to the user and stop—do not attempt to install it.

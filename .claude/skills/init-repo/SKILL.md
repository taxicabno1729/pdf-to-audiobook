---
name: init-repo
description: Initialize a new Python project with uv, git, and standard tooling. Creates pyproject.toml, .gitignore, README, and makes an initial commit.
disable-model-invocation: true
argument-hint: "[project-name]"
allowed-tools: Bash, Write, Read, Edit
---

Initialize a new Python project. The project name/path is: $ARGUMENTS

Follow these steps exactly:

## 1. Determine project directory

If $ARGUMENTS is empty, use the current working directory as the project root. Otherwise, create and move into the named directory.

```bash
# If a name was given:
mkdir -p $ARGUMENTS && cd $ARGUMENTS
# Otherwise stay in current dir
```

## 2. Initialize uv project

```bash
uv init --no-workspace
```

This creates:
- `pyproject.toml`
- `.python-version`
- `hello.py` (delete this — it's a placeholder)

Delete the placeholder:
```bash
rm -f hello.py
```

Then create a proper package layout:
```bash
mkdir -p src/$(basename $(pwd) | tr '-' '_')
touch src/$(basename $(pwd) | tr '-' '_')/__init__.py
```

Update `pyproject.toml` to use the src layout — set `packages` correctly using `uv`'s conventions.

## 3. Create a Python-specific .gitignore

Write a `.gitignore` file with these contents:

```
# Python
__pycache__/
*.py[cod]
*.pyo
*.pyd
*.egg
*.egg-info/
dist/
build/
*.so
*.dylib

# uv / venv
.venv/
venv/
.uv/

# Type checking
.mypy_cache/
.dmypy.json
.pytype/
.pyre/

# Testing
.pytest_cache/
.coverage
coverage.xml
htmlcov/

# Editors
.vscode/
.idea/
*.swp
*.swo
*~
.DS_Store

# Env
.env
.env.*
!.env.example
```

## 4. Create a README.md

Write a minimal `README.md`:

```markdown
# <project-name>

## Setup

Requires [uv](https://docs.astral.sh/uv/).

```sh
uv sync
```

## Development

```sh
uv run pytest
```
```

Replace `<project-name>` with the actual project name.

## 5. Initialize git and make first commit

```bash
git init
git add .
git commit -m "chore: initial project setup with uv"
```

## 6. Final check

Run:
```bash
uv sync
```

And confirm there are no errors. Report the final directory structure to the user using `ls -la` and the contents of `pyproject.toml`.

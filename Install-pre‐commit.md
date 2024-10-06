# Setting up `pre-commit`

1. Create a Python Virtual Environment and activate it.
   * Linux:
     ```bash
     python3 -m venv .venv
     source .venv/bin/activate
     ```
   * Windows:
     ```
     python -m venv .venv
     .venv\Scripts\activate.bat
     ```
2. Install `pre-commit`.
   ```bash
   pip install pre-commit
   ```
3. Install `pre-commit` hooks.
   ```bash
   pre-commit install
   pre-commit install --hook-type commit-msg
   ```
### Using Pip

1. Create Virtual Environment
```bash
python3 -m venv ism_venv
```

2. Activate Environment

- Linux / macOS:
    ```bash
    source ism_venv/bin/activate
    ```
- Windows (Command Prompt):
    ```
    ism_venv\Scripts\activate.bat
    ```
- Windows (PowerShell):
    ```ps
    ism_venv\Scripts\Activate.ps1
    ```

3. Install Dependencies
```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```
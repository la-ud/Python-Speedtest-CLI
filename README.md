speedtest_tool v2.5 (ASCII UI)

Install
-------
python -m venv .venv
# activate virtualenv:
# Linux/macOS: source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
# Windows CMD: .venv\Scripts\activate.bat

pip install -r requirements.txt

Usage
-----
python -m speedtest_tool.cli_v2 --mode basic
python -m speedtest_tool.cli_v2 --mode advance

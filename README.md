speedtest_tool v2.5 (ASCII UI)

What's new in 2.5
- Fixed basic mode rendering: UI now strictly separates basic vs advance rendering.
- Rebuilt ui_ascii.py to be safe and PEP8-consistent.
- core.py unchanged.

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

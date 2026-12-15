# YouTube Video Downloader (PyQt)

A lightweight desktop GUI application built with **Python** and **PyQt** for downloading YouTube videos via a simple form interface.

## Files

- `main.py` — Application entry point
- `mainPage.py` — Main window logic and download orchestration
- `main.ui` — Qt Designer UI layout
- `subprocess_ui.py` — Helper UI bindings for background download execution

## Running Locally

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install PyQt5 pytube
python3 main.py
```

> Note: Educational/personal desktop utility. Respect YouTube's Terms of Service and content copyrights when downloading media.

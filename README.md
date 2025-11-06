# HandStretch — stretch visuals with your palms

HandStretch is a small demo that controls a stylized canvas using hand gestures from your webcam. Move your palms apart to stretch the colored panels, pinch to compress, or open your hand to highlight the UI.

Built with: OpenCV  MediaPipe Hands  PyQt5

---

## Quick start

Requirements

- Python 3.8+
- A webcam

Install (PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Run the demo

```powershell
python main.py
```

---

## What it does

- Top panel: live webcam with gesture overlays
- Bottom panel: stacked colored panels that animate based on gestures

Gesture mapping

- Pinch — thumb + index finger close: compresses the panels
- Open — most fingers extended: neutral/highlight state
- Stretch (TwoHand Distance) — palms apart: stretches the panels (the main interaction)

---

## Files

- `main.py` — PyQt5 GUI and application entry
- `gestures.py` — MediaPipe wrapper and gesture helpers
- `ui_styles.py` — color constants and layout sizes
- `requirements.txt` — pip packages to install

---

## Code of Conduct

This project follows a simple, friendly code of conduct: be respectful, be constructive.

If you need to report an issue or conduct concern, open a GitHub issue and tag @tubakhxn.

---

## Contributing & Credit

If you want to contribute, fork the repo and open a pull request. For small changes (typos, readme tweaks) a direct PR is fine.

Author / Repo: https://github.com/tubakhxn

If you use this project in a reel or demo, please credit @tubakhxn.

---

## License



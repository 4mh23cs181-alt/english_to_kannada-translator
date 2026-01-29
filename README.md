English → Kannada Translator (Text + Speech)

This small Flask app translates English text to Kannada and provides Kannada speech (TTS).

Files added:
- `app.py` — Flask application with `/translate` and `/tts` endpoints.
- `templates/index.html` — Simple web UI.
- `requirements.txt` — Python dependencies.

Quick start (Windows):

1. Create and activate a virtual environment (optional but recommended):

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

2. Install dependencies:

```powershell
pip install -r requirements.txt
```

3. Run the app:

```powershell
python app.py
```

4. Open your browser at `http://127.0.0.1:5000` and try the translator.

Notes:
- The translator uses `googletrans` and the TTS uses `gTTS`, both require internet access.
- If the audio doesn't play immediately, click the play control after translation.


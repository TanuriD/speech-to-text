## Voice to Text (Flask + Whisper)

A minimal Flask service that transcribes uploaded audio to text using OpenAI Whisper.

### Features
- POST `/transcribe` accepts an audio file and returns transcribed text
- Simple HTML UI served at `/` (see `templates/index.html`)
- CORS enabled for easy browser use

### Requirements
- Python 3.9+
- FFmpeg available on PATH (required by Whisper)

### Setup (Windows PowerShell)
```powershell
# 1) Create and activate virtual environment
python -m venv venv
./venv/Scripts/Activate.ps1

# 2) Install dependencies
pip install --upgrade pip
pip install -r requirements.txt

# 3) Install FFmpeg (choose one)
# Option A: Chocolatey (admin PowerShell)
choco install ffmpeg -y
# Option B: Manual
# - Download from https://www.gyan.dev/ffmpeg/builds/
# - Extract, then add the "bin" folder to your PATH
```

### Run
```powershell
python app.py
```
The app starts on `http://127.0.0.1:5000/` by default.

### API
- `GET /` — Renders the upload page
- `POST /transcribe` — Multipart form upload
  - Form field: `audio` (e.g., `.webm`, `.wav`, `.mp3`)
  - Response: JSON `{ "text": "..." }` or `{ "error": "..." }`

Example using `curl`:
```bash
curl -X POST http://127.0.0.1:5000/transcribe \
  -F "audio=@sample.webm" \
  -H "Accept: application/json"
```

### Notes
- The app loads the Whisper `base` model at startup (`whisper.load_model("base")`).
  - You can change this to `tiny`, `small`, `medium`, or `large` for different quality/speed tradeoffs.
- First run downloads the model; keep an internet connection.
- If you see FFmpeg errors, ensure FFmpeg is installed and on PATH.

### Troubleshooting
- Torch install issues on CPU-only machines: try installing CPU wheels first, then `openai-whisper`.
- If port 5000 is in use, change it in `app.py` or set an env var.

### Project Structure
```
app.py
requirements.txt
static/          # CSS and assets
templates/       # HTML (index.html)
venv/            # Virtual environment (local)
```

### License
MIT (or your preferred license)

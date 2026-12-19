# Yatra – AI Tourism Chatbot (Secure Backend Edition)

This version of **Yatra** keeps your Gemini API key completely hidden on the server using a lightweight Python Flask backend (`app.py`), so you can safely push your code to a public GitHub repository and deploy it on Render.

## Files Included
- `app.py` – Flask server that serves `index.html` and proxies `/api/chat` to the Google Gemini API.
- `index.html` – Frontend chatbot UI (no API key inside!).
- `requirements.txt` – Python dependencies (`flask`, `requests`, `gunicorn`).
- `.env.example` – Example environment variables file.
- `.gitignore` – Prevents `.env` and cache files from being committed to GitHub.

## Deploy on Render (Web Service)
1. Upload/push these files to your GitHub repository (`Madan-commits/tourism-chatbot`), replacing the old `index.html` and deleting the old `config.js`.
2. In Render, click **+ New** → **Web Service** and select your repository.
3. Configure:
   - **Language / Runtime:** `Python 3`
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `gunicorn app:app`
4. Under **Environment Variables**, add:
   - **Key:** `GEMINI_API_KEY`
   - **Value:** *(paste your fresh API key from Google AI Studio)*
5. Click **Deploy Web Service**.

## Run Locally (macOS Terminal)
```bash
pip install -r requirements.txt
export GEMINI_API_KEY="your_fresh_api_key"
python3 app.py
```
Then open `http://localhost:5000` in your browser.

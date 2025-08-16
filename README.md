# Fish Compatibility System (Flask, Google Login, SQLite)

A sleek, production-ready web app for fishkeeping hobbyists. Sign in with Google, enter tank parameters,
select species, and get an instant compatibility score with clear suggestions.

## Features
- Flask + Authlib (Google Login)
- SQLite via SQLAlchemy (no external DB required)
- TailwindCSS (CDN) + HTMX + Alpine for a smooth, modern UI
- Gunicorn Procfile for one-process hosting
- Dockerfile (optional)
- .env example provided

## Quickstart (Local)
1. Clone or unzip this folder.
2. Create and fill `.env` (copy from `.env.example`). Get Google OAuth creds:
   - Go to Google Cloud Console → Credentials → Create OAuth Client ID (Web Application)
   - Authorized redirect URI: `http://localhost:8000/auth/google`
3. Install Python 3.11+ and run:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # on Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   flask --app app run  # or: python app.py
   ```
   Or with Gunicorn (recommended):
   ```bash
   PORT=8000 gunicorn -w 1 -k gthread -b 0.0.0.0:$PORT app:app
   ```

## Deploy Anywhere (examples)
- **Any VM/server**: Install Python + `pip install -r requirements.txt` then use the Gunicorn command above. Use Nginx to reverse proxy `:8000`.
- **Render/Heroku/Fly.io**: Use the provided `Procfile`. Set environment variables from `.env.example`.
- **Docker**: `docker build -t fish-compat . && docker run -p 8000:8000 --env-file .env fish-compat`

## Notes
- For local dev only: `OAUTHLIB_INSECURE_TRANSPORT=1` in `.env`. Remove it in production and use HTTPS.
- Default DB is `sqlite:///app.db` created on first run.
- Edit `static/fish_data.json` to expand the species list.

Enjoy and happy fishkeeping! 🐠
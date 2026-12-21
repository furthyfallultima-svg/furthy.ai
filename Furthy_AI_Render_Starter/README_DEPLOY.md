# Furthy AI — Render deployment starter

## Included
- `server.py` — Flask backend with a `/health` endpoint and production port support.
- `index.html` — Furthy AI interface with a copyright notice.
- `requirements.txt` — Python dependencies, including Gunicorn.
- `render.yaml` — Render Blueprint configuration.
- `LICENSE` — project copyright notice.

## Before making the service public
This starter is not a full production security review. The current app has no user
accounts or authentication, and its chat endpoint can be called by anyone who can
reach the service. Add abuse protection/rate limiting, a clear privacy notice,
and review data handling before inviting public users. Do not collect sensitive
information. Get a parent/guardian to help review account, hosting, privacy,
and publication decisions.

The browser stores chat history and ECHO memories in local browser storage.
Messages and supplied memories are sent to the backend for AI responses, then
processed by the configured Groq service. This app does not currently provide
cross-device account sync or server-side user accounts.

## Deploy on Render
1. Put these files in the root of a Git repository.
2. Keep the repository private while preparing and testing.
3. Connect the repository to Render and create a **Web Service** (or use the
   included `render.yaml` as a Blueprint).
4. Set the secret environment variable `GROQ_API_KEY` in Render's Environment
   settings. Paste the key into Render's secret field only; never commit it,
   put it in `server.py`, or place it in `index.html`.
5. Use:
   - Build command: `pip install -r requirements.txt`
   - Start command: `gunicorn server:app --bind 0.0.0.0:$PORT`
   - Health check path: `/health`
6. Deploy, then test `/health` and the chat flow.
7. Keep public sharing disabled until security, privacy, and age-appropriate
   content safeguards have been reviewed.

Render's free web services may spin down after inactivity and can take time to
wake. Check current Render plan terms before choosing a paid option.

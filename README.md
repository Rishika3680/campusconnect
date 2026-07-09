# CampusConnect

A one-stop campus platform: lost & found (AI-matched), notes + AI explanations, a doubt
solver, skill barter with a leaderboard, PYQ topic prediction, anonymous course pulse
feedback, course ratings with sentiment, an AI mock-test generator, AI-matched study
groups, a resource marketplace, campus events with RSVP reminders, a career/elective
recommender, a notification inbox, and a teacher-facing analytics + assignment-similarity
dashboard.

Built with Flask + SQLAlchemy + scikit-learn (TF-IDF similarity is the core matching
technique reused across most modules) + Groq's LLM API for generative features.

---

## 1. Features

| Module | What it does |
|---|---|
| Lost & Found | Post lost/found items; TF-IDF similarity auto-matches and emails a likely match. |
| Notes & Ask | Share notes, upvote them, ask AI questions against them, auto-generate flashcards. |
| Doubt Solver | Post a doubt, get an AI answer, escalate unanswered ones to a teacher. |
| Skill Barter | List what you can teach / need help with; get matched; earn credits on completion. |
| PYQ Predictor | Upload past papers; see the highest-weight recurring topics. |
| Anonymous Pulse | Submit confusion/feedback with no name attached; teachers see aggregated insight. |
| Leaderboard | Ranks top helpers from Skill Barter; awards badges at helper-count milestones. |
| Course Ratings | Star rating + review; sentiment (positive/neutral/negative) computed offline. |
| Mock Test Generator | AI writes an 8-question quiz from PYQ topics + top-voted notes for a subject. |
| Study Groups | Auto-matches you with others whose "needs help with" text is similar to yours. |
| Marketplace | List/sell/rent books, calculators, cycles, etc. |
| Campus Events | Add events, RSVP, get a reminder in your notification bell. |
| Career Guide | AI suggests electives/career paths from your skill profile + interests. |
| Notifications | Central inbox — barter requests, matches, RSVPs, group matches all land here. |
| Assignment Checker *(teacher)* | Pairwise TF-IDF similarity across submissions to flag likely copy-paste. |
| Analytics *(teacher)* | Platform-wide usage counts and per-module activity. |

---

## 2. Architecture

```
app.py         Routes, request handling, session/auth, notifications
models.py      SQLAlchemy models (all tables)
services.py    TF-IDF matching, sentiment, LLM calls (Groq), mock-test/career generation
mailer.py      SMTP email alerts (optional — no-ops if not configured)
templates/     Jinja2 HTML (one file per page, extends base.html)
static/        style.css + one JS file per interactive page
```

- **Auth**: server-side sessions, passwords hashed with Werkzeug (`generate_password_hash`
  / `check_password_hash`) — never stored or compared in plaintext.
- **Matching engine**: `TfidfVectorizer` + `cosine_similarity` from scikit-learn, reused for
  Lost & Found matching, Notes search, Skill Barter matching, Study Group matching, and
  the Assignment Similarity Checker.
- **AI features**: call Groq's OpenAI-compatible chat completions endpoint
  (`llama-3.3-70b-versatile`). If `GROQ_API_KEY` is not set, these features return a clear
  "DEMO MODE" message instead of crashing — the app is fully explorable without a key.
- **Database**: SQLite locally, Postgres in production (auto-detected via `DATABASE_URL`
  — see below). No manual DB setup required either way.

---

## 3. Local setup

```bash
git clone <your-repo-url>
cd campusconnect
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
# edit .env — at minimum set GROQ_API_KEY to unlock the AI features
python app.py
```

Visit `http://localhost:5000`. A local `campusconnect.db` (SQLite) is created automatically
on first run — nothing else to install.

**Never commit `.env` or hardcode API keys in the source.** `.gitignore` already excludes
`.env` and `*.db`. Read a key only via `os.environ.get("GROQ_API_KEY", "")` — never as a
hardcoded fallback string, or it ends up permanently in your git history.

---

## 4. Environment variables

| Variable | Required | Purpose |
|---|---|---|
| `GROQ_API_KEY` | For AI features | Free tier at https://console.groq.com/keys (no card needed). Without it, AI features run in demo mode. |
| `DATABASE_URL` | In production | Postgres connection string. Most hosts inject this automatically when you attach a Postgres addon. Leave unset locally to use SQLite. |
| `SECRET_KEY` | Yes, in production | Random string signing session cookies. Generate with `python -c "import secrets; print(secrets.token_hex(32))"`. |
| `EMAIL_ADDRESS` / `EMAIL_PASSWORD` | Optional | Gmail SMTP alerts for Lost & Found matches / logins. Use a Gmail **App Password**, not your real password. Skipped silently if unset. |
| `FLASK_DEBUG` | No | `1` for local dev (auto-reload, verbose errors). Leave `0`/unset in production — this also enables secure session cookies. |
| `PORT` | No | Set automatically by most hosts; defaults to `5000` locally. |

---

## 5. Deploying to production (Render — free, recommended)

This repo already includes `Procfile`, `render.yaml`, and a `gunicorn` production server,
plus a `/healthz` endpoint for uptime checks.

1. Push this repo to GitHub (`.env` and `*.db` are already gitignored).
2. On https://render.com → **New +** → **Blueprint** → point it at your repo. Render reads
   `render.yaml` and provisions both the web service and a free Postgres database
   automatically, wiring `DATABASE_URL` for you.
   *(No `render.yaml`/Blueprint access? Create a Web Service manually: build command
   `pip install -r requirements.txt`, start command `gunicorn app:app`.)*
3. In the service's **Environment** tab, add the secrets Render can't generate for you:
   `GROQ_API_KEY`, and optionally `EMAIL_ADDRESS` / `EMAIL_PASSWORD`.
   (`SECRET_KEY` is auto-generated by the blueprint; `DATABASE_URL` is auto-wired.)
4. Deploy. Your app is live at `https://<your-service>.onrender.com`, backed by a real
   Postgres database that persists across restarts and redeploys.

**Why Postgres and not SQLite in production:** most hosts (including Render's free tier)
use an ephemeral filesystem — a SQLite file gets wiped on every restart/redeploy. The app
auto-detects `DATABASE_URL` and switches to Postgres with no code changes needed; SQLite
is only used as the zero-setup default for local development.

Other hosts (Railway, Fly.io, PythonAnywhere) work too — the same `Procfile` /
`requirements.txt` apply; just make sure `DATABASE_URL` and `SECRET_KEY` are set as env
vars there as well.

---

## 6. Production checklist

- [ ] `SECRET_KEY` set to a real random value (not the `dev-secret-change-me` default)
- [ ] `DATABASE_URL` pointing at Postgres (not SQLite) so data survives restarts
- [ ] `GROQ_API_KEY` set (rotate immediately if it was ever pasted anywhere public/shared)
- [ ] `FLASK_DEBUG` unset or `0`
- [ ] `.env` and `*.db` are not committed to git (already in `.gitignore`)
- [ ] `/healthz` returns `{"status": "ok"}` after deploy

---

## 7. Tech stack

Flask 3, Flask-SQLAlchemy, scikit-learn (TF-IDF + cosine similarity), Groq LLM API,
Gunicorn, SQLite (dev) / PostgreSQL (prod), vanilla JS + Jinja2 templates (no frontend
build step required).

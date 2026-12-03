# OpenClaw Pi Local Agent

A local-first agent scaffold for a Raspberry Pi 5 (16 GB) using:

- FastAPI for REST + server-rendered HTML5 UI
- JWT cookie auth with refresh rotation
- Ollama for local model inference
- SQLite for users, refresh tokens, approvals, and metadata
- file-backed memory (`jsonl` + `md`)
- safe tool execution for allowlisted CLI tools and local Python scripts

## Features

- Same-origin HTML5 web interface (`/app`)
- Login/logout with JWT access + refresh cookies
- CSRF protection for state-changing browser requests
- Local-only Ollama access through the backend
- Tool registry with explicit allowlists and approval gates
- Memory files for sessions, rolling summaries, and durable facts
- Approval queue for write/destructive operations

## Tool examples

### CLI-backed tools
- `system_overview`: uptime, RAM, disk, optional Pi temp
- `journal_tail`: read tails from allowlisted systemd services
- `ollama_models`: show locally available Ollama models

### Local Python scripts
- `search_documents`: search local notes/docs for a query
- `append_note`: write a local note (approval required)
- `backup_memory`: archive memory folder (approval required)

## Quick start

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Run the setup wizard — it writes `.env` and seeds the admin user in one step:

```bash
python -m app.setup
```

The wizard will ask for:
- admin username and password
- whether the app will run behind HTTPS (sets `OPENCLAW_COOKIE_SECURE`)
- Ollama model and base URL
- allowed origin

Then start the app:

```bash
uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

Open:

- `http://127.0.0.1:8000/login`

To reset the admin password later:

```bash
python -m app.reset_admin_password
```

## Suggested production deployment

- FastAPI on `127.0.0.1:8000`
- Ollama on `127.0.0.1:11434`
- Caddy or Nginx as TLS reverse proxy
- systemd service for the app and Ollama
- `OPENCLAW_COOKIE_SECURE=true` behind HTTPS

## Files

```text
app/
  main.py
  setup.py
  auth.py
  security.py
  db.py
  memory.py
  agent.py
  ollama_client.py
  selfcheck.py
  seed_admin.py
  reset_admin_password.py
  tools/
local_scripts/
templates/
static/
systemd/
memory/
```

## Notes

- This project intentionally avoids arbitrary shell execution.
- Each CLI/script tool must be explicitly registered in `app/tools/registry.py`.
- Approval-gated tools are not executed until the user approves them in the UI.

## AI-assistance disclosure

This project was created by a human author with significant assistance from
an AI coding assistant.

The AI was used for:

- Brainstorming the architecture and feature set.
- Iterating on the interpreter logic and JSON runtime design.
- Helping refine the GUI bridge and example scripts.
- Producing and polishing documentation like this README.

All code and decisions were reviewed and accepted by a human before being committed.

# AI Lead Automation (n8n demo)

> Portfolio demo project. All leads are fictional.

**Status:** Phase 3 (form, validation, AI scoring and AI checks work). Google Sheets and Slack are not connected yet.

## What it will do

A lead fills in a form. Gemini summarises and scores the lead, Google Sheets stores it, and Slack alerts the team.
The AI reply is only ever saved as a draft for a person to review. If the AI fails, the lead is still saved and marked "Needs review".

## Run it

You need Docker Desktop, running.

```
docker compose up -d
```

Open http://localhost:5678

| Task | Command |
|---|---|
| Check status | `docker compose ps` |
| See logs | `docker compose logs --tail 50` |
| Restart | `docker compose restart` |
| Stop (keeps data) | `docker compose down` |

**Warning:** `docker compose down -v` deletes all n8n data.

## Folders

| Folder | Contents |
|---|---|
| `workflows/` | Exported n8n workflows, without secrets |
| `test-data/` | Fictional leads |
| `docs/` | Test results and notes |
| `screenshots/` | Portfolio images |

API keys are entered only in n8n's Credentials screen, never in these files.

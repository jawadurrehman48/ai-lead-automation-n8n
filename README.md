# AI Lead Automation (n8n demo)

> **Demo project.** All leads are fictional. This is not client work.

An n8n workflow that scores new leads with AI, saves them in Google Sheets and alerts the team in Slack.

## What it does

1. A lead fills in a form: name, email, company, budget and message.
2. The data is cleaned and checked.
3. Gemini returns a summary, category, urgency, score, reason and reply draft in a fixed JSON format.
4. Code checks the AI answer. If it is invalid or the AI fails, the lead is still saved and marked "Needs review".
5. The lead is saved in Google Sheets. A repeat email updates the same row and keeps the earlier message.
6. Slack gets an alert: Hot (70+), Warm (40-69) or Cold (below 40).
7. The reply stays in the sheet as a draft. It is never sent automatically.

If Google Sheets fails, the full lead is posted to Slack instead.

See the [diagram](docs/workflow-diagram.md) and the [test results](docs/test-results.md): 12 of 12 test leads gave the expected result.

## Set it up

You need Docker Desktop, a Gemini API key, a Google account and a Slack workspace.

1. Run `docker compose up -d` and open http://localhost:5678
2. In n8n, add three credentials: Google Gemini(PaLM) Api, Google Sheets OAuth2 API and Slack API.
3. Create a Google Sheet with a tab named `Leads` and these headers in row 1, one per column:
   `lead_key, lead_id, first_received_at, last_received_at, submissions, name, email, company, budget, message, summary, category, urgency, score, tier, reason, reply_draft, status, review_notes, history`
4. Import `workflows/ai-lead-automation.json`.
5. Select your credentials in the Gemini, Google Sheets and Slack nodes.
6. Replace `YOUR_SPREADSHEET_ID` (two Sheets nodes and "Write Slack Alert") and `YOUR_SLACK_CHANNEL_ID` (two Slack nodes). Invite the bot to the channel.
7. Click **Publish**, then open http://localhost:5678/form/lead-demo

## Everyday commands

| Task | Command |
|---|---|
| Start | `docker compose up -d` |
| Check status | `docker compose ps` |
| See logs | `docker compose logs --tail 50` |
| Stop (keeps data) | `docker compose down` |

**Warning:** `docker compose down -v` deletes all n8n data.

## Security

- API keys are stored encrypted in n8n and are not in this repository.
- n8n is reachable only from this computer.
- The lead's text is sent to the AI separately from the rules and treated as data.
- The lead's email field is not sent to the AI.
- Lead text cannot run as a spreadsheet formula or notify a Slack channel.

## Limits

This is a local demo. A live version would need HTTPS hosting, spam protection on the form and testing with real leads. Other limits are listed in the [test results](docs/test-results.md).

## Folders

| Folder | Contents |
|---|---|
| `workflows/` | The workflow, with placeholder IDs |
| `test-data/` | 12 fictional leads with expected results |
| `docs/` | Diagram, test results and portfolio texts |
| `screenshots/` | Portfolio images |

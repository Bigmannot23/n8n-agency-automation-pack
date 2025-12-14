# n8n-agency-automation-pack
Production-grade n8n workflows for agencies: speed-to-lead, onboarding, reporting, lead scoring, and SLA monitoring—each with docs, Mermaid diagrams, and demo steps.
# n8n-agency-automation-pack

## What’s inside

1) **Lead Capture & Speed-to-Lead**  
New lead → validate → upsert CRM (or Sheet) → assign owner → Slack ping → follow-up task/log

2) **Client Win → Onboarding Engine**  
Closed Won → create folder/project → welcome email + intake form → reminders if incomplete

3) **Daily Ads Reporting & KPI Alerts**  
Daily cron → fetch metrics (real or mock) → append to Sheet → alert on obvious failures

4) **Lead Enrichment, Scoring & Routing**  
New/updated lead → enrich (real or mock) → score → tier/ICP → route + notify

5) **SLA & Ops Health Monitor**  
Cron watchdog → detects “should-have-happened-but-didn’t” → grouped Slack summary + optional logging

---

## Quick start (demo path)

### Prereqs
- n8n (tested with **v1.119.x**; should work on recent v1.x)
- Accounts (any subset works; mock mode supported):
  - Google Sheets (recommended as the lightweight “CRM + logs”)
  - Slack
  - Gmail (optional; mock send supported)
  - Optional: HubSpot / ClickUp / Asana / Trello (swap in as you like)

### Import a workflow
1. Open n8n → **Workflows** → **Import from File**
2. Select `*/workflow.json`
3. Open the workflow → set credentials (Google/Slack/Gmail/etc.)
4. Run in **MOCK** mode first (see below)

---

## Global guardrails (used across workflows)

- **At-least-once delivery safe** (webhooks may retry → duplicates possible)
- **Idempotency / dedupe** where it matters (typically by email / external ID)
- **Explicit timeouts + bounded retries**
- **Rate limits / pacing** (avoid spam + API bans)
- **DLQ-style error routing** (failed items captured with reason + correlation id)
- **Logging** to a Sheet so you can prove runs end-to-end

---

## Environment variables (recommended)
Create these in n8n (Settings → Variables) or use `.env` if self-hosted.

- `MOCK_SEND` = `true|false` (default: `true` for demos)
- `SEND_INTERVAL_MS` = `60000` (>= 60s pacing for outbound actions)
- `DAILY_CAP` = `10` (safe demo cap)
- `QUIET_HOURS` = `true|false` (optional)
- `CAMPAIGN_ID` = `demo` (optional)

> Not every workflow uses every variable, but keeping them consistent makes the pack easy to operate.

---

## Hiring manager: start here

If you’re reviewing this repo to assess execution quality:

1. Open **01-lead-capture-speed-to-lead/**
   - Read `README.md` (Trigger Contract + demo steps)
   - View `diagram.mmd` (full graph)
   - Watch the Loom in `loom.md`
2. Then skim **05-sla-ops-health-monitor/** (shows operational thinking)

Each workflow includes:
- **Trigger Contract** (what event starts it + what guarantees exist)
- **Inputs/outputs**
- **Demo steps**
- **Failure mode** (forced DLQ path to prove error handling)

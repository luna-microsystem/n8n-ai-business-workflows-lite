# n8n AI & Boring Business Workflows — Free Lite Edition

Two production-ready, plug-and-play **n8n v1.x+ JSON workflows** from **Luna Microsystem** — free to import, inspect, and run on your own n8n Cloud or self-hosted Docker instance.

### Included Free Workflows (`workflows/`)
1. **`01_invoice_email_to_sheets.json`** — Watches an IMAP inbox for incoming invoices/receipts, extracts Vendor, Invoice #, Date, Tax, and Total via OpenAI (`gpt-4o-mini`), appends a clean row to Google Sheets, and fires a Slack alert.
2. **`06_inbound_lead_qualifier_ai.json`** — Receives form submissions via Webhook, scores each lead 1–10 with an AI summary, logs to Notion CRM, and immediately notifies Slack for Hot Leads (score >= 7).

### Quick Import (30 Seconds)
1. Download or clone this repository.
2. In n8n, open a new workflow → click **`...` → Import from File** → select any `.json` file.
3. Follow the built-in **Sticky Note** on the canvas to attach your credentials and replace placeholders (`YOUR_SHEET_ID`, `YOUR_SLACK_CHANNEL`, `YOUR_NOTION_DATABASE_ID`).

---

### Want All 15 Workflows? (Full Pack — $29 One-Time)
Unlock the complete **n8n AI & Boring Business Automation Pack (15 Plug-and-Play Workflows)** across Finance Ops, Lead Gen & Sales, and Inbox Productivity — plus the printable Setup Guide:

| Pillar | Workflows Included in Full Pack |
| :--- | :--- |
| **Finance & Ops (5)** | Invoice Email → Sheets & Slack, Stripe → Notion & Slack, Daily Cashflow Digest, AI Expense Categorizer, Weekly Sheets JSON Backup |
| **Lead Gen & Sales (5)** | AI Inbound Lead Qualifier, AI Personalized Gmail Draft Reply, Competitor Page Change Monitor, RSS → LinkedIn & X Drafts, Stale Lead Follow-Up Reminder |
| **Productivity & Inbox (5)** | AI Inbox Triage & Auto-Draft, Meeting Notes → Action Items, Support Ticket Sentiment Router, 8 AM Executive Briefing, Multi-RSS Trend Digest |

👉 **[Get the Complete 15-Workflow Pack ($29 One-Time, Zero Subscription)](https://satokiharu.gumroad.com/l/n8n-ai-boring-business-pack)**

---

*Built by **Haruto Satoki — Luna Microsystem** • MIT License (Lite Edition).*

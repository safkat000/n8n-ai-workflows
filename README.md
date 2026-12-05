# n8n AI Automation Workflows

A collection of production-style [n8n](https://n8n.io) workflows for sales, lead generation, client onboarding and content tracking. Most of them use OpenAI models for the parts that need judgement: qualifying leads, writing proposals, summarizing websites and drafting personalized outreach.

Each workflow is a self-contained JSON export. You can import it into any n8n instance, connect your own credentials and run it.

---

## Workflows

| # | Workflow | What it does | Trigger | Integrations |
|---|----------|--------------|---------|--------------|
| 01 | [AI Email Lead Qualifier & Auto-Responder](workflows/01-ai-email-lead-qualifier) | Reads new inbound emails, uses AI to tell real inquiries from spam, and replies to qualified leads with a booking link | Gmail (polling) | Gmail, OpenAI |
| 02 | [AI Proposal Generator](workflows/02-ai-proposal-generator) | Turns a sales-call form into a tailored proposal, built in Google Slides (free) or PandaDoc (paid), and emails it to the client | n8n Form | OpenAI, Google Drive, Google Slides, PandaDoc, Gmail |
| 03 | [Booking to CRM & Client Onboarding](workflows/03-booking-to-crm-onboarding) | Creates a ClickUp CRM task when a meeting is booked, alerts the team in Slack, and sends a welcome email when the deal status changes | Webhook + ClickUp | ClickUp, Slack, Gmail |
| 04 | [Hacker News AI Story Tracker](workflows/04-hacker-news-ai-tracker) | Pulls AI-related stories from Hacker News on a schedule and logs them to Google Sheets | Schedule / Manual | HN Algolia API, Google Sheets |
| 05 | [AI Website Lead Enrichment](workflows/05-website-lead-enrichment) | Scrapes each lead's website and writes back an AI summary plus a cleaned phone number and email | Manual | Google Sheets, Firecrawl, OpenAI |
| 06 | [AI Lead Generation & Icebreaker Writer](workflows/06-ai-lead-generation-icebreakers) | Finds businesses through Google Search, scrapes their sites, extracts contact details and writes a personalized one-line icebreaker for each | Manual | Apify, Firecrawl, OpenAI, Google Sheets |

---

## Repository structure

```
.
├── README.md
└── workflows/
    ├── 01-ai-email-lead-qualifier/
    │   ├── README.md          # What it does, setup, placeholders to replace
    │   └── workflow.json      # n8n export, ready to import
    ├── 02-ai-proposal-generator/
    ├── 03-booking-to-crm-onboarding/
    ├── 04-hacker-news-ai-tracker/
    ├── 05-website-lead-enrichment/
    └── 06-ai-lead-generation-icebreakers/
```

---

## Getting started

### Prerequisites

- An n8n instance: [n8n Cloud](https://n8n.io/cloud/) or [self-hosted](https://docs.n8n.io/hosting/) (a recent 1.x release is recommended)
- Accounts for the services the workflow uses (listed in the table above)
- For workflows 05 and 06, the **Firecrawl** and **Apify** community nodes:
  `Settings → Community Nodes → Install` and add `@mendable/n8n-nodes-firecrawl` and `@apify/n8n-nodes-apify`

### Import a workflow

1. Open n8n and create a new workflow.
2. Click the **⋯** menu (top right) → **Import from File…** and pick the `workflow.json` you want.
   You can also copy the file's contents and paste them straight onto the canvas.
3. Open each node that shows a warning and select or create the matching credential.
4. Replace every `[YOUR_…]` placeholder (see the workflow's own README for the full list).
5. Run it once with **Execute workflow** to test, then switch it to **Active** if it has a trigger.

### Credentials and placeholders

These exports contain **no secrets**. All credential references point to `YOUR_CREDENTIAL_ID`, and account-specific values are written as placeholders such as:

| Placeholder | Replace with |
|-------------|--------------|
| `[YOUR_GOOGLE_SHEET_ID]` | The ID in your sheet's URL: `docs.google.com/spreadsheets/d/<ID>/edit` |
| `[YOUR_BOOKING_LINK]` | Your Calendly, Cal.com or similar scheduling link |
| `[YOUR_NAME]`, `[YOUR_EMAIL]` | Your sign-off name and sender email |
| `[YOUR_CLICKUP_…_ID]` | IDs from your ClickUp workspace, space, folder, list and custom fields |
| `[YOUR_SLACK_CHANNEL_ID]` | Channel ID (right-click the channel → *View channel details*) |
| `[YOUR_PANDADOC_API_KEY]` | Your PandaDoc API key. Better: store it as an n8n *Header Auth* credential |
| `[YOUR_GOOGLE_SLIDES_TEMPLATE_ID]` | The ID of your proposal template deck |

> **Security note:** before you export your own changes back into this repo, check that no API keys, OAuth tokens, personal emails or private document IDs ended up in the JSON. n8n leaves credential secrets out of exports, but values typed directly into node fields (such as HTTP headers) are included.

---

## Customizing

- **AI models:** the OpenAI nodes default to `gpt-5` (and `gpt-4o` in one branch of workflow 02). Change the model in the node, or swap the node for another LLM provider.
- **Prompts:** each AI node's prompt is written for a specific niche (for example, an automation agency or dental clinics). Edit the system and user messages to fit your business.
- **Rate limits:** the scraping workflows use *Limit*, *Loop Over Items* and *Wait* nodes to stay within API quotas. Change the batch size and delay to suit your plan.

---

## Contributing

Issues and pull requests are welcome. When you add a workflow:

1. Create a new folder `workflows/NN-short-descriptive-name/`.
2. Add the sanitized `workflow.json` export and a `README.md` that follows the format of the existing ones.
3. Add a row to the table at the top of this file.

---

## Disclaimer

These workflows are provided as-is for learning and as starting templates. Review each one before running it against real customer data. Follow the terms of service of every platform you connect, and the laws on email outreach and data scraping where you operate (for example CAN-SPAM, GDPR and CASL).

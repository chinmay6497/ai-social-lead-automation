# AI-Powered Lead Generation & Multi-Platform Communication Automation

> An end-to-end automation system that unifies lead capture, AI-powered scoring, automated responses, and multi-channel communication (LinkedIn, Instagram, Twitter/X, Outlook, SMS) into a single real-time hub — eliminating manual follow-up and accelerating sales pipeline velocity.

---

## Problem Statement

Sales and marketing teams were spending 4–6 hours daily manually monitoring leads across multiple platforms, copy-pasting messages between tools, and sending follow-up emails one by one. High-value leads were going cold due to slow response times. There was no single view of incoming activity across channels.

---

## Solution Overview

Built a fully automated n8n workflow pipeline that:
- **Captures leads** from LinkedIn, Instagram, Twitter/X, and web forms via webhooks
- **Scores leads** using AI (Claude API) based on message content, profile signals, and engagement patterns
- **Routes and responds** automatically — high-score leads get instant personalised replies; low-score leads enter a nurture sequence
- **Unifies all communications** — Outlook emails, SMS alerts, and social DMs all flow into one consolidated dashboard
- **Schedules follow-ups** automatically based on lead score and response behaviour

---

## Architecture

![Automation Architecture](./architecture_diagram.png)

---

## Key Features

| Feature | Detail |
|---|---|
| **Lead Capture** | Webhook triggers from LinkedIn, Instagram, Twitter/X, web forms |
| **AI Lead Scoring** | Claude API classifies leads as Hot / Warm / Cold based on content + signals |
| **Auto-Reply** | Personalised responses sent within 60 seconds of lead submission |
| **Multi-Channel Unified Inbox** | Outlook + SMS + Social DMs aggregated in one view |
| **Smart Routing** | Hot leads → immediate human alert; Cold leads → automated nurture |
| **Meeting Scheduling** | Calendly webhook integration for automated booking confirmation |
| **Audit Trail** | All interactions logged to Google Sheets / Airtable for reporting |

---

## Tech Stack

| Layer | Tools |
|---|---|
| **Orchestration** | n8n (self-hosted) |
| **AI / LLM** | Claude API (Anthropic), Prompt Engineering |
| **Channels** | LinkedIn API, Instagram Graph API, Twitter/X API, Twilio SMS, Outlook API |
| **Storage & Logging** | Google Sheets, Airtable |
| **Scheduling** | Calendly Webhooks |
| **Notifications** | Outlook SMTP, Twilio, Slack Webhook |
| **Deployment** | Docker, VPS |

---

## Workflow Overview

```
[Lead Arrives via Webhook]
        ↓
[n8n Parses & Normalises Data]
        ↓
[Claude API — Lead Scoring & Intent Classification]
        ↓
    ┌───────────────────────────────┐
    │                               │
[HOT LEAD]                    [WARM / COLD]
    │                               │
[Instant AI Reply]           [Nurture Sequence]
[Human Alert (SMS + Email)]  [Scheduled Follow-up]
[Calendar Link Sent]         [Tagged in CRM]
    │                               │
    └──────────┬────────────────────┘
               ↓
    [Unified Communication Hub]
    [All channels → single dashboard]
               ↓
    [Google Sheets Audit Log]
```

---

## Results Achieved

- **~4 hours/day** of manual monitoring eliminated
- **60-second average** lead response time (down from 4–24 hours)
- **3x increase** in lead-to-meeting conversion rate
- **6 platforms** unified into a single communication view
- **Zero missed leads** from any connected channel

---

## Setup Instructions

### Prerequisites
- n8n instance (self-hosted via Docker or n8n Cloud)
- Claude API key (Anthropic)
- Social media API credentials (LinkedIn, Instagram, Twitter/X)
- Twilio account (SMS)
- Outlook / Microsoft 365 account

### Environment Variables

Copy `.env.example` to `.env` and fill in your credentials:

```bash
cp .env.example .env
```

```env
CLAUDE_API_KEY=your_claude_api_key
LINKEDIN_ACCESS_TOKEN=your_token
INSTAGRAM_ACCESS_TOKEN=your_token
TWITTER_BEARER_TOKEN=your_token
TWILIO_ACCOUNT_SID=your_sid
TWILIO_AUTH_TOKEN=your_token
TWILIO_PHONE_NUMBER=+1xxxxxxxxxx
OUTLOOK_CLIENT_ID=your_client_id
OUTLOOK_CLIENT_SECRET=your_secret
CALENDLY_WEBHOOK_SECRET=your_secret
```

### Import Workflow

1. Open your n8n instance
2. Go to **Workflows → Import**
3. Upload `workflow.json` from this repository
4. Configure credentials for each node
5. Activate the workflow

---

## Project Structure

```
ai-social-lead-automation/
├── workflow.json              # Main n8n workflow export
├── README.md                  # This file
├── architecture_diagram.png   # System architecture
├── .env.example               # Environment variables template
└── docs/
    └── setup_guide.md         # Detailed setup walkthrough
```

---

## Important Note on Data Privacy

This repository contains only workflow structure and configuration templates. **No real lead data, API keys, client information, or personally identifiable information is included.** All credentials must be supplied by the operator via environment variables.

---

## Author

**Chinmay Raval** — Senior AI Automation Engineer  
[LinkedIn](https://www.linkedin.com/in/chinmay-raval) · [Email](mailto:ravalchinmay6497@gmail.com)

---

## License

MIT License — feel free to adapt for your own automation needs.

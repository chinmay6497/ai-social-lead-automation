# Setup Guide — AI Lead Generation & Multi-Platform Communication Hub

> Complete walkthrough for deploying the n8n automation pipeline with Claude AI lead scoring across LinkedIn, Instagram, Twitter/X, Outlook, SMS, and Google Sheets.

---

## Prerequisites

Before you begin, ensure you have the following:

| Requirement | Notes |
|---|---|
| n8n instance | Self-hosted via Docker, or [n8n Cloud](https://n8n.io/cloud/) |
| Anthropic API key | [console.anthropic.com](https://console.anthropic.com) |
| LinkedIn Developer App | For webhook ingestion from LinkedIn |
| Instagram Business Account | Meta Graph API access required |
| Twitter/X Developer Account | Bearer token from [developer.twitter.com](https://developer.twitter.com) |
| Twilio Account | For SMS alerts to sales team |
| Microsoft 365 / Outlook | OAuth app registration in Azure AD |
| Google Cloud Project | For Google Sheets logging via Service Account |
| Slack Workspace | For real-time notifications (optional) |
| Docker + VPS | For self-hosted n8n deployment |

---

## Step 1 — Deploy n8n (Self-Hosted via Docker)

```bash
# Pull the n8n Docker image
docker pull n8nio/n8n

# Run n8n with persistent data volume
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  -e N8N_BASIC_AUTH_ACTIVE=true \
  -e N8N_BASIC_AUTH_USER=admin \
  -e N8N_BASIC_AUTH_PASSWORD=your_secure_password \
  -e WEBHOOK_URL=https://your-domain.com/ \
  n8nio/n8n
```

Once running, access n8n at: `http://localhost:5678`

> **Tip:** For production, use a reverse proxy (nginx) with SSL. Point a subdomain (e.g., `n8n.yourdomain.com`) to your VPS and add a free Let's Encrypt cert via Certbot.

---

## Step 2 — Configure Environment Variables

Copy the template and fill in your credentials:

```bash
cp .env.example .env
```

Open `.env` and populate each variable:

### Anthropic (Claude API)
```
CLAUDE_API_KEY=sk-ant-api03-...
```
Get your key from: [console.anthropic.com/settings/keys](https://console.anthropic.com/settings/keys)

### LinkedIn
```
LINKEDIN_ACCESS_TOKEN=AQX...
LINKEDIN_CLIENT_ID=86xyz...
LINKEDIN_CLIENT_SECRET=abc123...
```
Create a LinkedIn app at: [linkedin.com/developers/apps](https://www.linkedin.com/developers/apps)
- Enable: `w_member_social`, `r_basicprofile` scopes

### Instagram (Meta Graph API)
```
INSTAGRAM_ACCESS_TOKEN=EAAG...
INSTAGRAM_BUSINESS_ACCOUNT_ID=123456789
```
Required: Instagram Business Account linked to a Facebook Page.
Set up via: [developers.facebook.com](https://developers.facebook.com)

### Twitter / X
```
TWITTER_BEARER_TOKEN=AAAAAAAAA...
TWITTER_API_KEY=abc...
TWITTER_API_SECRET=xyz...
```
Create a project at: [developer.twitter.com/en/portal/dashboard](https://developer.twitter.com/en/portal/dashboard)

### Twilio (SMS)
```
TWILIO_ACCOUNT_SID=ACxxx...
TWILIO_AUTH_TOKEN=your_auth_token
TWILIO_PHONE_NUMBER=+15551234567
```
Get credentials from: [console.twilio.com](https://console.twilio.com)

### Microsoft Outlook / 365
```
OUTLOOK_CLIENT_ID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
OUTLOOK_CLIENT_SECRET=your_client_secret
OUTLOOK_TENANT_ID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```
Register an app at: [portal.azure.com](https://portal.azure.com) → Azure Active Directory → App registrations
- Required permission: `Mail.Send` (Application)

### Google Sheets (Audit Log)
```
GOOGLE_SHEETS_CREDENTIALS_JSON=path/to/service-account.json
GOOGLE_SHEET_ID=1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgVE2upms
```
1. Create a Service Account at [console.cloud.google.com](https://console.cloud.google.com)
2. Enable Google Sheets API
3. Download the JSON key file
4. Share your Google Sheet with the service account email

### Slack (Optional)
```
SLACK_WEBHOOK_URL=https://hooks.slack.com/services/T00/B00/xxx
```
Create an Incoming Webhook at: [api.slack.com/messaging/webhooks](https://api.slack.com/messaging/webhooks)

---

## Step 3 — Import the n8n Workflow

1. Open your n8n instance in the browser
2. Click **"Workflows"** in the left sidebar
3. Click **"Import from File"** (top-right)
4. Upload `workflow.json` from this repository
5. The workflow will load with all 17 nodes pre-configured

---

## Step 4 — Configure Credentials in n8n

After importing, configure each credential type in n8n:

Go to **Settings → Credentials → New Credential** for each:

| Credential Type | Used By |
|---|---|
| HTTP Header Auth (`x-api-key`) | Claude AI Lead Scoring node |
| Microsoft Outlook OAuth2 | HOT Reply + Nurture Email nodes |
| Twilio API | SMS Alert node |
| Google Sheets OAuth2 | Audit log nodes |
| HTTP Request (Generic) | Slack webhook node |

> **Important:** In the Claude AI node, set the Header Auth credential with:
> - Header Name: `x-api-key`  
> - Header Value: your `CLAUDE_API_KEY`
> - Also add a second header: `anthropic-version: 2023-06-01`

---

## Step 5 — Register Webhooks with Each Platform

Each webhook URL follows this pattern:
```
https://your-n8n-domain.com/webhook/<path>
```

| Platform | Webhook Path | Register At |
|---|---|---|
| LinkedIn | `/linkedin-lead` | LinkedIn Developer Portal → Webhooks |
| Instagram | `/instagram-lead` | Meta for Developers → Webhooks |
| Twitter/X | `/twitter-lead` | Twitter Developer Portal → Account Activity API |
| Web Form | `/webform-lead` | Add to your website's form `action` URL |

Test each webhook with a sample POST payload:

```bash
curl -X POST https://your-n8n-domain.com/webhook/webform-lead \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Jane Smith",
    "email": "jane@techstartup.com",
    "company": "TechStartup Inc",
    "title": "Head of Operations",
    "message": "We are looking for help automating our onboarding workflow. Budget is $5k/month."
  }'
```

Expected response:
```json
{
  "status": "received",
  "lead_id": "jane_smith_20220520143022",
  "message": "Lead received and scored successfully"
}
```

---

## Step 6 — Set Up Google Sheets Audit Log

Create a Google Sheet with two tabs:

**Tab 1: "Hot Leads"**

| Timestamp | Score | Confidence | Source | Name | Email | Company | Title | Message | AI Intent | AI Reasoning | Recommended Action | Profile URL |
|---|---|---|---|---|---|---|---|---|---|---|---|---|

**Tab 2: "Nurture Pipeline"**

| Timestamp | Score | Confidence | Source | Name | Email | Company | Title | Message | AI Intent | Nurture Sequence | Follow-up Delay (hrs) | CRM Tag | Profile URL |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

Copy the Sheet ID from the URL:
```
https://docs.google.com/spreadsheets/d/[THIS_IS_YOUR_SHEET_ID]/edit
```

---

## Step 7 — Activate and Test the Workflow

1. In n8n, open the imported workflow
2. Click **"Active"** toggle (top-right) to enable it
3. Send a test lead via the curl command above
4. Verify:
   - [ ] Slack notification received
   - [ ] Google Sheets row logged
   - [ ] Email sent (HOT leads) or nurture email queued (WARM/COLD)
   - [ ] SMS alert fired (HOT leads only)

---

## Troubleshooting

**Claude API returns empty response**
- Check that the `anthropic-version` header is set to `2023-06-01`
- Verify your API key has sufficient credits at console.anthropic.com

**Outlook email not sending**
- Confirm `Mail.Send` permission is granted and admin-consented in Azure AD
- Check that the OAuth2 token hasn't expired — re-authenticate the credential in n8n

**Google Sheets not logging**
- Ensure the Service Account has Editor access on the spreadsheet
- Verify the Sheet tab names exactly match `"Hot Leads"` and `"Nurture Pipeline"`

**Webhook not receiving leads**
- Confirm n8n is accessible from the public internet (check firewall/VPS port rules)
- Use [webhook.site](https://webhook.site) to test platform webhook delivery first

---

## Architecture Overview

```
[LinkedIn / Instagram / Twitter / Web Form]
              ↓ (Webhooks)
    [n8n — Merge & Normalise]
              ↓
    [Claude API — Score Lead]
              ↓
    HOT ──────────────── WARM / COLD
     │                       │
  Outlook Reply          Nurture Email
  Twilio SMS             Google Sheets Log
  Sheets Log
     │
  Slack Alert (all leads)
```

---

## Support

For questions or issues, open a GitHub Issue or reach out via:

- **LinkedIn:** [linkedin.com/in/chinmay-raval](https://www.linkedin.com/in/chinmay-raval)
- **Email:** ravalchinmay6497@gmail.com

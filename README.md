# 🚀 AI GTM Automation System

> An intelligent lead qualification engine built with **n8n** + **local AI (Ollama/gemma2:9b)** that automatically scores, tiers, and routes inbound leads — with zero AI API costs and full data privacy.

![n8n](https://img.shields.io/badge/n8n-workflow-orange?logo=n8n)
![Ollama](https://img.shields.io/badge/AI-Ollama%20gemma2:9b-blueviolet)
![Google Sheets](https://img.shields.io/badge/log-Google%20Sheets-green?logo=googlesheets)
![Gmail](https://img.shields.io/badge/alert-Gmail-red?logo=gmail)
![License](https://img.shields.io/badge/license-MIT-blue)

---

## 🎯 What It Does

When an inbound lead arrives via webhook, the AI agent:

1. **Enriches** the lead with a unique ID and timestamp
2. **Qualifies** using local LLM — scores 0–100, assigns HOT/WARM/COLD tier
3. **Drafts** a personalized outreach message ready to send
4. **Logs** everything to Google Sheets for the sales team
5. **Routes** by tier — HOT leads trigger an immediate Gmail alert to the AE
6. **Responds** with structured JSON in real-time

All in **under 15 seconds**, fully automated, 24/7. No AI API costs. Lead data never leaves your server.

---

## 🏗️ Architecture

```
  HTTP POST /webhook/gtm-lead
           │
           ▼
  ┌─────────────────┐
  │   Enrich Lead   │  ← Adds lead_id (LEAD-{timestamp}), received_at
  └────────┬────────┘
           │
           ▼
  ┌─────────────────┐
  │  GTM LLM Chain  │  ← gemma2:9b via Ollama (runs 100% locally 🔒)
  └────────┬────────┘
           │
           ▼
  ┌─────────────────┐
  │  Parse JSON     │  ← Extracts structured AI output
  └────────┬────────┘
           │
           ├──▶ 📊 Google Sheets (lead pipeline log)
           │
           ▼
  ┌─────────────────┐
  │  Route by Tier  │
  └──┬─────┬─────┬──┘
     │     │     │
     ▼     ▼     ▼
  🔥 HOT  🟡 WARM  🔵 COLD
  24h SLA  72h     168h
     │
     ▼
  📧 Gmail Alert → Account Executive
```

---

## 🧠 AI Output Schema

Each lead is analyzed and returns:

```json
{
  "lead_score": 90,
  "tier": "hot | warm | cold",
  "icp_fit": true,
  "recommended_action": "schedule_demo | send_case_study | add_to_nurture | disqualify",
  "reasoning": "Sarah is a VP at a 200-person company with urgent CI/CD pain.",
  "priority_follow_up": true,
  "suggested_message": "Hi Sarah, I understand you're facing challenges with your current CI/CD pipeline..."
}
```

---

## 🚀 Demo

### Input (HTTP POST)
```bash
curl -X POST http://localhost:5678/webhook/gtm-lead \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Sarah Chen",
    "email": "sarah.chen@scaleup.io",
    "company": "ScaleUp Inc",
    "role": "VP of Engineering",
    "company_size": "200",
    "source": "product_hunt",
    "message": "Our CI/CD pipeline takes 4 hours. Daily outages. Need an enterprise solution ASAP."
  }'
```

### Output
```json
{
  "lead_id": "LEAD-1748389200000",
  "received_at": "2026-05-27T10:00:00.000Z",
  "output": {
    "lead_score": 90,
    "tier": "hot",
    "icp_fit": true,
    "recommended_action": "schedule_demo",
    "reasoning": "Sarah is a VP at ScaleUp Inc., a company of 200+ employees with clear pain points in their CI/CD pipeline.",
    "priority_follow_up": true,
    "suggested_message": "Hi Sarah, I understand you're facing challenges with your current CI/CD pipeline. Our platform can help streamline deployments and reduce downtime. Would you be open to a quick demo?"
  },
  "sla_hours": 24,
  "assign_to": "account_executive",
  "follow_up_sequence": "hot_outreach",
  "tier_label": "HOT LEAD"
}
```

> 🔥 **HOT leads also trigger an immediate Gmail alert** to the Account Executive with lead context, score, and the AI-suggested opener — ready to copy and send.

---

## 📊 Lead Scoring Logic

| Tier     | Score  | Criteria                                                           | SLA      | Assigned To       |
|----------|--------|--------------------------------------------------------------------|----------|-------------------|
| 🔥 HOT   | 70–100 | Decision-maker (VP+), 50+ employees, urgent pain, clear timeline   | 24h      | Account Executive |
| 🟡 WARM  | 40–69  | Mid-level role OR smaller company OR no urgency                    | 72h      | SDR               |
| 🔵 COLD  | 0–39   | No decision authority, <50 employees, vague or exploratory         | 168h     | Marketing Automation |

---

## 🛠️ Tech Stack

| Layer         | Technology             | Notes                           |
|---------------|------------------------|---------------------------------|
| Orchestration | **n8n** (self-hosted)  | Visual, no-code workflow        |
| AI Engine     | **Ollama + gemma2:9b** | Runs locally — $0 AI costs     |
| Storage       | **Google Sheets**      | Live pipeline log, shareable    |
| Alerting      | **Gmail**              | Instant HOT lead alerts         |
| Trigger       | **Webhook**            | Integrates with any CRM or form |

---

## ⚡ Quick Start

### Prerequisites

- [n8n](https://docs.n8n.io/getting-started/installation/) (self-hosted)
- [Ollama](https://ollama.ai/) with `gemma2:9b` model
- Google account (for Sheets + Gmail)

### 1. Install Ollama model

```bash
ollama pull gemma2:9b
```

### 2. Import the workflow

In n8n: **Workflows → Import** → upload `workflow.json`

### 3. Configure credentials

| Node                      | Credential Type          |
|---------------------------|--------------------------|
| Ollama Chat Model         | Ollama API (localhost)   |
| Save Lead to Pipeline     | Google Sheets OAuth2     |
| Gmail - HOT Lead Alert    | Gmail OAuth2             |

### 4. Set up Google Sheet

Create a Google Sheet with a tab named **"Lead Pipeline"** and these headers:

```
Lead ID | Received At | Name | Email | Company | Role | Company Size | Source | Lead Score | Tier | ICP Fit | Recommended Action | Reasoning | Priority | Suggested Message
```

> 📎 A pre-formatted template is included: [`gtm-lead-pipeline.xlsx`](./gtm-lead-pipeline.xlsx)

### 5. Update the workflow

- Replace `YOUR_GOOGLE_SHEET_ID` in the Google Sheets node
- Replace `YOUR_EMAIL@gmail.com` in the Gmail node

### 6. Activate and test

```bash
# HOT lead
curl -X POST http://localhost:5678/webhook/gtm-lead \
  -H "Content-Type: application/json" \
  -d @examples/hot-lead.json

# WARM lead
curl -X POST http://localhost:5678/webhook/gtm-lead \
  -H "Content-Type: application/json" \
  -d @examples/warm-lead.json

# COLD lead
curl -X POST http://localhost:5678/webhook/gtm-lead \
  -H "Content-Type: application/json" \
  -d @examples/cold-lead.json
```

---

## 📁 Project Structure

```
ai-gtm-automation/
├── workflow.json              # n8n workflow (import this)
├── gtm-lead-pipeline.xlsx     # Google Sheets template
├── .env.example               # Environment configuration reference
├── examples/
│   ├── hot-lead.json          # VP of Engineering, 200 employees — score 90
│   ├── warm-lead.json         # Engineering Manager, 75 employees — score 58
│   └── cold-lead.json         # Freelance developer — score 18
└── docs/
    └── architecture.md        # Detailed architecture diagram
```

---

## 🔧 Customization

### Adjust ICP scoring criteria
Edit the system prompt in the **GTM LLM Chain** node. Add industry focus, tech stack preferences, or geography filters.

### Connect to your CRM
Replace the webhook trigger with a **HubSpot**, **Salesforce**, or **Pipedrive** node — same AI scoring applies. Or use a form like Typeform as the trigger.

### Route to Slack instead of Gmail
Replace the Gmail node with a Slack node pointing to `#sales-hot-leads`.

### Swap the AI model
```bash
ollama pull llama3.1:8b   # Better instruction following
ollama pull mistral:7b    # Faster responses
```

### Add a 5th tier: "Enterprise"
Score 90+ with 500+ employees → trigger Salesforce opportunity creation + calendar link.

---

## 💡 How This Was Built

This project is part of an AI automation portfolio demonstrating skills from the **Complete n8n Course**:

- **Section 4** — Webhook triggers and HTTP response nodes
- **Section 7** — LangChain LLM chains with local Ollama models
- **Section 9** — Google Sheets integration for live pipeline logging
- **Section 11** — Switch nodes for conditional routing
- **Section 13** — Gmail integration for real-time lead alerts

Key insight: a **local LLM** + **structured prompting** replaces expensive per-call AI APIs (GPT-4, Claude) for predictable classification tasks. At scale, this saves thousands per month while keeping all lead data private.

---

## 📄 License

MIT — feel free to use, modify, and extend.

---

*Built with ❤️ using n8n + Ollama | Part of the AI Automation Portfolio*

# Architecture Overview

## Flow Diagram

```
                    ┌─────────────────────────────────────────────────────────────┐
                    │            AI GTM AUTOMATION SYSTEM                          │
                    │                    (n8n Workflow)                            │
                    └─────────────────────────────────────────────────────────────┘

  Inbound Lead
  (HTTP POST)
       │
       ▼
┌─────────────┐    ┌─────────────┐    ┌──────────────────┐    ┌──────────────┐
│   Webhook   │───▶│ Enrich Lead │───▶│  GTM LLM Chain   │───▶│ Parse JSON   │
│  Trigger    │    │             │    │                  │    │  Output      │
│             │    │ + lead_id   │    │ gemma2:9b        │    │              │
│ POST /      │    │ + timestamp │    │ via Ollama       │    │ Extract &    │
│ gtm-lead    │    │ + source    │    │ (LOCAL AI 🔒)    │    │ validate     │
└─────────────┘    └─────────────┘    └──────────────────┘    └──────┬───────┘
                                                                      │
                                                              ┌───────▼────────┐
                                                              │  Save Lead to  │
                                                              │  Pipeline      │
                                                              │ (Google Sheets)│
                                                              └───────┬────────┘
                                                                      │
                                                              ┌───────▼────────┐
                                                              │  Route by Tier │
                                                              │  (AI Decision) │
                                                              └──┬──────┬──┬───┘
                                                                 │      │  │
                    ┌────────────────────────────────────────────┘      │  └──────────────────┐
                    │                                                    │                     │
                    ▼                                                    ▼                     ▼
        ┌───────────────────┐                              ┌────────────────┐   ┌─────────────────────┐
        │ 🔥 HOT            │                              │ 🟡 WARM        │   │ 🔵 COLD              │
        │ Immediate Outreach│                              │ Nurture        │   │ Drip Campaign        │
        │                   │                              │ Sequence       │   │                     │
        │ SLA: 24 hours     │                              │ SLA: 72 hours  │   │ SLA: 168 hours      │
        │ → Account Exec    │                              │ → SDR          │   │ → Marketing Auto    │
        └────────┬──────────┘                              └───────┬────────┘   └─────────┬───────────┘
                 │                                                 │                       │
                 ▼                                                 │                       │
        ┌─────────────────┐                                        │                       │
        │ 📧 Gmail Alert  │                                        │                       │
        │ HOT Lead Alert  │                                        │                       │
        │ Email sent to   │                                        │                       │
        │ sales lead      │                                        │                       │
        └────────┬────────┘                                        │                       │
                 │                                                 │                       │
                 └─────────────────────┬───────────────────────────┘                       │
                                       │                                                   │
                                       └───────────────────────┬───────────────────────────┘
                                                               │
                                                               ▼
                                                    ┌─────────────────────┐
                                                    │  Return Lead Result │
                                                    │       (JSON)        │
                                                    │                     │
                                                    │  HTTP 200 Response  │
                                                    └─────────────────────┘
```

## AI Output Schema

```json
{
  "lead_score": 90,
  "tier": "hot | warm | cold",
  "icp_fit": true,
  "recommended_action": "schedule_demo | send_case_study | add_to_nurture | disqualify",
  "reasoning": "1-2 sentence explanation of the score",
  "priority_follow_up": true,
  "suggested_message": "Personalized 2-3 sentence outreach ready to send"
}
```

## Lead Scoring Rules

| Tier | Score   | Criteria                                                           | SLA      | Assigned To          |
|------|---------|---------------------------------------------------------------------|----------|----------------------|
| 🔥 HOT  | 70–100 | Decision-maker (VP+), 50+ employees, clear pain, urgent timeline   | 24 hours | Account Executive    |
| 🟡 WARM | 40–69  | Mid-level role OR smaller company OR no clear urgency              | 72 hours | SDR                  |
| 🔵 COLD | 0–39   | No decision-making authority, <50 employees, vague interest        | 168 hours| Marketing Automation |

## ICP Definition

Ideal Customer Profile factors considered by the AI:

- **Company size**: 50+ employees strongly preferred
- **Role**: VP, Director, C-level = high weight; Manager = medium; IC = low
- **Pain intensity**: Active production pain > exploratory > curious
- **Timeline**: "ASAP" / "outages" / "losing revenue" = urgent flag
- **Source**: Demo request > product_hunt > webinar > blog

## Tech Stack

| Component      | Technology              | Why                              |
|----------------|-------------------------|----------------------------------|
| Orchestration  | n8n (self-hosted)       | Visual workflow, easy to demo    |
| AI Model       | gemma2:9b via Ollama    | Free, local, no API costs        |
| Logging        | Google Sheets           | Sales team can view live         |
| Alerting       | Gmail                   | Universal, no Slack setup needed |
| Trigger        | Webhook (HTTP POST)     | Integrates with any CRM/form     |

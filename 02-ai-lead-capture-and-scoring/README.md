# AI Lead Capture & Scoring

**Demo company:** Greenline Renovations, Mississauga (fictional)

Small businesses lose jobs because good leads sit in an inbox while the owner is busy. This workflow scores every quote request with AI the moment it arrives and alerts the owner only when it's worth calling right away.

## How it works

```mermaid
flowchart LR
    A[Customer submits<br/>quote form] --> B[AI scores lead 1-10<br/>+ one-line reason]
    B --> C[Combine lead<br/>and score]
    C --> D[Save to<br/>leads table]
    C --> E{Score 7+?}
    E -- yes --> F[Email owner:<br/>Hot lead]
    C --> G[Thank-you email<br/>to customer]
```

1. **Quote request form** — name, email, phone, project type, budget, timeline and project details.
2. **AI lead scoring** — an OpenAI model rates the lead from 1 to 10 against the business's ideal job (budget, timeline, how clearly the job is described) and returns a 3-second reason plus a short summary. A **structured output parser** guarantees clean JSON.
3. **Save lead to table** — every lead is stored with its score and status (`Hot` or `New`). Easy to swap for Google Sheets or a CRM.
4. **Hot lead?** — scores of 7 or more trigger an instant email to the owner with everything needed to call back.
5. **Thank-you email** — every customer gets a friendly confirmation and is invited to reply with photos.

## Setup

1. Import `workflow.json` into n8n.
2. Connect **OpenAI** and **Gmail** credentials.
3. Create a data table (or switch the node to Google Sheets) and set it in **Save lead to table** (`YOUR_DATA_TABLE_ID`).
4. Change `you@example.com` in **Alert owner** to the owner's email.
5. Edit the scoring prompt to describe your own ideal customer.

## Skills shown

AI lead qualification · prompt design · structured AI output · n8n Forms · Data Tables · Gmail automation · parallel branches

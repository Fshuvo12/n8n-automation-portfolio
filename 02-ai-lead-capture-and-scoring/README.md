# AI Lead Capture and Scoring

Demo company: Greenline Renovations, Mississauga (made up)

Small businesses lose jobs when good leads sit in an inbox while the owner is busy. This workflow scores every quote request with AI as soon as it comes in, and only pings the owner when a lead looks worth calling right away.

## How it works

```mermaid
flowchart LR
    A[Customer submits<br/>quote form] --> B[AI scores lead 1-10<br/>with a reason]
    B --> C[Combine lead<br/>and score]
    C --> D[Save to<br/>leads table]
    C --> E{Score 7 or more?}
    E -- yes --> F[Email the owner]
    C --> G[Thank you email<br/>to customer]
```

1. The customer fills in a quote form with their name, email, phone, project type, budget, timeline and details.
2. An OpenAI model scores the lead from 1 to 10 based on the budget, the timeline and how clear the job is. It also writes a one line reason and a short summary. A structured output parser keeps the result as clean JSON.
3. Every lead is saved to a table with its score and a status of Hot or New. You can swap this for Google Sheets or a CRM.
4. If the score is 7 or more, the owner gets an email straight away with everything needed to call back.
5. Every customer gets a thank you email asking them to reply with photos of the space.

## Setup

1. Import `workflow.json` into n8n.
2. Connect your OpenAI and Gmail credentials.
3. Create a data table (or switch the node to Google Sheets) and select it in "Save lead to table" in place of `YOUR_DATA_TABLE_ID`.
4. Change `you@example.com` in "Alert owner" to the owner's email.
5. Edit the scoring prompt so it describes your own ideal customer.

## Built with

n8n, OpenAI, structured output parser, n8n Forms, Data Tables, Gmail

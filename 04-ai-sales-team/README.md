# AI Sales Team (multi-agent system)

**Demo company:** AccountingAI, an accounting software vendor (fictional)

A team of AI agents that works like a small sales department. Drop a PDF describing your ideal customer into a Google Drive folder, and the "manager" agent coordinates specialist sub-agents to find prospects, load them into the CRM and prepare outreach — then sends you a phone notification with the result.

## How it works

```mermaid
flowchart TB
    D[ICP PDF dropped in<br/>Google Drive folder] --> X[Extract text]
    X --> BDM[Business Development<br/>Manager agent]
    BDM -->|1. find leads| P[Prospecting sub-agent<br/>Firecrawl + Hunter via MCP]
    BDM -->|2. save each lead| R[RevOps sub-agent<br/>Pipedrive org, person, lead]
    BDM -->|3. draft outreach| S[SDR sub-agent<br/>Gmail drafts for every contact]
    BDM --> N{Success?}
    N -->|yes / no| PO[Pushover notification]

    W[Webhook: prospect picks a time] --> DB[Demo Booking sub-agent<br/>checks and books Google Calendar]
    C[Chat: prospect name] --> DR[Deal Recording sub-agent<br/>finds person, creates Pipedrive deal]
    MCP[Prospecting MCP Server] --> P
```

## Workflows in this folder

| File | Role |
|------|------|
| `01-business-development-manager.json` | **Orchestrator.** Watches a Drive folder for an ICP (ideal customer profile) PDF, extracts the text and runs the three sub-agents in order. Returns a structured success/summary and sends a Pushover alert. |
| `02-prospecting-subagent.json` | Searches the web and scrapes sites with **Firecrawl MCP**, predicts email addresses with **Hunter MCP**, and returns 5 qualified prospects with a reason for each. |
| `03-revops-subagent.json` | Turns a free-text lead description into structured data and creates the **organization, person and lead** in Pipedrive. |
| `04-sdr-subagent.json` | Reads every person in Pipedrive and writes a personalised HTML outreach email for each one as a **Gmail draft** (nothing is sent automatically). |
| `05-demo-booking-subagent.json` | Webhook endpoint: when a prospect asks for a demo at a time, the agent checks **Google Calendar** availability, books the slot and replies with the result. |
| `06-deal-recording-subagent.json` | Looks a contact up in Pipedrive (handling duplicates) and creates a **deal** for them. |
| `07-prospecting-mcp-server.json` | Exposes the prospecting sub-agent as an **MCP server**, so other AI tools (e.g. Claude or another agent) can call it. |

## Setup

1. Import all seven files into n8n.
2. Connect credentials: **OpenAI**, **Google Drive**, **Pipedrive**, **Gmail**, **Google Calendar**, **Pushover**, and a **Bearer token for Hunter**.
3. In the manager workflow, set your Drive folder (`YOUR_GOOGLE_DRIVE_FOLDER_ID`) and re-select the three sub-workflows in the **Call '…'** tool nodes (workflow IDs change on import). Do the same in the MCP server workflow.
4. Replace `YOUR_PUSHOVER_USER_KEY` in the Pushover nodes.
5. Activate the sub-agents first, then the manager. Drop a test ICP PDF into the folder.

## Design notes

- Each agent has **one job** and a **structured output**, which keeps the orchestration reliable.
- The SDR creates **drafts, not sent emails**, so a human reviews every message before it goes out.
- Sub-agents are separate workflows, so each can be tested, reused or exposed via MCP on its own.

## Skills shown

Multi-agent orchestration · AI tool calling · MCP client & server · web scraping (Firecrawl) · email finding (Hunter) · Pipedrive CRM · Gmail · Google Calendar · Google Drive · PDF extraction · webhooks · push notifications

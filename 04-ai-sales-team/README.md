# AI Sales Team (multi-agent)

Demo company: AccountingAI, an accounting software company (made up)

A set of AI agents that work like a small sales team. You drop a PDF describing your ideal customer into a Google Drive folder. A manager agent then gets other agents to find prospects, add them to the CRM and write outreach emails, and you get a phone notification when it's done.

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

| File | What it does |
|------|--------------|
| `01-business-development-manager.json` | The manager. It watches a Drive folder for an ICP (ideal customer profile) PDF, reads the text and runs the three sub-agents in order. When it's finished it sends a Pushover alert saying whether it worked. |
| `02-prospecting-subagent.json` | Searches the web and scrapes sites with Firecrawl (via MCP), guesses email addresses with Hunter (via MCP), and returns 5 prospects with a reason for each. |
| `03-revops-subagent.json` | Turns a plain text lead description into structured data and creates the organization, person and lead in Pipedrive. |
| `04-sdr-subagent.json` | Goes through every person in Pipedrive and writes a personal HTML email for each one as a Gmail draft. Nothing is sent automatically. |
| `05-demo-booking-subagent.json` | A webhook. When a prospect asks for a demo at a certain time, the agent checks Google Calendar, books the slot and replies with the result. |
| `06-deal-recording-subagent.json` | Looks up a contact in Pipedrive (and picks one if there are duplicates), then creates a deal for them. |
| `07-prospecting-mcp-server.json` | Makes the prospecting sub-agent available as an MCP server, so other AI tools can use it. |

## Setup

1. Import all seven files into n8n.
2. Connect your credentials: OpenAI, Google Drive, Pipedrive, Gmail, Google Calendar, Pushover, and a Bearer token for Hunter.
3. In the manager workflow, set your Drive folder in place of `YOUR_GOOGLE_DRIVE_FOLDER_ID`. Then re-select the three sub-workflows in the "Call ..." tool nodes, because workflow IDs change when you import. Do the same in the MCP server workflow.
4. Replace `YOUR_PUSHOVER_USER_KEY` in the Pushover nodes.
5. Turn on the sub-agents first, then the manager. Drop a test ICP PDF into the folder.

## Notes

Each agent has one job and returns structured output, which makes the whole thing more reliable.

The SDR agent only creates drafts, so a person checks every email before it goes out.

The sub-agents are separate workflows, so you can test, reuse or share each one on its own.

## Built with

n8n, AI agents, MCP, Firecrawl, Hunter, Pipedrive, Gmail, Google Calendar, Google Drive, Pushover

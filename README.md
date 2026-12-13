# n8n Automation Portfolio — Ferdaus Shuvo

Practical business automations built with **n8n**, **AI agents** and the tools small businesses already use: Microsoft 365, Gmail, Google Drive, Google Calendar, Pipedrive CRM and more.

I'm an IT Support Analyst in Toronto. My day job is networks, firewalls, Microsoft 365 and ERP administration; these projects show how I turn those everyday IT and business processes into automations that save time and stop things from falling through the cracks.

> Every workflow here is a working n8n export. Company names are fictional demos, and all personal emails, API keys and account IDs have been removed — you plug in your own credentials after importing.

---

## Projects

| # | Project | What it does | Built with |
|---|---------|--------------|------------|
| 01 | [Microsoft 365 New Hire Onboarding](01-m365-new-hire-onboarding/) | HR fills in one form; the new user is created in Entra ID, added to their department group, licensed, the manager is emailed the sign-in details and IT gets a Teams post. | Entra ID, Microsoft Graph, Outlook, Teams, JavaScript |
| 02 | [AI Lead Capture & Scoring](02-ai-lead-capture-and-scoring/) | Quote-request form → AI scores each lead 1–10 with a reason → saved to a table → owner is alerted instantly on hot leads → every customer gets a thank-you email. | OpenAI, structured output, n8n Data Tables, Gmail |
| 03 | [Website FAQ Chatbot](03-website-faq-chatbot/) | A chat widget for a business website that answers only from the company's own FAQ, remembers the conversation, and hands off to staff by email when it can't help. | AI Agent, OpenAI, chat memory, Gmail tool, web embed |
| 04 | [AI Sales Team (multi-agent)](04-ai-sales-team/) | A manager agent reads an ideal-customer profile from Google Drive and directs sub-agents that find prospects, load them into Pipedrive, draft personalised outreach emails, book demos and record deals. | Multi-agent orchestration, MCP (Firecrawl, Hunter), Pipedrive, Gmail, Google Calendar, Pushover |

---

## What I can build for you

- **IT & Microsoft 365 automation** — user onboarding/offboarding, licence management, Teams/Outlook alerts
- **Lead capture and CRM automation** — forms, AI lead scoring, Pipedrive / Google Sheets, instant notifications
- **AI chatbots and agents** — website FAQ bots, internal help-desk assistants, multi-step AI agents with tools
- **Document and file workflows** — watch a Google Drive folder, extract text from PDFs, route the results

## How to use these workflows

1. In n8n, open **Workflows → Import from File** (or paste the JSON onto the canvas).
2. Open each node marked with a warning and connect your own credentials (OpenAI, Gmail, Microsoft, Pipedrive, etc.).
3. Replace the placeholders such as `you@example.com`, `YOUR_PUSHOVER_USER_KEY`, `YOUR_GOOGLE_DRIVE_FOLDER_ID` and `YOUR_DATA_TABLE_ID`.
4. Test with sample data, then activate.

Each project folder has its own README with a diagram, setup steps and notes.

## Contact

- Website: [securingitsecurity.com](https://securingitsecurity.com)
- GitHub: [@Fshuvo12](https://github.com/Fshuvo12)

Want something similar for your business? Get in touch — I'm happy to adapt any of these to your tools and processes.

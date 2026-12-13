# n8n Automation Portfolio

Hi, I'm Ferdaus Shuvo, an IT Support Analyst in Toronto. At work I look after networks, firewalls, Microsoft 365 and an Epicor ERP system. I also build automations in n8n, and this repo has some of them.

These are practice projects. The company names are made up, and I removed my own emails, API keys and account IDs before uploading. To try one, import the JSON file into n8n and connect your own accounts.

## Projects

| # | Project | What it does | Tools |
|---|---------|--------------|-------|
| 01 | [Microsoft 365 New Hire Onboarding](01-m365-new-hire-onboarding/) | HR fills in one form. n8n creates the user in Entra ID, adds them to their department group, assigns a licence, emails the manager the sign-in details and posts a note in Teams. | Entra ID, Microsoft Graph, Outlook, Teams, JavaScript |
| 02 | [AI Lead Capture and Scoring](02-ai-lead-capture-and-scoring/) | A quote request form where AI scores each lead from 1 to 10 and gives a short reason. Every lead is saved, the owner gets an email about hot leads, and the customer gets a thank you email. | OpenAI, n8n Data Tables, Gmail |
| 03 | [Website FAQ Chatbot](03-website-faq-chatbot/) | A chat box for a small business website. It answers from the business's own FAQ, remembers the conversation, and emails the staff when it can't help. | AI Agent, OpenAI, chat memory, Gmail |
| 04 | [AI Sales Team](04-ai-sales-team/) | A manager agent reads a customer profile from Google Drive and hands the work to other agents. They find prospects, add them to Pipedrive, write draft emails, book demos and record deals. | AI agents, MCP (Firecrawl, Hunter), Pipedrive, Gmail, Google Calendar, Pushover |

## How to import a workflow

1. In n8n, go to Workflows and choose Import from File.
2. Open any node that shows a warning and connect your own credentials.
3. Replace placeholders like `you@example.com`, `YOUR_PUSHOVER_USER_KEY`, `YOUR_GOOGLE_DRIVE_FOLDER_ID` and `YOUR_DATA_TABLE_ID`.
4. Test with sample data before you turn it on.

Each folder has its own README with a diagram and setup notes.

## Contact

- Website: [securingitsecurity.com](https://securingitsecurity.com)
- GitHub: [@Fshuvo12](https://github.com/Fshuvo12)

If you need something like this for your business, feel free to reach out.

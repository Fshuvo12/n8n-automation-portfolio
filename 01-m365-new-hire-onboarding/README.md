# Microsoft 365 New Hire Onboarding

Demo company: Harbourline Logistics (made up)

Setting up a new employee usually means clicking through the Microsoft 365 admin center, Entra ID and licensing, then sending a few emails. It's easy to miss a step. This workflow does all of it from one HR form.

## How it works

```mermaid
flowchart LR
    A[HR fills in<br/>New hire form] --> B[Build username<br/>and temp password]
    B --> C[Create user<br/>in Entra ID]
    C --> D[Add to<br/>department group]
    D --> E[Assign M365<br/>license]
    E --> F[Email the manager<br/>sign-in details]
    F --> G[Post summary in<br/>IT Teams channel]
```

1. HR enters the name, job title, department, manager's email and start date in the form.
2. A Code node builds a `first.last@domain` username (it strips accents and symbols) and a temporary password that's easy to read out.
3. The user is created in Entra ID with their job title, department and company. Usage location is set to `CA`, and they have to change the password the first time they sign in.
4. They're added to the Entra group for their department, so they get the right Teams and shared files.
5. A Microsoft 365 licence is assigned through the Microsoft Graph `assignLicense` call.
6. The manager gets an email with the sign-in link, username and temporary password to hand over on day one.
7. A summary is posted in the IT channel in Teams so there's a record.

## Setup

1. Import `workflow.json` into n8n.
2. Connect your Microsoft Entra ID, Outlook and Teams credentials. The licence step uses the Entra credential.
3. In the "Build username and password" Code node, fill in:
   - `DOMAIN`: your tenant domain
   - `GROUPS`: the Entra group Object ID for each department
   - `LICENSE_SKU_ID`: you can get it from Graph Explorer with `GET /subscribedSkus`
4. In "Post in IT channel", pick your team and channel.
5. Test it on a Microsoft 365 developer or trial tenant first.

## Built with

n8n, Microsoft Entra ID, Microsoft Graph API, Outlook, Teams, JavaScript

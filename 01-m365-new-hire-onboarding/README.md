# Microsoft 365 New Hire Onboarding

**Demo company:** Harbourline Logistics (fictional)

Setting up a new employee usually means an IT person clicking through the Microsoft 365 admin center, Entra ID, licensing and a few emails — and something always gets missed. This workflow does the whole job from a single HR form.

## How it works

```mermaid
flowchart LR
    A[HR fills in<br/>New hire form] --> B[Build username<br/>& temp password]
    B --> C[Create user<br/>in Entra ID]
    C --> D[Add to<br/>department group]
    D --> E[Assign M365<br/>license]
    E --> F[Email the manager<br/>sign-in details]
    F --> G[Post summary in<br/>IT Teams channel]
```

1. **New hire form** — HR enters name, job title, department, manager's email and start date.
2. **Build username and password** (JavaScript) — creates a clean `first.last@domain` username (accents and symbols stripped) and an easy-to-read temporary password.
3. **Create user in Entra ID** — account enabled, job title, department and company set, usage location `CA`, and the user **must change the password at first sign-in**.
4. **Add to department group** — picks the right Entra group for the department, so the user gets the correct Teams and shared files.
5. **Assign M365 license** — calls Microsoft Graph `assignLicense`.
6. **Email the manager** — sign-in link, username and temporary password to hand over on day one.
7. **Post in IT channel** — a summary in Microsoft Teams so IT has a record.

## Setup

1. Import `workflow.json` into n8n.
2. Connect **Microsoft Entra ID**, **Outlook** and **Teams** credentials (the license step reuses the Entra credential).
3. In the **Build username and password** Code node, fill in:
   - `DOMAIN` — your tenant domain
   - `GROUPS` — the Entra group Object ID for each department
   - `LICENSE_SKU_ID` — from Graph Explorer `GET /subscribedSkus`
4. In **Post in IT channel**, pick your team and channel.
5. Test with a Microsoft 365 developer or trial tenant first.

## Skills shown

Microsoft Entra ID · Microsoft Graph API · Outlook · Teams · n8n Form trigger · JavaScript Code node · IT onboarding process design

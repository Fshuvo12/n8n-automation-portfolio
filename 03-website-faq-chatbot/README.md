# Website FAQ Chatbot

**Demo company:** Bramble Lane Pet Grooming, Oakville (fictional)

A chat assistant for a small business website. It answers customers' questions about hours, prices, booking and policies — using **only** the business's own information — and passes anything it can't handle to a real person.

## How it works

```mermaid
flowchart LR
    V[Website visitor] --> A[Website Chat<br/>trigger]
    A --> B[Shop Assistant<br/>AI Agent]
    M[OpenAI model] -.-> B
    MEM[Conversation memory<br/>last 10 messages] -.-> B
    B -. when it can't answer .-> H[Hand off to staff<br/>Gmail tool]
```

- **Grounded answers** — the system prompt contains the shop's FAQ and tells the agent not to guess prices, times or policies.
- **Front-desk tone** — short, friendly replies; quotes prices with "taxes extra"; never gives vet or medical advice.
- **Memory** — remembers the last 10 messages, so visitors don't repeat themselves.
- **Human handoff** — if the question isn't covered, the visitor is upset, or they ask for a person, the bot collects a name and phone/email and emails the staff a short summary.

## Setup

1. Import `workflow.json` into n8n.
2. Connect **OpenAI** and **Gmail** credentials.
3. Change `you@example.com` in **Hand off to staff** to the shop's email.
4. Replace the shop information in the agent's system message with your business's FAQ.
5. Activate the workflow, copy the **Chat URL** from the Website Chat node and paste it into [`embed-snippet.html`](embed-snippet.html). Add that snippet to your website.

## Skills shown

AI Agent design · prompt grounding / guardrails · chat memory · AI tool calling · website chat embed

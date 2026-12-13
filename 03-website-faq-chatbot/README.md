# Website FAQ Chatbot

Demo company: Bramble Lane Pet Grooming, Oakville (made up)

A chat box for a small business website. It answers questions about hours, prices, booking and policies using only the business's own information, and passes anything else to a real person.

## How it works

```mermaid
flowchart LR
    V[Website visitor] --> A[Website Chat<br/>trigger]
    A --> B[Shop Assistant<br/>AI Agent]
    M[OpenAI model] -.-> B
    MEM[Conversation memory<br/>last 10 messages] -.-> B
    B -. when it can't answer .-> H[Hand off to staff<br/>Gmail tool]
```

The shop's FAQ is in the agent's system prompt, and the agent is told not to guess prices, times or policies that aren't written there. Replies are short and friendly, prices are quoted with "taxes extra", and it never gives vet advice.

It remembers the last 10 messages, so visitors don't have to repeat themselves.

If a question isn't covered, the visitor is upset, or they ask for a person, the bot asks for their name and a phone number or email. Then it emails the staff a short summary so someone can call back.

## Setup

1. Import `workflow.json` into n8n.
2. Connect your OpenAI and Gmail credentials.
3. Change `you@example.com` in "Hand off to staff" to the shop's email.
4. Replace the shop information in the agent's system message with your own FAQ.
5. Turn the workflow on, copy the Chat URL from the Website Chat node and paste it into [`embed-snippet.html`](embed-snippet.html). Then add that snippet to your website.

## Built with

n8n AI Agent, OpenAI, chat memory, Gmail tool, n8n chat widget

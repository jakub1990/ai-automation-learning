# Project 2

### IT Support Ticket Triage & Classification (n8n Workflow)

An automated IT helpdesk intake and triage workflow built in **n8n**. It captures employee support requests via a web form, classifies them using **OpenAI (`gpt-4.1-mini`)**, validates the structured JSON output with custom JavaScript guardrails, logs verified tickets to **Google Sheets**, and dispatches real-time **Discord** alerts for urgent issues or low-confidence predictions requiring human review.

---

### Workflow Architecture

```text
[n8n Form Submission]
        │
        ▼
[OpenAI GPT-4.1-mini: Classify & Score]
        │
        ▼
[Code Node: Validate JSON & Confidence]
        │
        ▼
  <Needs Review?> ── Yes ──► [Discord: Human Review Alert]
        │
       No
        │
        ▼
[Google Sheets: Append Ticket Row]
        │
        ▼
   <Urgency 3?> ── Yes ──► [Discord: Urgent Ticket Alert]
```

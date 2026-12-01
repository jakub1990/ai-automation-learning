# n8n AI & Automation Workflows

A collection of **n8n** workflows demonstrating LLM classification with guardrails, automated evaluation on a 20-case test suite, Retrieval-Augmented Generation (RAG) over GDPR documentation using Qdrant, and error alerting via Discord.

## Repository Workflows

- `project-1.json` — IT Support Ticket Triage & Classification
- `project-2.json` — IT Ticket Classifier Evaluation Suite (20 test cases)
- `project-3-rag-data.json` — GDPR Knowledge Base Ingestion (Qdrant)
- `project-3-rag-chat.json` — GDPR Question-Answering Chat (RAG)
- `error-alarm.json` — Global Error Handler (Discord alerts)

---

## Project 1 — IT Support Ticket Triage & Classification (`project-1.json`)

An automated IT helpdesk intake and triage workflow in **n8n**. It receives tickets from a web form, classifies them using **OpenAI (`gpt-4.1-mini`)** with structured JSON output, validates responses with JavaScript guardrails, logs verified tickets to **Google Sheets**, and sends **Discord** alerts for low-confidence/invalid outputs or high-urgency issues.

### Architecture

```text
[On form submission]
        │
        ▼
[AI: Classify (gpt-4.1-mini)]
        │
        ▼
[Validate AI Response (Code)]
        │
        ▼
  <Needs Review?> ── Yes ──► [Discord: Needs Review]
        │
       No
        │
        ▼
[Save to Sheet (Google Sheets)]
        │
        ▼
   <Urgent?> ── Yes ──► [Discord: Urgent]

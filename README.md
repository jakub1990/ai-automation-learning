# Project 1 — IT Support Ticket Triage & Classification (`project-1.json`)

An automated IT helpdesk intake and triage workflow built in **n8n**. It captures employee support requests via a web form, classifies them using **OpenAI (`gpt-4.1-mini`)**, validates the structured JSON output with custom JavaScript guardrails, logs verified tickets to **Google Sheets**, and dispatches real-time **Discord** alerts for urgent issues or low-confidence predictions requiring human review.

---

## Workflow Architecture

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

# Project 2 — IT Ticket Classifier Evaluation Suite (`project-2.json`)

An automated evaluation and regression-testing workflow in **n8n** that benchmarks the IT support ticket classifier (`gpt-4.1-mini`) against a fixed dataset of **20 test cases** with expected categories and urgency levels.

## Workflow Architecture

```text
[Manual Trigger]
       │
       ▼
[Code: 20-Case Test Suite]
       │
       ▼
[OpenAI GPT-4.1-mini: Classify Each Case]
       │
       ▼
[Code: Score Accuracy & Log Mismat
```


# Project 3 — GDPR RAG Knowledge Base & Question-Answering Chat (`projekt-3-rag-data.json` & `projekt-3-rag-chat.json`)

A two-workflow **Retrieval-Augmented Generation (RAG)** setup in **n8n** backed by **OpenAI** embeddings/chat models and a **Qdrant** vector store (`gdpr` collection) for answering questions grounded in GDPR documentation.

## Workflow 1: Knowledge Base Ingestion (`projekt-3-rag-data.json`)

```text
[Form Trigger: Upload Document]
             │
             ▼
 [Qdrant Vector Store: Insert] ◄── [Embeddings OpenAI]
             ▲
             │
   [Default Data Loader] ◄── [Recursive Character Text Splitter (overlap: 150)]
```

## Workflow 2: GDPR QA Chat (projekt-3-rag-chat.json))
```text
[Chat Trigger]
       │
       ▼
[Question and Answer Chain] ◄── [OpenAI Chat Model: gpt-5-mini]
       ▲
       │
[Vector Store Retriever (topK: 8)] ◄── [Qdrant Vector Store: gdpr] ◄── [Embeddings OpenAI]
```











ches]

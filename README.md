# n8n AI & Automation Workflows

A curated collection of **n8n** workflows demonstrating LLM-powered ticket triage with validation guardrails, automated regression testing on a 20-case evaluation suite, Retrieval-Augmented Generation (RAG) over GDPR documentation using Qdrant, and global error alerting via Discord.

## Workflows Overview

- `project-1.json` — IT Support Ticket Triage & Classification
- `project-2.json` — IT Ticket Classifier Evaluation Suite (20 test cases)
- `project-3-rag-data.json` — GDPR Knowledge Base Ingestion (Qdrant)
- `project-3-rag-chat.json` — GDPR Question-Answering Chat (RAG)
- `error-alarm.json` — Global Error Handler (Discord alerts)

---

## Project 1 — IT Support Ticket Triage & Classification (`project-1.json`)

An automated IT helpdesk intake and triage workflow in **n8n**. It captures employee support requests via a web form, classifies them using **OpenAI (`gpt-4.1-mini`)** with structured JSON output, validates responses with custom JavaScript guardrails, logs verified tickets to **Google Sheets**, and dispatches real-time **Discord** alerts for low-confidence/invalid outputs or urgent issues.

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
```

### How It Works

1. **Form Trigger (`On form submission`)** — Exposes an **IT Support Request** web form collecting `Name:`, `Email:`, and `Issue description:`.
2. **AI Classification (`AI: Classify`)** — Sends the issue description to **GPT-4.1-mini** in `json_object` mode to return `category` (`access`, `hardware`, `software`, `other`), `urgency` (`1`–`3`), a one-sentence English `summary`, and a `0`–`100` `confidence` score.
3. **Validation & Guardrails (`Validate AI Response`)** — Parses the JSON response and flags tickets (`needsReview = true`) if the JSON is malformed, `category` or `urgency` is invalid, `summary` or numeric `confidence` is missing, or `confidence < 60`.
4. **Routing & Logging** — Sends tickets requiring review to **Discord** (`Discord: Needs Review`) with failure reasons; appends valid tickets to **Google Sheets** (`Save to Sheet`).
5. **Urgent Escalation (`Urgent?`)** — Dispatches an immediate notification to **Discord** (`Discord: Urgent`) whenever `urgency === 3`.

### Setup

1. Import `project-1.json` into **n8n**.
2. Connect **OpenAI API** and **Google Sheets OAuth2** credentials, and set `YOUR_GOOGLE_SHEET_ID` in `Save to Sheet` (columns: `date`, `name`, `email`, `category`, `urgency`, `summary`, `confidence`).
3. Replace `DISCORD_WEBHOOK_URL` in `Discord: Needs Review` and `Discord: Urgent` with your incoming webhook URLs.

---

## Project 2 — IT Ticket Classifier Evaluation Suite (`project-2.json`)

An automated evaluation and regression-testing workflow in **n8n** that benchmarks the IT support ticket classifier (`gpt-4.1-mini`) against a fixed dataset of **20 labeled test tickets** to measure category and urgency accuracy and surface mismatches.

### Architecture

```text
[When clicking ‘Execute workflow’]
               │
               ▼
        [Test Suite (Code)]
               │
               ▼
   [AI: Classify (gpt-4.1-mini)]
               │
               ▼
      [Calculate Score (Code)]
```

### How It Works

1. **Manual Trigger (`When clicking ‘Execute workflow’`)** — Runs the evaluation suite on demand after changes to prompts, models, or classification rules.
2. **Test Dataset (`Test Suite`)** — Provides **20 test tickets** covering `access`, `hardware`, `software`, and `other` (including multi-label and ambiguous cases) alongside expected `urgency` levels (`1`–`3`).
3. **Model Evaluation (`AI: Classify`)** — Classifies each test case through **GPT-4.1-mini** using `json_object` output (`category`, `urgency`, `summary`, `confidence`).
4. **Score Calculation (`Calculate Score`)** — Compares AI predictions against expected answers and outputs `categories` accuracy, `urgency` accuracy, a `passed` flag (`categories >= 17/20`), and a detailed `mismatches` list.

### Setup

1. Import `project-2.json` into **n8n**.
2. Connect **OpenAI API** credentials in `AI: Classify`.
3. Click **Execute workflow** and inspect the summary metrics in `Calculate Score`.

---

## Project 3 — GDPR RAG Knowledge Base & QA Chat (`project-3-rag-data.json` & `project-3-rag-chat.json`)

A two-workflow **Retrieval-Augmented Generation (RAG)** setup in **n8n** backed by **OpenAI** embeddings/chat models and a **Qdrant** vector store (`gdpr` collection) for answering questions strictly grounded in GDPR documentation.

### Workflow 1: Knowledge Base Ingestion (`project-3-rag-data.json`)

```text
[Upload Document to Knowledge Base]
                 │
                 ▼
  [Qdrant Vector Store (insert: gdpr)] ◄── [Embeddings OpenAI]
                 ▲
                 │
    [Default Data Loader (PDF)] ◄── [Recursive Character Text Splitter (overlap: 150)]
```

- **Upload Document to Knowledge Base** — Form trigger accepting a PDF file in the `Document` field.
- **Default Data Loader & Recursive Character Text Splitter** — Extracts PDF text from `Document`, splits chunks with `chunkOverlap: 150`, and attaches `source: "GDPR"` metadata.
- **Embeddings OpenAI & Qdrant Vector Store** — Generates embeddings and inserts chunks into the `gdpr` collection.

### Workflow 2: GDPR QA Chat (`project-3-rag-chat.json`)

```text
[When chat message received]
             │
             ▼
[Question and Answer Chain] ◄── [OpenAI Chat Model: gpt-5-mini]
             ▲
             │
[Vector Store Retriever (topK: 8)] ◄── [Qdrant Vector Store: gdpr] ◄── [Embeddings OpenAI]
```

- **When chat message received** — Trigger for incoming chat messages.
- **Vector Store Retriever & Qdrant Vector Store** — Retrieves the top `8` relevant chunks from the `gdpr` collection using OpenAI embeddings.
- **Question and Answer Chain (`gpt-5-mini`)** — Answers concisely in English strictly from retrieved excerpts, cites articles (and recitals only as additional context), avoids legal advice, and replies `"I could not find this in GDPR."` when the answer is not found in the context.

### Setup

1. Import `project-3-rag-data.json` and `project-3-rag-chat.json` into **n8n**.
2. Connect **OpenAI API** and **Qdrant API** credentials and ensure both workflows point to the `gdpr` collection.
3. Upload a GDPR PDF via the ingestion form first, then query it through the chat workflow.

---

## Global Error Handler (`error-alarm.json`)

A companion error-monitoring workflow in **n8n** that catches failed workflow executions and dispatches alert notifications to **Discord**.

### Architecture

```text
[Error Trigger]
       │
       ▼
[Discord Error Alert]
```

### Setup


1. Import error-alarm.json into n8n and configure your Discord webhook/credentials.
2. Assign error-alarm.json as the Error Workflow in the settings of any workflow you want to monitor.

1. Import `error-alarm.json` into **n8n** and configure your **Discord** webhook/credentials.
2. Assign `error-alarm.json` as the **Error Workflow** in the settings of any workflow you want to monitor.

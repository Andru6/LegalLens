# LegalLens: AI-Powered Legal Contract Analyzer

LegalLens is a web app that reads an uploaded PDF contract, summarises it, flags potentially risky clauses and answers questions about it. Every answer is built from the contract's own text and points to the clause and page where it was found.

It is built with **Retrieval-Augmented Generation (RAG)**, **n8n** workflows, **Gemini**, **Groq** and **Supabase with pgvector**.

> **Disclaimer:** LegalLens is an academic prototype. It helps you read and understand documents. It does not provide legal advice and does not replace a qualified lawyer.

## Why LegalLens

- Contracts use dense legal language, and important terms such as notice periods and penalties are easy to miss.
- General chatbots cannot see your private contract, may state clauses that do not exist and rarely cite a source.
- LegalLens retrieves the relevant clauses from the uploaded document first, then answers only from them.

## Features

- PDF upload with page-wise text extraction
- Contract summary: type, parties, dates, payment and notice details
- Clause detection and plain-English explanations
- Risk detection with a short reason
- Question-answering chatbot with formatted answers (tables, headings, lists)
- Page references for answers
- Automatic Document ID: the upload workflow returns the new `document_id` and the page uses it for chat

## How it works

The project uses two agents, reduced from an original six-agent design.

| Original agent | Implementation |
|---|---|
| Contract Reader | **Agent 1: Contract Reader** |
| Clause Analysis | Agent 1 |
| Retrieval | Normal RAG workflow |
| Risk Assessment | **Agent 2: Risk & Query Analyzer** |
| Fact Verification | Checks inside Agent 2 and source checks |
| Report Generation | Fixed report function (future work) |

```mermaid
flowchart LR
    U[Web page<br/>HTML + CSS + JS] -->|extracted page text| W1[n8n: Document Analysis]
    W1 --> G1[Gemini<br/>analysis + embeddings]
    W1 -->|documents + chunks| DB[(Supabase<br/>PostgreSQL + pgvector)]
    W1 -->|document_id| U
    U -->|question + document_id| W2[n8n: Question Answering]
    W2 --> G2[Gemini<br/>question embedding]
    W2 -->|vector search| DB
    W2 --> Q[Groq LLM<br/>answer from retrieved clauses]
    Q -->|Markdown answer| U
```

### Workflow 1: Document Analysis

1. A **Webhook** receives the extracted page text from the web page.
2. A Gemini **Basic LLM Chain** analyses the contract and produces a summary.
3. A row is created in the `documents` table.
4. **Split Out** and a **Code** node prepare the text as page chunks.
5. Each chunk is embedded with the Gemini embedding API.
6. Chunks, page numbers and vectors are stored in the `chunks` table.
7. **Respond to Webhook** returns the `document_id` to the page.

### Workflow 2: Question Answering

1. A **Webhook** receives the question and the `document_id`.
2. The question is embedded with the same Gemini embedding API.
3. Supabase vector search returns the closest chunks for that document.
4. A Groq LLM chain writes the answer using only the retrieved text.
5. **Respond to Webhook** sends the Markdown answer back, and the page renders it with Marked and DOMPurify.

## Tech stack

| Component | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript, [Marked](https://marked.js.org/), [DOMPurify](https://github.com/cure53/DOMPurify) |
| Workflow automation | n8n |
| Analysis and embeddings | Gemini API |
| Answer generation | Groq |
| Database | Supabase (PostgreSQL) |
| Vector search | pgvector |
| Version control | GitHub |

## Database schema

Two tables are used.

```sql
create extension if not exists vector;

create table documents (
  id uuid primary key default gen_random_uuid(),
  filename text not null,
  summary jsonb,
  created_at timestamptz default now()
);

create table chunks (
  id uuid primary key default gen_random_uuid(),
  document_id uuid references documents(id) on delete cascade,
  page_number int not null,
  content text not null,
  embedding vector(768)  -- set to the dimension of your embedding model
);
```

Retrieval needs a similarity-search function that is filtered by `document_id`. A typical example:

```sql
create or replace function match_chunks(
  query_embedding vector(768),
  doc_id uuid,
  match_count int default 6
) returns table (id uuid, document_id uuid, page_number int, content text, similarity float)
language sql stable as $$
  select id, document_id, page_number, content,
         1 - (embedding <=> query_embedding) as similarity
  from chunks
  where document_id = doc_id
  order by embedding <=> query_embedding
  limit match_count;
$$;
```

Use the same vector dimension in the table and in the function, and match the output of the embedding model you call in n8n.

## Setup

### 1. Supabase

1. Create a project and run the SQL above in the SQL editor.
2. Copy the project URL and an API key. Keep keys out of the repository.

### 2. n8n

1. Create two workflows: **LegalLens - Document Analysis** and **LegalLens - Question Answering**.
2. Add credentials for Supabase, Google Gemini and Groq inside n8n.
3. In the webhook nodes, set **Respond** to *Using 'Respond to Webhook' Node*.
4. Under the Webhook's options, set **Allowed Origins (CORS)** to the address your page is served from, for example `http://127.0.0.1:5500`.
5. In the Document Analysis workflow, set the **Respond to Webhook** body to return the ID:

   ```json
   { "document_id": "{{ $json.document_id }}" }
   ```

   Turn on **Execute Once** for that node, because the chunk insert produces one item per chunk.
6. Save and **activate** both workflows. Use the Production webhook URLs.

### 3. Frontend

1. Open `index.html` and set the two webhook URLs (upload and question).
2. Serve the folder locally, for example with the VS Code **Live Server** extension, and open `http://127.0.0.1:5500`.
3. Upload a PDF, wait for the Document ID to appear, then ask a question such as: *What is the notice period in this agreement?*

## Example

For a sample internship agreement, the question "What is the notice period in this agreement?" returns:

| Party | Notice required | Clause |
|---|---|---|
| Intern | 3 months' written notice | 6.1 |
| Company | 7 days' written notice | 6.3 |
| Company (for cause) | Immediate termination | 6.4 |

The answer also explains the INR 25,000 early-exit penalty under Clause 6.2 and lists key risks.

## Project structure

```
LegalLens/
├── index.html              # frontend: upload, chat, Markdown rendering
├── n8n/                    # exported workflow JSON files (remove credentials before committing)
├── docs/                   # abstract, project plan, presentation
└── README.md
```

## Scope and limitations

- Works with text-based PDFs only (no OCR for scanned files).
- AI answers can still contain mistakes. Always check the cited page.
- No user login yet, so documents are not separated per user.
- Output is guidance and not legal advice.

## Roadmap

- OCR for scanned PDFs
- Login with per-user data isolation (Row Level Security)
- Comparison of two or more contracts
- Multilingual support
- Downloadable review report
- Dedicated fact-verification step

## Team

- Abdul Rahiman
- Jishnuraj
- Alister D'Cunha
- Alan Johnson
- Abhiram K

Department of Computer Science and Engineering

## Security note

Never commit API keys, Supabase service keys or n8n credentials. Remove them from exported workflow files before pushing to GitHub.

# Enterprise RAG with PII Masking Before the LLM Layer

*Document-grounded chat for an organisation — where sensitive data is masked
before it ever reaches the language model, and the model itself can run
in-house.*

## Problem

Organisations sit on years of documents that employees need answers from,
but the documents contain exactly the material you least want leaving the
building: names, organisations, and other sensitive entities. A naive
"upload PDFs, chat with them" RAG setup fails this environment twice —
sensitive content flows to an external model, and answers arrive without
evidence, so nobody can trust or verify them.

Two requirements shaped the design: **masking is part of the query path,
not an afterthought**, and **every answer carries its sources**.

## My role

I built the platform end to end: the FastAPI retrieval backend, the
ingestion pipeline, the hybrid retrieval and reranking layer, the
NER-based masking stage, the multi-backend generation layer (including the
self-hosted in-house LLM path), and the React chat frontend with
knowledge-base management and an admin console.

## Architecture

```mermaid
flowchart TD
    subgraph Ingestion
        DOC[Documents<br/>PDF · Word · Excel/CSV · text] --> PARSE[Format-aware parsing]
        PARSE --> CHUNK[Content-matched chunking<br/>semantic · row-focused · table/QA]
        CHUNK --> QF[Chunk quality filter]
        QF --> EMB[Embeddings]
        EMB --> VEC[(Vector store<br/>one collection per knowledge base)]
        QF --> META[(Document & chunk store)]
    end
    subgraph Query
        U[Authenticated user] --> API[FastAPI service<br/>JWT · owner/shared access]
        API --> MASK[NER PII masking<br/>before the LLM layer]
        MASK --> RET[Hybrid retrieval<br/>vector + BM25, rank fusion]
        RET --> VEC
        RET --> META
        RET --> RERANK[Cross-encoder reranking]
        RERANK --> GEN{Answer backend}
        GEN --> HOSTED[Hosted LLM]
        GEN --> LOCAL[Self-hosted in-house LLM]
        HOSTED --> ANS[Answer + evidence chunks]
        LOCAL --> ANS
        ANS --> HIST[Persisted chat history<br/>with sources]
    end
    ADMIN[Admin console<br/>usage · model config · logs] --> API
```

## Key design decisions & trade-offs

- **Mask before the model, every time.** An NER-based masker (person /
  organisation entities) is warmed at startup and sits in the query path, so
  sensitive entities are stripped before prompts are assembled. Masking can
  occasionally remove context the model would have used — an acceptable
  trade when the alternative is sensitive data leaving the boundary.
- **Self-hosted model as a first-class backend.** Generation is abstracted
  behind interchangeable backends: a hosted LLM where policy allows, and a
  self-hosted in-house LLM where it doesn't. The same retrieval and masking
  pipeline serves both, so the privacy posture is a deployment choice, not
  a rewrite.
- **Hybrid retrieval, then rerank.** Vector search alone misses exact terms
  (codes, names, clause numbers); keyword search alone misses paraphrase.
  Fusing vector and BM25 results with reciprocal-rank fusion, then
  reranking with a cross-encoder, gives recall and precision — at the cost
  of more moving parts to tune.
- **Chunking matched to content.** Prose, spreadsheets and tables chunk
  differently: semantic chunking for narrative, row-focused chunking for
  tabular data, dedicated strategies for QA/table/PDF structures, plus a
  quality filter that drops junk chunks before they pollute retrieval.
- **Access model on knowledge bases.** Owners control their collections;
  shared users can view and query; uploads and destructive operations are
  owner-only. Retrieval respects the same boundaries — a shared knowledge
  base never leaks into another team's answers.
- **Evidence with every answer.** Responses return the source chunks
  alongside the text, and history persists them. In an enterprise setting,
  "show me where that came from" is the feature that makes the rest usable.
- **Operability built in.** Admin-gated usage analytics, model
  configuration, feedback capture, log viewing, and a startup consistency
  check that the document store and vector store agree — because silent
  drift between them produces confident, wrong answers.

## Tech stack

Python · FastAPI · JWT auth · MongoDB (async) · ChromaDB · BM25 ·
sentence-transformers cross-encoder reranking · spaCy NER · PyMuPDF /
pdfplumber / python-docx / pandas for ingestion · hosted LLM and
self-hosted LLM backends · React + TypeScript frontend

## Outcomes

Employees get document-grounded answers with verifiable sources, while
sensitive entities are masked before the LLM layer and the model can run
entirely in-house where required. The same architecture generalises beyond
documents — it also powers a client-intelligence layer over CRM-style data,
where anchored entity search and explainability sit on the same retrieval
and masking foundation.

## What I'd do next

- Measure masking quality explicitly: precision/recall of the NER stage on
  representative documents, with a review loop for missed entities.
- Add retrieval evaluation (labelled question → expected source sets) so
  chunking and fusion changes are judged on evidence, not vibes.
- Expand masking beyond NER entities to structured identifiers (account
  numbers, emails, phone patterns) with deterministic detectors.

# One Reusable RAG Platform, Three Deployments

*The same retrieval architecture, deployed three times over three very
different corpora: enterprise documents, client-intelligence data, and
people records. The corpus and the access rules change per deployment;
the platform underneath doesn't.*

## Problem

"Chat with your data" sounds like one product, but every corpus brings its
own constraints. Enterprise documents contain exactly the material you
least want leaving the building — names, organisations, sensitive
entities. Client-intelligence data lives in spreadsheets and CRM records
and needs answers anchored to specific clients, with reasoning a user can
inspect. People search needs the closest-matching employees for a
skill/experience query, where structured constraints matter as much as
semantic similarity.

Building three separate chatbots would mean solving ingestion, retrieval,
access control and evidence three times. The design goal was the opposite:
**one reusable RAG platform, with per-deployment configuration** — data
source, chunking strategy, access model and generation backend — so each
new corpus is a deployment, not a rewrite.

## My role

I built the platform end to end and its deployments: the FastAPI retrieval
backend, the ingestion pipelines, the hybrid retrieval and reranking
layer, the NER-based masking stage, the multi-backend generation layer
(including the self-hosted in-house LLM path), and the React/Next.js chat
frontends with knowledge-base management and admin surfaces.

## The three deployments

| | Enterprise documents | Client intelligence | People search |
| --- | --- | --- | --- |
| **Corpus** | PDF · Word · Excel/CSV · text documents | Excel/CRM client records | Employee/people records |
| **Question shape** | "What does our documentation say about X?" | "What do we know about this client?" | "Find people with these skills/experience" |
| **Retrieval emphasis** | Hybrid vector + BM25, reranked | Anchored entity search with explainability | Semantic match + structured constraint extraction |
| **Access model** | Owner/shared knowledge bases | Client-scoped knowledge layer | Internal HR-facing search |
| **Generation** | Hosted or self-hosted LLM, PII masked before the model | Same platform backends | Local LLM with template fallback |

## Architecture

```mermaid
flowchart TD
    subgraph Deployments["Per-deployment data"]
        DOC[Enterprise documents<br/>PDF · Word · Excel/CSV · text]
        CRM[Client data<br/>Excel · CRM records]
        PPL[People records<br/>skills · experience]
    end
    subgraph Platform["Shared RAG platform"]
        PARSE[Format-aware parsing] --> CHUNK[Content-matched chunking<br/>semantic · row-focused · table/QA]
        CHUNK --> QF[Chunk quality filter]
        QF --> EMB[Embeddings]
        EMB --> VEC[(Vector store<br/>one collection per knowledge base)]
        QF --> META[(Document & chunk store)]
        API[FastAPI service<br/>JWT · owner/shared access] --> MASK[NER PII masking<br/>before the LLM layer]
        MASK --> RET[Hybrid retrieval<br/>vector + BM25, rank fusion]
        RET --> VEC
        RET --> META
        RET --> RERANK[Cross-encoder reranking]
        RERANK --> GEN{Answer backend}
        GEN --> HOSTED[Hosted LLM]
        GEN --> LOCAL[Self-hosted / local LLM<br/>template fallback]
        HOSTED --> ANS[Answer + evidence chunks]
        LOCAL --> ANS
        ANS --> HIST[Persisted chat history<br/>with sources]
    end
    DOC --> PARSE
    CRM --> PARSE
    PPL --> PARSE
    U[Authenticated user] --> API
    ADMIN[Admin console<br/>usage · model config · logs] --> API
```

## What is shared, what differs

**Shared platform:** format-aware ingestion, content-matched chunking with
a quality filter, embeddings and per-knowledge-base vector collections,
hybrid retrieval with rank fusion and cross-encoder reranking, the masking
stage in the query path, interchangeable generation backends, evidence
returned with every answer, persisted history with sources, and the admin
surface (usage analytics, model configuration, feedback, logs, and a
startup consistency check between the document and vector stores).

**Per deployment:** the corpus and its parser configuration; the chunking
strategy (semantic for narrative documents, row-focused for tabular
Excel/CRM data, record-focused for people profiles); the access model
(owner/shared knowledge bases for documents, client scoping for the
intelligence layer, internal-only for people search); and the generation
posture (masked + self-hosted where policy requires it, local model with
template fallback for people search).

## Key design decisions & trade-offs

- **Platform, not three chatbots.** The second and third deployments were
  mostly configuration and corpus work, not new retrieval code. The cost
  is designing for generality up front — chunking, access and backends all
  had to be pluggable before the second corpus arrived.
- **Mask before the model, every time.** An NER-based masker (person /
  organisation entities) is warmed at startup and sits in the query path,
  so sensitive entities are stripped before prompts are assembled. Masking
  can occasionally remove context the model would have used — an acceptable
  trade when the alternative is sensitive data leaving the boundary.
- **Self-hosted model as a first-class backend.** Generation is abstracted
  behind interchangeable backends: a hosted LLM where policy allows, and a
  self-hosted in-house LLM where it doesn't. The same retrieval and
  masking pipeline serves both, so the privacy posture is a deployment
  choice, not a rewrite. People search runs a local model with a template
  fallback, so answers still render if generation is unavailable.
- **Hybrid retrieval, then rerank.** Vector search alone misses exact
  terms (codes, names, clause numbers); keyword search alone misses
  paraphrase. Fusing vector and BM25 results with reciprocal-rank fusion,
  then reranking with a cross-encoder, gives recall and precision — at the
  cost of more moving parts to tune. For people search, extracted
  skill/experience constraints and a domain guard sit on top, so semantic
  closeness never overrides a hard requirement.
- **Chunking matched to content.** Prose, spreadsheets and records chunk
  differently: semantic chunking for narrative, row-focused chunking for
  tabular data, dedicated strategies for QA/table/PDF structures, plus a
  quality filter that drops junk chunks before they pollute retrieval.
- **Access model per deployment, enforced in retrieval.** Owners control
  their collections; shared users can view and query; uploads and
  destructive operations are owner-only. Retrieval respects the same
  boundaries — a shared knowledge base never leaks into another team's
  answers, and client data stays scoped to its client.
- **Evidence with every answer.** Responses return the source chunks
  alongside the text, and history persists them. In an enterprise setting,
  "show me where that came from" is the feature that makes the rest usable
  — and for client intelligence, anchored entity search with
  explainability is what makes an answer defensible.

## Tech stack

Python · FastAPI · JWT auth · MongoDB (async) · ChromaDB and FAISS vector
stores · BM25 · sentence-transformers embeddings and cross-encoder
reranking · spaCy NER · PyMuPDF / pdfplumber / python-docx / pandas for
ingestion · hosted, self-hosted and local LLM backends · React/Next.js +
TypeScript frontends

## Outcomes

One platform now answers questions over enterprise documents, client
records and people data, with the privacy and access posture each corpus
needs: sensitive entities masked before the LLM layer, the model able to
run entirely in-house, client answers anchored and explainable, and people
search that respects structured constraints. New corpora onboard as
configuration — parser, chunking, access, backend — rather than as new
chatbot projects.

## What I'd do next

- Measure masking quality explicitly: precision/recall of the NER stage on
  representative documents, with a review loop for missed entities.
- Add retrieval evaluation per deployment (labelled question → expected
  source sets) so chunking and fusion changes are judged on evidence, not
  vibes.
- Expand masking beyond NER entities to structured identifiers (account
  numbers, emails, phone patterns) with deterministic detectors.
- Formalise the deployment configuration into a documented schema, so
  onboarding corpus number four is a checklist, not a conversation.

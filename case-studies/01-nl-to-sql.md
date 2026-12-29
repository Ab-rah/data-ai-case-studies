# Permission-Scoped Natural Language to SQL

*Letting department users ask questions of a database in plain English —
without giving a language model unrestricted access to it.*

## Problem

Business teams needed answers from operational data, but every question
meant a ticket to someone who could write SQL. The obvious fix — point an
LLM at the database — is also the dangerous one: a model that can see every
table can leak across department boundaries, generate destructive or
runaway queries, and burn model spend on questions that were never usable
in the first place.

The design centre of this system is therefore **control**, not generation.
Generation is the easy part; deciding what the model is allowed to see,
what SQL is allowed to run, and what every call costs is the engineering.

## My role

I designed and built the service end to end: the FastAPI backend, the
access model, the metadata retrieval and ranking layer, the SQL safety
validator, the semantic cache, and the admin surface that lets operators
manage access and configuration without code changes. A companion web
frontend provides the chat experience, charts and export.

## Architecture

```mermaid
flowchart TD
    U[Department user] -->|question + department| API[FastAPI service]
    API --> IV[Input validation<br/>spelling · language · intent]
    IV -->|unusable| CLARIFY[Clarify / reject<br/>before any model spend]
    IV --> CACHE{Semantic query cache}
    CACHE -->|similar past query| EXEC
    CACHE -->|miss| META[Table-metadata retrieval<br/>embeddings + ranking]
    META --> ACCESS[Department table allowlist<br/>filter before prompting]
    ACCESS --> LLM[LLM SQL generation]
    LLM --> SAFE[SQL safety validator<br/>keyword / function rules]
    SAFE -->|rejected| ERR[Structured error<br/>+ validation message]
    SAFE -->|approved| EXEC[Read-only query execution]
    EXEC --> SUM[Written summary +<br/>follow-up suggestions]
    SUM --> RESP[Answer: data · SQL ·<br/>timing · cost]
    LLM -. token usage .-> AN[Usage & cost analytics]
    EXEC -. store .-> CACHE
    ADMIN[Admin endpoints] --> CFG[Access · safety ·<br/>model configuration]
    CFG --> API
```

## Key design decisions & trade-offs

- **Allowlist before prompt, not after generation.** Table metadata is
  retrieved and ranked for relevance, then filtered to the requesting
  department's allowlisted tables *before* anything reaches the model. The
  model cannot write SQL against tables it has never seen — a stronger
  guarantee than checking its output afterwards, at the cost of maintaining
  per-department access configuration.
- **Metadata-grounded generation.** Table and column descriptions with
  example intents are embedded in a vector store and ranked by semantic
  similarity, keyword overlap and text similarity. Better grounding means
  fewer hallucinated columns; the trade-off is that metadata quality becomes
  a product concern, so I built tooling to generate and refresh metadata
  from a live database.
- **A configurable safety layer as the last gate.** Generated SQL is parsed
  and checked against dangerous-keyword and allowed-function rules before
  execution. Rules live in configuration, so operators can tighten them
  without a deploy — but a rule-based validator is a floor, not a proof, so
  it complements rather than replaces the allowlist and read-only execution.
- **Semantic cache for repeat questions.** Normalised, fingerprinted past
  queries are matched by embedding similarity, so a reworded repeat can skip
  generation entirely. This cuts cost and latency, with the usual cache
  caveat: freshness depends on the underlying data changing slower than the
  questions repeat.
- **Validate the question before spending on it.** Spelling, language and
  intent checks reject or clarify unusable questions up front. Cheaper than
  a model call, and a better user experience than a confident wrong answer.
- **Meter everything.** Per-request token usage, latency and cost are
  recorded, with analytics by date, department and query. If you can't see
  what the AI layer costs, you can't run it as a platform.

## Tech stack

Python · FastAPI · Pydantic · ChromaDB (metadata + cache embeddings) ·
MySQL · spaCy / language detection / spell-checking · hosted LLM for SQL
generation and embeddings · React/TypeScript chat frontend with charts and
spreadsheet export

## Outcomes

Department users can self-serve answers — data, the SQL behind it, a written
summary and follow-up suggestions — while access boundaries are enforced by
construction rather than by trusting the model. Operators manage access,
safety rules and model configuration through admin endpoints instead of
code changes, and model spend is visible per department and per query.

## What I'd do next

- Add an evaluation harness: a golden set of questions with expected result
  shapes, run on every prompt or model change, so quality regressions are
  caught before users find them.
- Move from keyword/function rules to full AST-level policy (allowed tables,
  joins and aggregations) for a tighter safety guarantee.
- Surface cache freshness explicitly — show when an answer came from cache
  and how old the underlying data is.

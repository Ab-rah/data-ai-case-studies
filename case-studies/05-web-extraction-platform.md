# Provenance-Compiled Web Extraction

*Read the structured data a page was built from, record exactly where every
value came from, and compile that record into a deterministic extractor —
so the first page of a template may cost a model call, and pages two
through N cost nothing.*

## Problem

Most web-extraction tools send a page to a language model and return JSON.
That works at ten pages and stops working at scale, for two reasons: the
marginal cost per page never falls, and nothing can tell you where a value
came from — so when a site redesigns, you get silent nulls instead of a
signal. For data work, an extraction you can't audit and can't afford to
repeat isn't a pipeline; it's a demo.

This platform is built around the opposite trade: **payloads before prose,
provenance on every field, and a compiler that turns a traced extraction
into reusable code.**

## My role

I designed and built the platform: the extraction engine, the provenance
model, the plan compiler, the evaluation harness, and its three surfaces —
Python library, FastAPI service, and MCP tools for agents.

## Architecture

```mermaid
flowchart TD
    URL[URL + target schema] --> FETCH[Fetch layer<br/>cache → capture → HTTP<br/>capability-gated, evidence-escalated]
    FETCH --> JUDGE{Result judged<br/>usable page or<br/>empty shell / wall?}
    JUDGE -->|escalate| FETCH
    JUDGE -->|accept| NORM[Normalisation<br/>boilerplate subtraction]
    NORM --> EXTRACT[Extractor — free rungs first<br/>embedded payloads → structured<br/>data → tables → LLM last]
    EXTRACT --> TRACE[Typed data +<br/>per-field provenance trace<br/>origin · locator · confidence]
    TRACE --> COMPILE[Compiler<br/>provenance → extraction plan<br/>→ standalone Python]
    COMPILE --> REUSE[Deterministic re-extraction<br/>zero model calls]
    REUSE -. re-verified per batch,<br/>retired on drift .-> TRACE
    TRACE --> SURFACES[Library · FastAPI service ·<br/>MCP tools]
    CRAWL[Novelty-based crawl stopping<br/>structural skeleton hashing] --> FETCH
```

## Key design decisions & trade-offs

- **Payload-first extraction.** Modern pages are built from structured
  payloads (hydration JSON and kin) that are typed, complete and stable
  across redesigns. Searching those before any model spend — with a synonym
  table absorbing real API naming drift — makes most extractions free and
  exact. The model is the last rung of the ladder, not the first.
- **Provenance on every field.** Each value carries its origin, locator and
  confidence. That is auditability for whoever consumes the data, and —
  just as importantly — it is the input to the compiler.
- **Compiled extractors.** A traced extraction becomes an extraction plan
  and standalone Python. Plans are re-verified per batch and retired on
  drift, so a redesign produces a signal instead of nulls. The cost is
  compiler complexity; the payoff is that repeat extraction is
  deterministic and costs no model calls.
- **Evidence-based escalation.** Fetch engines are capability-gated and
  quality-ranked, and every result is judged — usable page, empty shell,
  or a wall — before it is trusted. Escalation happens on evidence, not by
  default, which keeps the cheap path cheap.
- **Novelty-based crawl stopping.** Crawls stop when pages stop teaching
  anything new (structural skeleton hashing), not at an arbitrary depth —
  coverage is measured by information gained, not pages visited.
- **Agent surface with honest costs.** The MCP tools' descriptions carry
  relative costs, so an agent choosing between them picks the cheapest
  adequate tool instead of defaulting to the most powerful one.
- **Evaluation as a first-class component.** A replica-site evaluation
  harness and a test suite with browser- and model-free fixtures mean
  extraction quality is measured, and regressions are caught without
  network or model spend.

## Tech stack

Python (async throughout) · httpx · BeautifulSoup / lxml · Playwright
browser capture · Pydantic / jsonschema · FastAPI service · MCP server ·
SQLite cache/job store · pytest with model-free fixtures

## Outcomes

Extraction that is auditable field by field, repeatable at zero marginal
model cost once a template is compiled, and honest about drift — a changed
site raises a signal rather than silently degrading the data. The same
engine serves library users, API consumers and AI agents through MCP.

## What I'd do next

- Publish a sanitised public version: the design is the showcase, and it
  stands on its own without any deployment-specific material.
- Broaden the evaluation set across page archetypes and track extraction
  quality per rung of the ladder over time.
- Add plan versioning and diffing so drift reports show exactly which
  fields moved and why a plan was retired.

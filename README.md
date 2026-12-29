# Data & AI Platform Case Studies

I'm **Abdhul Rahim Sheikh M**, a senior software engineer working on data
platforms and applied AI: ingestion and ETL pipelines, search and retrieval
systems, and the AI features that sit on top of them — plus the full-stack
products that put them in front of users.

Most of the systems that define my senior work run inside organisations, so
their code isn't public. This repository is the next best thing: honest,
architecture-level case studies of those systems — the problem, the design,
the trade-offs, and what I'd do next — written so a hiring manager, a client,
or a fellow engineer can judge how I think and build.

## Case studies

| # | Case study | What it shows |
| --- | --- | --- |
| 01 | [Permission-Scoped NL-to-SQL](case-studies/01-nl-to-sql.md) | Letting non-technical users query a database in plain English without giving a language model unrestricted access to it |
| 02 | [Enterprise RAG with PII Masking](case-studies/02-enterprise-rag-pii-masking.md) | Document-grounded chat where sensitive data is masked before it ever reaches the LLM layer, with a self-hosted model option |
| 03 | [Agentic Monitoring Kit](case-studies/03-agentic-monitoring.md) | Agents that watch databases, files, logs and text, flag issues, and produce process reports |
| 04 | [Reference Data Platform — Files to Parquet](case-studies/04-reference-data-platform-parquet.md) | A full-scale migration converting ~2 GB of stored files to columnar Parquet for fast search and API serving, plus the pipelines around it |
| 05 | [Provenance-Compiled Web Extraction](case-studies/05-web-extraction-platform.md) | Web extraction where every value carries its provenance, and traced extractions compile into deterministic, zero-model-call extractors |
| 06 | [AI Voice Verification Agent](case-studies/06-ai-voice-verification-agent.md) | An AI calling agent that verifies employees over the phone using DTMF/IVR flows |

## How to read these

- **Architecture first.** Each study leads with the problem and a diagram,
  then the design decisions that mattered and what they cost.
- **Outcomes are qualitative.** Where a number is stated, it's one I can
  stand behind; otherwise I describe the effect rather than inventing a
  metric.
- **Details are generalised.** These systems were built for employers and
  clients, so organisation, product and client names are omitted and some
  specifics are described at capability level. The engineering is described
  as built.
- **Code is available on request** for the parts that are mine to share, and
  I'm happy to walk through any of these designs in depth — including the
  parts that didn't work first time.

## The through-line

Data is my core platform: scraping and ingestion through to delivery via
APIs, databases and files; converting stored data into fast, queryable
formats; and now using AI — retrieval, natural-language querying, voice
agents, monitoring agents — to get decisions out of that data. The public
repositories on my profile show the product and front-end side of that arc;
these case studies show the platform side.

📫 Reach me via my GitHub profile, [github.com/Ab-rah](https://github.com/Ab-rah).

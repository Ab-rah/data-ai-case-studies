# data-ai-case-studies · Project guide

Six case studies explain how data ingestion, retrieval and model-based systems handle real operational constraints. The repository contains design narratives and diagrams. No application setup is required.

[Open the README](./README.md)

## How the pieces fit together

Studies 01 and 02 compare structured queries with evidence retrieval. Read 04 and 05 together to see how acquisition and storage affect downstream analysis. Studies 03 and 06 focus on decisions made over time, where monitoring and escalation matter.

## Reader guide

Choose a system design question. Read the closest case study.

| Decision | Yes | No |
| --- | --- | --- |
| Need retrieval context? | Compare SQL and document grounding | Trace ingestion and delivery instead |

### Suggested check

Compare the source of truth, the validation step and the failure cost across two cases. Treat the diagrams as design accounts, not deployment manifests.

## Source map

| Directory | Files |
| --- | --- |
| `case-studies` | [01-nl-to-sql.md](./case-studies/01-nl-to-sql.md) · [02-enterprise-rag-pii-masking.md](./case-studies/02-enterprise-rag-pii-masking.md) · [03-agentic-monitoring.md](./case-studies/03-agentic-monitoring.md) · [04-reference-data-platform-parquet.md](./case-studies/04-reference-data-platform-parquet.md) · [05-web-extraction-platform.md](./case-studies/05-web-extraction-platform.md) · [06-ai-voice-verification-agent.md](./case-studies/06-ai-voice-verification-agent.md) |

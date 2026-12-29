# Data and AI engineering case studies

I build systems that turn files, documents and operational records into answers people can check. These studies follow the decisions that affect correctness, from choosing a table to preserving the last digit on a scanned page.

## Find a case study

| Study | Engineering question |
| --- | --- |
| [01 · Permission-scoped natural language to SQL](case-studies/01-nl-to-sql.md) | What can a cache reuse when permissions and data change? |
| [02 · Three retrieval systems, three ways to select evidence](case-studies/02-enterprise-rag-pii-masking.md) | When should retrieval favour a summary, an exact entity or an eligible profile? |
| [03 · Agentic monitoring kit · design and evidence](case-studies/03-agentic-monitoring.md) | Which observations distinguish a late file from a failed process? **Design study.** |
| [04 · Daily reference files, Parquet partitions and subscription APIs](case-studies/04-reference-data-platform-parquet.md) | Which queries use the Parquet lake and which go to MySQL? |
| [05 · Compiling web extraction from field provenance](case-studies/05-web-extraction-platform.md) | How can a field locator become a reusable extractor, and when should it be rejected? |
| [06 · Voice verification · state-machine design](case-studies/06-ai-voice-verification-agent.md) | How should a call distinguish a negative response from an interrupted attempt? **Design study.** |
| [07 · Preserving text from scanned spreads to OCR columns](case-studies/07-document-image-quality.md) | Can we change a crop score without moving a single pixel? |
| [08 · When a support answer promises too much](case-studies/08-policy-claim-checking.md) | When should a model leave a claim unresolved? |
| [09 · From a cart snapshot to an order](case-studies/09-checkout-consistency.md) | What happens when two shoppers request the last unit? |
| [10 · Operational automation from source to delivery](case-studies/10-automation-evidence.md) | How can an operator distinguish a parsed event from a delivered report? |

## How the projects connect

![data-ai-case-studies — How the projects connect](docs/diagrams/readme-1.png)

[Open full-size diagram](docs/diagrams/readme-1.png) · [Mermaid source](docs/diagrams/readme-1.mmd)

These are related engineering problems across separate systems. The map groups topics and does not imply runtime dependencies.

## Reading the evidence

Studies 03 and 06 preserve designs from the original accounts. Their complete runtimes were unavailable for verification. The other studies describe implementation paths and identify proposed checks separately. File volumes in study 04 are reported context. Client data, internal locations and credentials are omitted.

[Project guide](project.md) · [GitHub profile](https://github.com/Ab-rah)

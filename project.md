# Case study guide

## Reading paths

For a retrieval review, read 01, 02 and 08 together. Compare a query cache, a document index and a policy excerpt. Each reuses different evidence.

For a data reliability review, follow 10, 04, 05 and 07. Check what each stage keeps when it transforms its input. Then compare the monitoring proposal in 03.

For application design, compare a verified checkout transaction in 09 with the proposed call states in 06.

## Documents

- [01 · Permission-scoped natural language to SQL](case-studies/01-nl-to-sql.md)
- [02 · Three retrieval systems, three ways to select evidence](case-studies/02-enterprise-rag-pii-masking.md)
- [03 · Agentic monitoring kit · design and evidence](case-studies/03-agentic-monitoring.md)
- [04 · Daily reference files, Parquet partitions and subscription APIs](case-studies/04-reference-data-platform-parquet.md)
- [05 · Compiling web extraction from field provenance](case-studies/05-web-extraction-platform.md)
- [06 · Voice verification · state-machine design](case-studies/06-ai-voice-verification-agent.md)
- [07 · Preserving text from scanned spreads to OCR columns](case-studies/07-document-image-quality.md)
- [08 · When a support answer promises too much](case-studies/08-policy-claim-checking.md)
- [09 · From a cart snapshot to an order](case-studies/09-checkout-consistency.md)
- [10 · Operational automation from source to delivery](case-studies/10-automation-evidence.md)

[Scope and architecture map](README.md)

## Further implementation examples

| Engineering question | Where to read next |
| --- | --- |
| How is a project slug changed without duplicating its record? | [Portfolio catalogue](https://github.com/Ab-rah/Digital-Portfolio/blob/HEAD/lib/projects.ts) |
| What happens when several API requests expire together? | [Storefront refresh queue](https://github.com/Ab-rah/KartZ-UI/blob/HEAD/src/lib/api.ts) |
| How do per-profile day histories differ from the current login selection? | [StreaX local state](https://github.com/Ab-rah/streak-x/blob/HEAD/app/app/page.tsx) |
| Why evaluate similarity and sentiment differently? | [Movie recommendation and review classifiers](https://github.com/Ab-rah/Movie-Recommendation-System) |
| How does async student storage differ from a separate HTTP call? | [FastAPI learning project](https://github.com/Ab-rah/FastAPI-Python) |
| Where does conversational search diverge from structured filtering? | [Hira front end](https://github.com/Ab-rah/hira-ui) and [API](https://github.com/Ab-rah/hira-backend) |

The portfolio also has a pitch extraction narrative. The model implementation was unavailable in the reviewed repositories, so this collection does not infer its training procedure or performance from the portfolio text.

# Three retrieval systems, three ways to select evidence

A question about a document, a client name and a minimum experience requirement all sound like searches. They need different definitions of a match. I used the same retrieval principles across three implementations with distinct storage and generation paths.

## Architecture

![02-enterprise-rag-pii-masking — Architecture](../docs/diagrams/02-enterprise-rag-pii-masking-1.png)

[Open full-size diagram](../docs/diagrams/02-enterprise-rag-pii-masking-1.png) · [Mermaid source](../docs/diagrams/02-enterprise-rag-pii-masking-1.mmd)

## Documents · preserve the evidence boundary

The document service separates MongoDB records from per-knowledge-base Chroma collections. PDF, spreadsheet and prose inputs use different parsing and chunking strategies. A quality filter screens chunks before indexing. Ownership and sharing determine the workspace a query can access.

An overview request needs breadth. The overview path selects document summaries and counts omitted documents. A targeted question takes a different route through vector retrieval, BM25 or hybrid ranking. Reciprocal rank fusion combines ranks across unlike scoring systems. The reranker can skip work when the candidates already fit the requested result count.

**An operational failure that can look like success.** A collection can have stored chunks but no vectors. Keyword retrieval may still return plausible text. The consistency report compares the two stores, and the query service logs missing collections. It also overlaps the initial keyword-index data load with vector search when the index is cold.

### Restoring names across streaming boundaries

The answer path creates a masking session from knowledge-base policy and applies it to both selected context and question. A substitute identifier can arrive in two model tokens. Restoring each piece independently would leave fragments on screen. The streaming restorer retains incomplete markers, while finalisation restores the complete response and schedules a cache write. Cached responses can arrive as a single text delta followed by the final result.

This boundary matters. Masking during answer generation alone does not establish that every embedding, log, cache or auxiliary model call is redacted. Review those paths separately. The React client also has distinct source, knowledge-base and provider administration views.

## Client intelligence · preserve identity through updates

The CRM path builds searchable text from source records and tracks sync progress with watermarks. It filters low-quality chunks and invalidates the keyword index when knowledge-base contents change. Entity anchors help distinguish two clients with similar names. The important test is whether an update changes the evidence for the right entity without leaving its old text searchable.

## People search · similarity before constraints

[Hira’s retrieval engine](https://github.com/Ab-rah/hira-backend/blob/HEAD/rag.py) embeds employee profiles with MiniLM and searches FAISS. The chat method defaults to five neighbours, then applies extracted constraints. A qualified sixth profile can disappear before filtering. The structured search endpoint is a useful comparison when a chat answer is unexpectedly empty.

The local Ollama path can fall back to a formatted answer. The [Next.js client](https://github.com/Ab-rah/hira-ui) separates structured searches from conversational requests. This implementation does not require the document platform’s MongoDB or Chroma collections.

## How I would evaluate the three paths

| Test | Evidence to inspect |
| --- | --- |
| Revoke a shared knowledge base after a cached answer | Answer, citations and history all respect current access |
| Rename one of two similar clients | The updated record owns the new evidence and stale text disappears |
| Put a qualified candidate just outside the nearest five | Compare structured search with chat at two retrieval depths |
| Split a masking marker across chunks | Concatenated visible text agrees with the final restored message |

[Back to all case studies](../README.md)

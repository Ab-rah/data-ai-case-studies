# Compiling web extraction from field provenance

A value alone tells a downstream consumer what the extractor found. A value with its origin and locator also tells the next run how to find it again.

## Architecture

![05-web-extraction-platform — Architecture](../docs/diagrams/05-web-extraction-platform-1.png)

[Open full-size diagram](../docs/diagrams/05-web-extraction-platform-1.png) · [Mermaid source](../docs/diagrams/05-web-extraction-platform-1.mmd)

## What gets compiled

The pipeline looks for structured payloads before inferring values from rendered text. A schema vocabulary maps variant field names. Each reusable locator becomes an accessor. For a list of records the plan also stores where the collection begins, so each accessor can be evaluated relative to a row. Plans support JSON round-tripping and standalone Python export.

## Coverage and drift are different measurements

**Compilation coverage** divides the number of accessors by the sum of accessors and fields that could not be compiled. A plan with eight accessors and two unresolved fields has 80% coverage. Only a plan with no unresolved fields qualifies for the model-free path. Capture, processing and storage still cost resources.

**Replay verification** asks how many expected fields were populated on a fresh snapshot. The verifier defaults to 70%. For collections it takes the union of populated keys across rows. A field present in only one row can count as present for the batch. That makes this a useful structural alarm and a weak measure of row completeness.

## A failure that passes the structural check

Suppose a page moves its regular price into the old sale-price location. The accessor still returns a number. Presence checks pass even though the meaning changed. My next check would compare labelled snapshots, types, units and per-row completeness. The plan cache tracks failures and supports retirement after repeated misses.

The broader system includes structural novelty checks for crawling, an asynchronous Python pipeline, a FastAPI surface, MCP tools and offline fixtures. For regression testing, change one field name in an authorised fixture and compare the reported missing fields with the expected change.

[Back to all case studies](../README.md)

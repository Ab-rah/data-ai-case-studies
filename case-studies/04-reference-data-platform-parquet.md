# Reference Data Platform — Stored Files to Columnar Parquet

*A full-scale migration converting ~2 GB of stored files into columnar
Parquet for faster search and API serving — architected through deployment —
and the ingestion pipelines that feed it.*

## Problem

Reference data arrives the unglamorous way: files over FTP/SFTP, scraped
pages, API pulls, delimited text drops. Over time that becomes gigabytes of
stored files that are slow to search, painful to query across dates, and
awkward to serve through an API. Every new question — "show me this entity
across these dates", "what changed this month" — meant re-reading raw files
or building another one-off script.

The platform needed three things: reliable ingestion that doesn't silently
miss files, a storage format built for analytical search, and a serving
layer on top.

## My role

I architected and built this end to end: the rule-driven ingestion
pipelines, the file-to-Parquet conversion and lake layout, the query layer,
and the API/portal serving surface — through to deployment. This sits on
several years of building data pipelines from scraping through delivery via
SFTP, APIs and databases.

## Architecture

```mermaid
flowchart LR
    subgraph Ingestion
        FTP[(FTP / SFTP drops)] --> FETCH[Rule-driven fetcher<br/>per-folder rules · latest-file<br/>selection · stability checks]
        WEB[Web sources] --> SCRAPE[Scraping layer<br/>browser + API scrapers]
        APIS[External APIs] --> PULL[API ingestion]
        FETCH --> RETRY[Retry & attempt tracking<br/>missed/partial files reprocessed]
    end
    FETCH --> CONV[Delimited files → Parquet<br/>header & column configuration]
    SCRAPE --> CONV
    PULL --> CONV
    CONV --> LAKE[(Partitioned Parquet lake<br/>~2 GB migrated)]
    LAKE --> QUERY[DuckDB query layer<br/>single-day · range ·<br/>entity-across-dates search]
    QUERY --> SERVE[API serving +<br/>search portal]
    FETCH --> MAIL[Status & alert reporting]
    RETRY --> FETCH
```

## Key design decisions & trade-offs

- **Parquet as the storage contract.** Converting ~2 GB of stored files to
  columnar Parquet turned "search the archive" from a file-reading exercise
  into a query. Columnar layout with partitioning means analytical queries
  read only the columns and partitions they need. The trade-off is a
  conversion step and schema discipline up front — paid once, benefited
  from on every query.
- **DuckDB over the lake, not a warehouse.** An embedded analytical engine
  querying partitioned Parquet directly gives fast search and API-ready
  query functions without standing up and operating a separate warehouse.
  Right-sized for this data volume; the layout stays portable if that ever
  changes.
- **Rule-driven fetching with stability checks.** Each source folder has
  declarative rules (patterns, latest-file selection), and files are
  checked for stability before download so a half-written file is never
  ingested as if complete. Declarative rules mean new sources are
  configuration, not new code.
- **Retries as state, not hope.** Attempt counters, last-run dates and
  retry lists are persisted, so missed or partial files are reprocessed
  automatically and visibly. In file-based ingestion, the failures you
  don't track are the ones that become missing data.
- **Shared toolkit underneath.** Scraping (browser and API), tabular data
  handling across CSV/XLSX/JSON/Parquet, SFTP transfer, email notification
  and logging live in one reusable Python toolkit that the individual
  pipelines compose, instead of each bot reinventing them.
- **Reporting as part of the pipeline.** Per-table success/alert summaries
  go out by email as part of the run. A pipeline nobody hears from is a
  pipeline nobody trusts.

## Tech stack

Python · pandas · PyArrow / Parquet · DuckDB · FTP/SFTP (Paramiko) ·
Selenium & Playwright scraping · requests-based API ingestion · email
alerting · API + web portal serving layer

## Outcomes

Historical reference data that lived as stored files is now a partitioned
Parquet lake that can be searched across dates and entities and served
through an API, instead of being re-read file by file. Ingestion is
rule-driven with tracked retries, so new sources onboard as configuration
and missed files surface instead of disappearing.

## What I'd do next

- Formalise data contracts per source (schema versions, validation gates)
  so upstream format drift fails loudly at ingestion, not at query time.
- Add data-quality reporting over the lake — completeness and change
  detection per partition — building on the existing status reporting.
- Package the shared toolkit properly (manifest, examples, tests) so other
  pipelines can depend on it as a library rather than by convention.

# Reference-Data Platform — Daily Files to Subscription APIs

*A financial reference-data platform ingesting ~25 daily file offerings
(largest ~2 GB/day), migrating them into a partitioned Parquet lake as a
separate service, and serving each offering to subscribed clients through
an authenticated API — architected and built end to end, through
deployment.*

## Problem

Financial reference data — the golden-source record of tradable
instruments, their identifiers, attributes and lifecycle events — is sold
as daily file **offerings**: one file per data product per day, delivered
over FTP. Subscribers either load the files themselves or consume them
through APIs. Data quality is the product: a wrong attribute, a missed
delisting or a stale series breaks client systems downstream.

That creates three engineering problems at once. **Ingestion** must never
silently miss a file or ingest a half-uploaded one. **Storage** must make
~25 offerings a day — the largest ~2 GB/day — searchable across dates and
entities without re-reading raw delimited files for every question.
**Serving** must give each subscribed client API access to the offerings
they pay for, with the data-quality reporting that makes the data
trustworthy.

## My role

I architected and built the platform end to end: the rule-driven ingestion
and migration service, the Parquet lake layout and query layer, the
authenticated subscription API, and the operations portal — through to
deployment. It sits on several years of building data pipelines from
scraping through delivery via SFTP, APIs and databases.

## Architecture

```mermaid
flowchart LR
    subgraph Sources["Daily vendor/exchange files"]
        FTP[(FTP folders<br/>~25 offerings/day<br/>largest ~2 GB/day)]
    end
    subgraph ETL["Migration service — Python"]
        FETCH[Rule-driven fetcher<br/>per-folder regex rules<br/>dated-file selection<br/>file-stability check]
        TRACK[Retry + attempt trackers<br/>missed/partial reprocessing]
        CONV[Shared converter<br/>process_daily_file(offering, …)<br/>column config per offering]
        FETCH --> CONV
        FETCH --> TRACK
    end
    subgraph Lake["Parquet data lake"]
        PQ[(Hive-partitioned Parquet<br/>offering / year= / date=<br/>one offering also by symbol)]
        DQ[DuckDB query layer<br/>shared functions,<br/>offering parameter]
        PQ --> DQ
    end
    subgraph Serving["Subscription serving"]
        API[ASP.NET Core API<br/>Identity + JWT + API keys]
        MYSQL[(MySQL reporting data)]
        PORTAL[Next.js portal<br/>series search · DQ reports<br/>historical API explorer · admin]
        API --> MYSQL
        PORTAL --> API
    end
    FTP --> FETCH
    CONV --> PQ
    DQ -. API-ready query functions / CSV export .-> API
    FETCH --> MAIL[Status & alert emails]
    CLIENTS[Subscribed clients<br/>per-client API access] --> API
```

## Key design decisions & trade-offs

- **Migration as a separate service.** Converting delimited daily files to
  Parquet is its own Python service, decoupled from serving. Ingestion
  failures, retries and format changes are contained there; the API and
  portal never care what the raw files looked like. The trade-off is one
  more service to operate — worth it when the input side is other people's
  files on other people's schedules.
- **One config-driven converter for every offering.** A single shared
  function, `process_daily_file(offering, …)`, converts all ~25 offerings.
  Per-offering differences are configuration — column names, delimiter,
  header presence, unwanted header lines — loaded from a column-config
  file. Only two offerings need small special cases. Output is uniform:
  `offering/year=YYYY/date=YYYY-MM-DD/data.parquet`. Onboarding offering
  #26 is a config entry and a folder, not a new pipeline. This is the
  difference between maintaining 25 pipelines and maintaining one.
- **One query surface for every offering.** Every DuckDB query function
  takes an `offering` parameter interpolated into a single
  `read_parquet('…/{offering}/**/*.parquet', hive_partitioning=true)`
  pattern — single-day, month, year and date-range reads,
  entity-across-dates search, multi-offering union search, available
  dates/entities discovery, full-day extract and CSV export. Only the
  Parquet path changes per offering; there is no per-file query code.
- **Parquet + DuckDB, not a warehouse.** Columnar storage with Hive
  partitioning by offering/year/date gives compression and predicate
  pushdown on date and entity without running a database cluster for
  analytical scans. An embedded engine querying the lake directly is
  right-sized for this volume, and the layout stays portable if that ever
  changes.
- **Reliability engineering for daily files.** The fetcher applies
  per-folder regex rules with dated-file selection, checks file stability
  before download (never ingest a half-uploaded ~2 GB file), and persists
  retry/attempt trackers so missed or partial files are reprocessed
  automatically and visibly. Status and alert emails are part of the run —
  a pipeline nobody hears from is a pipeline nobody trusts.
- **Data quality as a feature.** The portal and API expose DQ reports —
  invalid styles, expired strikes, orphan deliverables, potentially missed
  delistings, active vendor data — because in reference data, the checks
  are what clients are actually buying confidence in.
- **Subscription-grade access control.** Identity + JWT for portal users,
  per-user API keys for programmatic client access, role-gated admin, and
  paginated historical/reporting endpoints per offering. Each offering is
  served as an API subscription per client, not as a file dump.

**Honest boundary:** the config-driven claim covers the ingestion,
migration and Parquet query layers in full — one converter and one query
surface across all offerings. In the API layer, the historical/reporting
endpoints share the auth, pagination and access pattern but are written
per offering over the reporting store; they are not literally one generic
function. The DuckDB layer is built as API-ready query functions, so
fronting subscription endpoints directly from the lake is the natural next
step rather than a redesign.

## Tech stack

Python · pandas · PyArrow / Apache Parquet · DuckDB · FTP/SFTP ingestion ·
C# / ASP.NET Core API (Identity, JWT, API keys, Swagger) · MySQL ·
Next.js + React + TypeScript portal · email alerting

## Outcomes

~25 daily file offerings land reliably — stability-checked, retry-tracked,
status-reported — and are migrated into a Hive-partitioned Parquet lake
that can be searched across dates and entities and served through an
authenticated subscription API, instead of being re-read file by file.
New offerings onboard as configuration, missed files surface instead of
disappearing, and data-quality reporting gives clients and operators a
shared view of whether the data can be trusted.

## What I'd do next

- Front the subscription endpoints directly from the DuckDB query layer, so
  the one-function pattern extends end to end from file to API response.
- Formalise data contracts per offering (schema versions, validation
  gates) so upstream format drift fails loudly at ingestion, not at query
  time.
- Add per-client usage metering on the API keys, and contract tests per
  offering against the column configuration.
- Move the lake to object storage with partition-pruning metrics, keeping
  the same layout and query surface.

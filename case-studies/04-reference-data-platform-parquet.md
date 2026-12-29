# Reference-Data Platform — Daily Files to Subscription APIs

*A financial reference-data platform that started as ~25 files a day sent
to customers over SFTP (largest ~2 GB/day) and became a store-and-serve
platform: a separate migration service converts each offering into a
partitioned Parquet lake, and each offering is served to subscribed
clients through an authenticated API — architected and built end to end,
through deployment. The core design idea, in both the ETL and the serving
layer, is config over code: one shared function, and only the offering's
config and Parquet path change.*

## The starting point: files over SFTP

Financial reference data — the golden-source record of tradable
instruments, their identifiers (ISIN and friends), attributes and
lifecycle events, including options series with strikes, expiries and
Greeks — is sold as daily file **offerings**: one file per data product
per day.

Originally, that is exactly how it was delivered: **~25 files a day
transferred to customers over SFTP**, the largest around **2 GB/day**.
That works until a customer asks a question the file can't answer: *show
me this ISIN / this options series across the last N dates.* Answering
that from raw files means re-reading gigabytes of delimited text per
question. Loading everything into a relational database wasn't the
answer either — at ~2 GB/day for the largest offering alone, with daily
appends across ~25 offerings, a row-store ingest becomes the bottleneck:
slow loads, bloated indexes, and analytical scans competing with
everything else.

So the requirement changed from **transfer** to **store and serve**:
keep the daily files, but store them in a format built for analytical
search, and serve each offering through an API that subscribed clients
can query — by identifier, by series, across multiple dates.

## My role

I architected and built the platform end to end: the rule-driven
ingestion and migration service, the Parquet lake layout and query
layer, the authenticated subscription API, and the operations portal —
through to deployment. It sits on several years of building data
pipelines from scraping through delivery via SFTP, APIs and databases.

## Architecture

```mermaid
flowchart LR
    subgraph Before["Before"]
        SFTP[(~25 files/day<br/>largest ~2 GB/day)] --> CUST[Customers<br/>SFTP delivery]
    end
    subgraph ETL["Migration service — Python"]
        FETCH[Rule-driven fetcher<br/>per-folder regex rules<br/>dated-file selection<br/>file-stability check]
        TRACK[Retry + attempt trackers<br/>missed/partial reprocessing]
        CONV[Shared converter<br/>process_daily_file(offering, …)<br/>per-offering config]
        FETCH --> CONV
        FETCH --> TRACK
    end
    subgraph Lake["Parquet data lake"]
        PQ[(Hive-partitioned Parquet<br/>offerings/{offering}/year=/date=<br/>one offering also by symbol)]
        DQ[DuckDB query layer<br/>shared functions,<br/>offering parameter]
        PQ --> DQ
    end
    subgraph Serving["Subscription serving — .NET"]
        API[ASP.NET Core API<br/>Identity + JWT + API keys<br/>one serving function,<br/>offering from config]
        MYSQL[(MySQL reporting data)]
        PORTAL[Next.js portal<br/>series search · DQ reports<br/>historical API explorer · admin]
        API --> MYSQL
        PORTAL --> API
    end
    SFTP --> FETCH
    CONV --> PQ
    DQ -. API-ready query functions / CSV export .-> API
    FETCH --> MAIL[Status & alert emails]
    CLIENTS[Subscribed clients<br/>per-client API access] --> API
```

## How it works

### 1. Ingestion that never silently misses a file

The fetcher is rule-driven: each source folder has configured regex
rules for picking the right dated file, a **file-stability check**
(size stops changing) before download so a half-uploaded ~2 GB file is
never ingested, and persisted **retry/attempt trackers** so missed or
partial files are reprocessed automatically and visibly. Status and
alert emails are part of every run — a pipeline nobody hears from is a
pipeline nobody trusts.

### 2. ETL: one converter, config per offering

Migration to Parquet is a **separate service**, decoupled from serving:
ingestion failures, retries and format changes are contained there, and
the API never cares what the raw files looked like.

There is exactly **one converter function** for all ~25 offerings.
Everything that differs between offerings is configuration:

```jsonc
// Illustrative, sanitised — shape of the per-offering config
{
  "offerings": {
    "isin-reference": {
      "delimiter": "|",
      "hasHeader": true,
      "columns": ["isin", "symbol", "exchange", "currency", "status"],
      "skipHeaderLines": 0
    },
    "options-eod": {
      "delimiter": ",",
      "hasHeader": true,
      "columns": ["symbol", "expiry", "strike", "optionType", "close", "greeks"],
      "skipHeaderLines": 1
    }
    // …one entry per offering; no per-offering code
  }
}
```

```python
# Illustrative, sanitised
def process_daily_file(offering_name, file_path, config, lake_root):
    cfg = config["offerings"][offering_name]          # config, not code
    df = read_delimited(file_path,
                        delimiter=cfg["delimiter"],
                        columns=cfg["columns"],
                        skip=cfg["skipHeaderLines"])
    out = f"{lake_root}/offerings/{offering_name}/year={y}/date={d}/data.parquet"
    write_parquet(df, out)                            # Hive-partitioned layout
```

Only two offerings need small special cases (trailing-delimiter
cleanup; extra symbol-level partitioning for one offering). Onboarding
offering #26 is a config entry and a folder — not a new pipeline. That
is the difference between maintaining 25 pipelines and maintaining one.

### 3. Storage: Parquet lake, searched with DuckDB

Converted files land in a **Hive-partitioned Parquet lake**:
`offerings/{offering}/year=YYYY/date=YYYY-MM-DD/data.parquet`.
Columnar storage gives compression plus predicate pushdown on date and
identifier, so a search for one ISIN or one options series **across
multiple dates** only reads the relevant partitions and columns instead
of whole daily files. In practice these multi-date searches come back
**within about a second** — no database cluster, just an embedded
engine (DuckDB) querying the lake directly. That is right-sized for
this volume, and the layout stays portable if that ever changes.

The query layer follows the same pattern as the converter: every query
function takes an `offering` parameter interpolated into a single
`read_parquet('offerings/{offering}/**/*.parquet', hive_partitioning=true)`
pattern — single-day, month, year and date-range reads,
entity-across-dates search, multi-offering union search, available
dates/entities discovery, full-day extract and CSV export. Only the
Parquet path changes per offering; there is no per-file query code.

### 4. Serving: one .NET function, offering from config

On the serving side, each offering is an **API subscription per
client**: Identity + JWT for portal users, per-user API keys for
programmatic access, role-gated admin, paginated responses. The
serving function is shared — the offering (and therefore the Parquet
path / reporting source) comes from configuration, so adding an
offering to the API is a config entry plus, at most, minimal code:

```csharp
// Simplified, illustrative snippet — generic names/paths, not production code.
// The point: one function serves every offering; only the path changes.
public async Task<IResult> GetOfferingData(
    string offering, DateOnly from, DateOnly to, string? isin)
{
    var cfg = _offerings[offering];                    // config lookup, no branching per offering
    var path = $"offerings/{offering}/**/*.parquet";   // only this changes per offering

    var sql = $"""
        SELECT * FROM read_parquet('{path}', hive_partitioning = true)
        WHERE date BETWEEN '{from:yyyy-MM-dd}' AND '{to:yyyy-MM-dd}'
        {(isin is null ? "" : $"AND isin = '{isin}'")}
        ORDER BY date
        LIMIT {cfg.PageSize}
        """;

    var rows = await _duckDb.QueryAsync(sql);          // multi-date search over the lake
    return Results.Ok(rows);
}
```

**Config over code, both layers:** the ETL converter, the DuckDB query
surface and the serving function are each written once. A new offering
means a config entry (columns, delimiter, header rules, page size) and
a folder in the lake — the code paths don't multiply.

**Honest boundary:** the config-driven claim covers the ingestion,
migration and Parquet query layers in full — one converter and one
query surface across all offerings, verified in code. In the current
API layer, some historical/reporting endpoints share the auth,
pagination and access pattern but are written per offering over the
reporting store; the snippet above is a simplified illustration of the
shared-function serving pattern the DuckDB layer is built for
("API-ready query functions"), and fronting subscription endpoints
directly from the lake is the natural next step rather than a redesign.

### 5. Data quality as a feature

In reference data, quality *is* the product: a wrong strike, a missed
delisting or a stale series breaks client systems downstream. The
portal and API expose DQ reports — invalid styles, expired strikes,
orphan deliverables, potentially missed delistings, active vendor
data — because the checks are what clients are actually buying
confidence in.

## Walkthrough outline (5 minutes)

1. **Problem (30s):** What reference data is — ISINs, options series,
   identifiers and lifecycle. ~25 offerings/day, largest ~2 GB/day,
   originally just SFTP'd to customers as files.
2. **Constraint (45s):** Files can't answer "this ISIN across N dates";
   loading ~2 GB/day into a row-store DB makes ingest the bottleneck.
   Requirement became store + serve via API.
3. **Design (90s):** Walk the diagram — rule-driven fetcher with
   stability checks and retry trackers → separate migration service →
   Hive-partitioned Parquet lake → DuckDB query layer → .NET
   subscription API (JWT + per-client API keys) → Next.js portal with
   DQ reports. Why migration is its own service.
4. **The config pattern (90s):** Show the per-offering config and
   `process_daily_file(offering, …)`; then the `{offering}`
   `read_parquet` pattern and the shared .NET serving function. Only
   the path changes. Adding offering #26 live, in words: config +
   folder, zero new pipelines.
5. **Result (45s):** Multi-date ISIN/series search within about a
   second over the lake; missed files surface instead of disappearing;
   DQ reports give clients and operators a shared view of trust.
   Next: front endpoints directly from DuckDB, data contracts per
   offering, per-client usage metering.

## Tech stack

Python · pandas · PyArrow / Apache Parquet · DuckDB · FTP/SFTP ingestion ·
C# / ASP.NET Core API (Identity, JWT, API keys, Swagger) · MySQL ·
Next.js + React + TypeScript portal · email alerting

## Outcomes

What started as ~25 daily SFTP file transfers (largest ~2 GB/day) is
now a store-and-serve platform: files land reliably —
stability-checked, retry-tracked, status-reported — are migrated into
a partitioned Parquet lake searchable across dates and identifiers
within about a second, and are served through an authenticated
subscription API instead of being re-read file by file. New offerings
onboard as configuration, and data-quality reporting gives clients and
operators a shared view of whether the data can be trusted.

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

# Daily reference files, Parquet partitions and subscription APIs

The original project account describes approximately 25 daily offerings, with the largest around 2 GB. Those figures describe operating context. The code shows how files are selected, converted and queried, and how a separate web API serves reports.

## Architecture

![04-reference-data-platform-parquet — Architecture](../docs/diagrams/04-reference-data-platform-parquet-1.png)

[Open full-size diagram](../docs/diagrams/04-reference-data-platform-parquet-1.png) · [Mermaid source](../docs/diagrams/04-reference-data-platform-parquet-1.mmd)

## Two delivery paths

The original distribution process supplied files over SFTP. In the reviewed ingestion scripts the downloader uses FTP. The analytics helpers read Parquet through DuckDB. The ASP.NET historical controller calls MySQL stored procedures. These are separate paths in the available code. A direct production connection from that controller to the Parquet lake is not established.

## Recovering a missed delivery

The fetcher inspects dated files and samples remote size before download. One implementation waits five seconds between observations. An unchanged size helps avoid a transfer in progress, but a stalled upload can also appear stable. The retry list carries partial files forward and removes successful entries. Attempt tracking lets subsequent runs focus on previously missed folders.

## The partition is the replay unit

The daily converter reads delimited text into a data frame and writes a dictionary-encoded, Snappy-compressed Arrow table. A representative output path is `offering/year=2025/date=20250604/data.parquet`. The file date determines the partition. Reprocessing a day targets the same filename. A stable name alone provides no atomic publication guarantee.

DuckDB reads the Hive-style directories and can filter by day, month, year or symbol across dates. Selecting the needed columns and dates reduces the data a historical lookup needs to consider. The scripts also explore cross-offering searches and CSV export. Where an identifier can start with zero, verify the input type before inferring a numeric column.

## Serving and quality controls

The portal exposes series search, historical exploration and quality reports. The API separates authentication, subscriptions and report logic. For a missing instrument I would check the source date, partition, query filters and client entitlement separately. An empty response can arise at any of those stages.

**Replay exercise.** Process a two-day fixture over a year boundary. Correct one row and rerun just that date. Reconcile identifiers, duplicate keys and totals with the source. Inspect the API result separately against its database fixture.

**Implementation** · Python, pandas, PyArrow, DuckDB, ASP.NET Core, MySQL, Next.js and TypeScript.

[Back to all case studies](../README.md)

# Agentic monitoring kit · design and evidence

The monitoring kit describes an in-progress design for combining operational checks into a process report. The reviewed projects contain several of the checks independently. A single deployed agent coordinating all four source types could not be verified.

## Architecture

![03-agentic-monitoring — Architecture](../docs/diagrams/03-agentic-monitoring-1.png)

[Open full-size diagram](../docs/diagrams/03-agentic-monitoring-1.png) · [Mermaid source](../docs/diagrams/03-agentic-monitoring-1.mmd)

## The incident worth designing around

A daily file is late. An operator needs to know whether the producer missed the delivery, a transfer is still in progress, or a conversion failed after arrival. A single red status conceals those differences. The proposed report should identify the source, expected time window, observed value, evidence and last successful checkpoint.

## Checks already implemented in separate projects

| Existing mechanism | What it can establish | What remains uncertain |
| --- | --- | --- |
| File-size sampling and persisted retry lists | A transfer changed size or needs another attempt | A stable file may still be incomplete |
| Document chunk and vector consistency report | Stored text exists without a corresponding vector collection | Retrieval quality still needs labelled questions |
| Crop manifest and confidence reasons | A specific boundary is suspect and can be reviewed | The cause may be upstream page splitting |
| Query timing and model usage records | A request was slow or incurred model usage | The trace alone does not prove the answer was correct |

## Proposed reporting contract

Keep the check deterministic where possible. Record the time, source, expected condition and observation before summarising. A reporting agent could group repeated failures and explain their impact. A missing signal must remain unknown. A successful check requires a fresh observation.

For a dry run, withhold a daily file, then supply it late. A useful report should retain the initial failure, show the successful retry and avoid counting the incident twice. Automatic remediation, shared scheduling and an integrated agent runtime remain outside the verified scope.

[Back to all case studies](../README.md)

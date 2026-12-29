# Operational automation from source to delivery

A downloaded file, a parsed event and a delivered report are three different results. Across a collection of independent jobs, the engineering challenge is keeping enough evidence to tell them apart.

## Architecture

![10-automation-evidence — Architecture](../docs/diagrams/10-automation-evidence-1.png)

[Open full-size diagram](../docs/diagrams/10-automation-evidence-1.png) · [Mermaid source](../docs/diagrams/10-automation-evidence-1.mmd)

## Three independent failure modes

**Mail ingestion.** The [attachment extractor](https://github.com/Ab-rah/E-Mail-Extractor) filters unread messages by date, subject and processing label. Saving a file and updating a mailbox label are distinct operations. A rerun after a label failure can rediscover a saved attachment.

**Market reference data.** Futures jobs construct contract symbols from expiry information. A year boundary is a more revealing fixture than an ordinary mid-year contract. Index monitoring compares membership snapshots. Reordering the same rows should not create a change. Regulatory filing analysis identifies corporate-action text and looks nearby for an effective date, which can differ from the publication date.

**Human-facing delivery.** Some jobs publish workbooks through file transfer or send status emails. A team-chat integration routes command and form events to lookup activities and templates. The transport changes what counts as success. Rendering a reply, writing a file and confirming delivery require separate evidence.

## What to reuse

The source adapters, tabular transformations, logging and delivery helpers are useful independently. The repositories include separate script generations rather than a single orchestrated runtime. My preferred regression set uses a saved filing with two dates, two reordered constituent lists and a previously processed message. External delivery stays disabled while comparing results.

[Back to all case studies](../README.md)

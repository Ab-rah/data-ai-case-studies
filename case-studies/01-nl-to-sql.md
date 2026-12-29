# Permission-scoped natural language to SQL

A department user wants to ask a question twice in different words. The useful thing to reuse is the query. The rows may have changed since the last request.

## Architecture

![01-nl-to-sql — Architecture](../docs/diagrams/01-nl-to-sql-1.png)

[Open full-size diagram](../docs/diagrams/01-nl-to-sql-1.png) · [Mermaid source](../docs/diagrams/01-nl-to-sql-1.mmd)

## From a sentence to a small schema

I built the FastAPI question handler around a sequence of decisions. It validates the request before embedding, normalises the question, derives keywords and looks up the department’s allowed tables. The ranker combines embedding similarity with evidence from summaries, column names, example intents, table relationships and name similarity. The handler requests the top two tables and loads their metadata before looking for a cached query.

That small context keeps unrelated schemas out of the prompt. It also creates a recall limit. A question requiring three tables can lose a necessary relationship before generation. I would inspect the selected tables before changing the prompt.

## What the cache saves

The semantic lookup uses the question, department and metadata context. The handler sets a candidate threshold of 0.65. It can reuse stored SQL and follow-up suggestions. On a miss, the generation service builds SQL using the available metadata. Both paths call the same validator before the asynchronous database wrapper runs the query.

Consider a headcount question immediately after a transfer. Reusing yesterday’s SQL can still return today’s count. Reusing yesterday’s answer would miss the transfer. There is a second risk when a similar question changes a date or filter. The current hit path reads stored SQL directly, so I would test changed literals separately from paraphrases.

## Controls and observability

The validator checks table access and configurable SQL rules. Limiting the prompt alone cannot enforce permissions. Deployment still needs a trustworthy department identity and appropriately restricted database credentials. The code cannot certify the grants on a running database.

The service records usage, elapsed time and cache status. The React client presents results, charts and exports, while administrators can manage metadata, model settings and access rules. For diagnosis I separate input rejection, retrieval misses, policy rejection and execution errors. Each requires a different fix.

**Regression test to add.** Warm the cache, revoke a table grant, then repeat the question. Check that the database receives no forbidden query. Repeat with an allowed table after changing one row and verify that the new value appears.

**Implementation** · FastAPI, Pydantic, ChromaDB, MySQL, Python language processing, hosted generation, React and TypeScript.

[Back to all case studies](../README.md)

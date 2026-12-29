# When a support answer promises too much

“Helmets are free and locks are included.” A policy may support the first promise and say nothing about the second. The [policy checker](https://github.com/Ab-rah/policy-claim-checker) returns one decision and source excerpt per claim.

## Architecture

![08-policy-claim-checking — Architecture](../docs/diagrams/08-policy-claim-checking-1.png)

[Open full-size diagram](../docs/diagrams/08-policy-claim-checking-1.png) · [Mermaid source](../docs/diagrams/08-policy-claim-checking-1.mmd)

## A deterministic first pass

The [rules](https://github.com/Ab-rah/policy-claim-checker/blob/main/checker.py) normalise small variations, preserve shared conditions and recognise direct negation or changed fixed prices. Phrase similarity can select an excerpt without changing the verdict. That distinction prevents a related sentence from being treated as proof.

## An optional model pass

Only unresolved claims trigger [semantic checking](https://github.com/Ab-rah/policy-claim-checker/blob/main/semantic.py). The implementation deduplicates policy statements and compares normalised MiniLM vectors. It takes up to three candidates scoring at least 0.38. A DeBERTa inference model evaluates the premise and claim. Neutral results and scores below 0.85 cannot promote a claim.

Compatibility checks guard quantities, conditions and certainty. Opposing decisive passages leave a claim unresolved. An overlong pair goes to review instead of dropping a qualifier at the end. Model loading is lazy and cached, keeping the default path usable without model dependencies.

## Evaluate mistakes by consequence

The Streamlit comparison view displays source excerpts and supports JSON download. The [benchmark](https://github.com/Ab-rah/policy-claim-checker/blob/main/benchmark.py) checks the complete ordered verdict list and counts false approvals. A paraphrase recovered by the model is useful only if a newly introduced restriction does not slip through. The examples are small behavioural tests, not a production accuracy estimate.

[Back to all case studies](../README.md)

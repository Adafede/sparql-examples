# 0001. Flatten example directories to one category level

## Context

`sparql-examples-utils` (`v2.0.24`) `test` discovers example files only one directory level beneath `examples/` (`examples/<Category>/*.ttl`). Four examples stored two levels deep under `examples/Scholarly/Articles/` and `examples/Scholarly/Authors/` were silently skipped by CI (`139` tests instead of `163`). In addition, `wd_scholarly_authors_topics.ttl` declared a bespoke `PREFIX target:` absent from `examples/prefixes.ttl`, and `wd_scholarly_articles_topic.ttl` declared an unused `@prefix spex:`.

## Decision

Move all four scholarly examples directly into `examples/Scholarly/`, update their `ex:` namespaces to `<https://adafede.github.io/sparql-examples/examples/Scholarly/>`, remove the unused `spex:` prefix, and replace `target:` with `wd:Q97455964` using the standard `wd:` prefix.

## Consequences

- `sparql-examples-utils test` validates all 27 examples (`163/163` tests).
- Example filenames (`wd_scholarly_articles_*` and `wd_scholarly_authors_*`) preserve the topic distinction without nested directories.

## Alternatives rejected

- Wrapping `check.yml` with a custom loop over subdirectories: rejected because `sparql-examples-utils` `convert` and upstream `sib-swiss/sparql-examples-template` conventions both expect single-level categories.

---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this repository were not written down, so the reasons behind the current design are hard to recover. The repository has no build step, one folder per lesson and no server. A new contributor can see the result in the files but not the reasons for it. How should decisions be recorded so that they stay next to the code and are easy to review?

## Decision Drivers

* Decisions must live in the repository, next to the code they describe
* A record must show the options and trade-offs, not only the result
* Writing a record should need only a text editor and git

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, is reviewed with the code in the same commit (or pull request) as the code change, and has a known structure that records options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

A change that alters the structure or a decision includes a new ADR in the same commit (or pull request). The [ADR index](README.md) lists every record, and [arc42 section 9](../02-arc42/09-architecture-decisions.md) links them.

## More Information

This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`, which the earlier layout held in `docs/adr/`. Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `docs/04-adr/README.md`, `ARCHITECTURE.md`, `README.md`, git commit `a23aacc`, which first adds the records. The original reasoning was not recorded; points marked (inferred) are reconstructed.

MADR: https://adr.github.io/madr/

# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is the date this record was written.

## Context

The repository has grown over several lessons and projects. Some choices are visible only in the code, such as no build step and one folder per lesson. A new contributor cannot see why these choices were made. The repository has no decision log before this one.

## Decision

We record architecture decisions as short Nygard-style ADRs in `docs/adr/`. Each file is named with a four-digit number and a kebab-case title, and the index is in [README.md](README.md).

## Alternatives Considered

### Alternative 1: Keep decisions in the README only
- **Pros**: One file to read. No new folder.
- **Cons**: The README is for learners. It has no room for the reasons behind a choice, and no way to mark a decision as superseded.
- **Why not**: (inferred) The README already covers how to use the repository. Decisions need their own format.

### Alternative 2: Use an issue tracker
- **Pros**: Discussion and history are kept with the project.
- **Cons**: Decisions are not versioned with the code. They can be lost when an issue is closed.
- **Why not**: (inferred) The repository is kept in git. Decisions should live next to the code they describe.

## Consequences

### Positive
- New decisions have a fixed place and format.
- Reviewers can see why the repository is shaped as it is.

### Negative
- Each decision needs an extra file and an index row.

### Risks
- Records can go stale if contributors do not update them. The docs-as-code rules in [docs/README.md](../README.md) say that code and docs change together.

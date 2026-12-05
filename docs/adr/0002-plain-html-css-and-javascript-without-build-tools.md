# ADR-0002: Plain HTML, CSS and JavaScript without build tools

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

The repository teaches HTML, CSS and JavaScript. Its README tells learners to open a page in a browser, and it lists Node.js as optional. The root has no package.json file, no bundler config and no framework imports. `ARCHITECTURE.md` records the same observation.

## Decision

We use plain HTML, CSS and vanilla JavaScript. We use no framework and no build step. Each page is a file that the browser runs as it is.

## Alternatives Considered

### Alternative 1: A framework with a build tool, such as React with Vite
- **Pros**: Components and a module system. Closer to how many real projects are built.
- **Cons**: Needs Node.js, an install step and a build step before a learner can see anything.
- **Why not**: (inferred) The first lessons teach the browser platform itself. A build step would hide it.

### Alternative 2: jQuery
- **Pros**: Shorter DOM code. `DOM /05_Event/Events.html` mentions a "jQuery approach" in a comment.
- **Cons**: A library to load. Modern DOM APIs cover the same lessons.
- **Why not**: (inferred) The DOM lessons teach the standard API. No jQuery code is used.

## Consequences

### Positive
- A learner needs only a browser to run any page.
- No dependency updates to manage.

### Negative
- No modules or shared components. Common code is copied between pages.

### Risks
- Without a build step, nothing checks the pages automatically. Broken links and missing files went unnoticed (see [R-02 to R-05 in the risks section](../architecture/11-risks-and-technical-debt.md)).

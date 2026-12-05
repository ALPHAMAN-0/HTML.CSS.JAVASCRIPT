---
status: accepted
date: 2026-01-20
decision-makers: project maintainers
---

# Plain HTML, CSS and JavaScript without build tools

## Context and Problem Statement

The repository teaches HTML, CSS and JavaScript. Its README tells learners to open a page in a browser and lists Node.js as optional. The repository root holds no package manifest, no bundler configuration and no framework import. Which technology and build approach should the lesson pages use?

## Decision Drivers

* A learner needs only a browser to run a lesson
* The first lessons teach the browser platform itself
* No dependency updates should need managing

## Considered Options

* Plain HTML, CSS and vanilla JavaScript, with no build step
* A framework with a build tool, such as React with Vite (inferred)
* jQuery (inferred)

## Decision Outcome

Chosen option: "Plain HTML, CSS and vanilla JavaScript, with no build step", because each page is a file that the browser runs as it is, and the DOM lessons show the standard API without a library in between.

### Consequences

* Good, because a learner needs only a browser to run any page.
* Good, because there are no dependencies to update.
* Bad, because there are no modules or shared components, so common code is copied between pages.
* Bad, because nothing checks the pages automatically, so broken links and missing files go unnoticed. See [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), items R-02 to R-05.

### Confirmation

`git ls-files` lists no `package.json`, lock file or build configuration at the repository root. The only manifest is `.vscode/package.json`, which holds an editor run script and is not a build file. A new root manifest or build file would change this decision and needs a new ADR.

## Pros and Cons of the Options

### A framework with a build tool, such as React with Vite (inferred)

* Good, because it has components and a module system, as many real projects use.
* Bad, because it needs Node.js, an install step and a build step before a learner sees a page.

### jQuery

* Good, because it shortens DOM code. `DOM /05_Event/Events.html` mentions a "jQuery approach" in a comment.
* Bad, because it adds a library to load, and the modern DOM APIs cover the same lessons (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. The date is the first commit of the repository (`a7b988f`, 2026-01-20), which has no root manifest. Evidence: `README.md`, `ARCHITECTURE.md`, `.vscode/package.json`, `DOM /05_Event/Events.html`. The original reasoning was not recorded; points marked (inferred) are reconstructed.

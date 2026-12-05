# 1. Introduction and goals

This section says what the repository is for, what it must do for its readers and which quality goals matter most.

## Requirements overview

The repository is a learning collection of static HTML, CSS and JavaScript pages. The full list of requirements, with IDs, is in the [RTM](../05-rtm/README.md). The key features are:

- **JavaScript basics** in six day folders, `JavaScript Introduction/Day 0` to `Day 5` (FR-02, FR-16).
- **DOM lessons**: fourteen numbered folders on selectors, events, async code, promises, objects, prototypes and closures (FR-03 to FR-10).
- **API examples**: GET requests to public APIs with XMLHttpRequest, fetch and promises (FR-06).
- **Mini projects** in `95+Projects/`: a price range slider (FR-11) and a GitHub profile search page (FR-12, not finished).
- **A video player demo** that plays an HLS stream (FR-14).
- **University lab pages** with form controls for practice (FR-01, FR-15).

## Quality goals

The README names no quality goals. The goals below are inferred from the shape of the repository (inferred). They are listed in priority order.

| Priority | Quality goal | Motivation | Related requirements |
|----------|--------------|------------|----------------------|
| 1 | Learnability (inferred) | Lessons are small, numbered and read in order. | [NFR-03](../05-rtm/README.md#non-functional-requirements) |
| 2 | Zero setup (inferred) | A learner opens an HTML file in a browser. No install or build step is needed. | [NFR-01](../05-rtm/README.md#non-functional-requirements), [NFR-02](../05-rtm/README.md#non-functional-requirements) |
| 3 | Working examples (inferred) | Each example should load its own assets and run as its comments say. Several do not yet. | FR-04, FR-11, FR-12, FR-13, FR-15 in the [RTM](../05-rtm/README.md) |

## Stakeholders

| Role | Expectation |
|------|-------------|
| Repository maintainer | Keeps the lessons correct, current and easy to extend. |
| Learner | Opens an example, runs it and reads the commented code. |
| Reviewer of these docs | Checks that the docs match the code. |

Related: [2. Architecture constraints](02-architecture-constraints.md), [10. Quality requirements](10-quality-requirements.md).

**Evidence:** `README.md`, `ARCHITECTURE.md`, `Instruction.md`, `DOM /14_Lixcal Schope and Closure/closure.html`, `95+Projects/Github Profile Search/script.js`

# arc42: architecture of the HTML.CSS.JAVASCRIPT repository

The HTML.CSS.JAVASCRIPT repository is a learning collection. It holds small HTML, CSS and JavaScript pages that cover the web basics, the DOM, asynchronous code and object patterns, plus mini projects, university lab pages and one video demo. It has no server, no build step and no shared code. A learner opens a page in a browser. Several pages call public web APIs, and one page loads a video player from a CDN. The diagrams are in the [C4 model](../03-c4-model/README.md), and the decisions are in the [ADR index](../04-adr/README.md).

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | A learning collection of static pages. Goals: learnability, zero setup, working examples |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Browser only, no build tools, some pages need network, public repository |
| 3 | [Context and scope](03-context-and-scope.md) | Learners and maintainers; five public services that pages call; no keys |
| 4 | [Solution strategy](04-solution-strategy.md) | Plain HTML, CSS and JavaScript; one folder per lesson; public APIs without keys |
| 5 | [Building block view](05-building-block-view.md) | Eight top-level folder blocks, each a set of standalone pages |
| 6 | [Runtime view](06-runtime-view.md) | Four runtime scenarios: slider, XHR request, fetch on click, video playback |
| 7 | [Deployment view](07-deployment-view.md) | No hosting or CI; learners clone the repository and open files in a browser |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | No auth, no storage, basic validation, a few alerts, no tests |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Five MADR records: the records themselves, no build tools, lesson folders, public APIs, CDN player |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality scenarios inferred from the code; no measured targets |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Committed credentials, broken links and assets, unfinished search page, no tests |
| 12 | [Glossary](12-glossary.md) | Terms used in the lessons and in these docs |

## Quick tour

For a ten-minute overview, read:

1. [§1 Introduction and goals](01-introduction-and-goals.md): what the repository is for.
2. [§3 Context and scope](03-context-and-scope.md): who uses it and which outside services it calls.
3. [§4 Solution strategy](04-solution-strategy.md): why it is built this way.
4. [§5 Building block view](05-building-block-view.md): where each lesson lives.

**Evidence:** `README.md`, `ARCHITECTURE.md`, `CLAUDE.md`

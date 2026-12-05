# 4. Solution strategy

The repository is a set of independent learning pages. The strategy keeps each page simple and runnable with no setup.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Technology | Plain HTML, CSS and vanilla JavaScript. No framework, no build step. | [ADR-0002](../04-adr/0002-plain-html-css-and-javascript-without-build-tools.md) |
| Structure | One folder per lesson or project. Each folder holds its own files. No code is shared between folders. | [ADR-0003](../04-adr/0003-standalone-lesson-folders.md) |
| Data access | Browser code calls public API endpoints directly. No keys, no proxy. | [ADR-0004](../04-adr/0004-browser-calls-public-apis-without-keys.md) |
| Video playback | Video.js is loaded from a public CDN, pinned to 8.23.4, to play an HLS stream. | [ADR-0005](../04-adr/0005-video-js-from-cdn-for-hls-playback.md) |
| Decision records | MADR records in `docs/04-adr/`, one file per decision. | [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) |
| Top-level decomposition | Flat: eight top-level blocks, which do not import one another. | [arc42 §5](05-building-block-view.md), [C4 Level 2](../03-c4-model/02-container.md) |
| Deployment | No deployment step. Learners clone the repository and open the files in a browser. | [arc42 §7](07-deployment-view.md) |

## How the strategy meets the quality goals

- **Zero setup** (inferred goal 2 in [§1](01-introduction-and-goals.md)) follows from plain files and no build step. A learner needs only a browser.
- **Learnability** (goal 1) follows from one folder per lesson, numbered in learning order.
- **Working examples** (goal 3) is only partly met. Separate folders keep a broken lesson from breaking another lesson, but the same fixes must be repeated in several places, and several pages have missing files (see [§11](11-risks-and-technical-debt.md)).
- No keys in client code keeps the repository free of API secrets. The unauthenticated public APIs have rate limits (inferred).

Related: [5. Building block view](05-building-block-view.md), [9. Architecture decisions](09-architecture-decisions.md).

**Evidence:** `README.md`, `ARCHITECTURE.md`, `docs/04-adr/`, `.vscode/launch.json`

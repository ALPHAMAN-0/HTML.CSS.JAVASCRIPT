# 4. Solution strategy

The repository is a set of independent learning pages. The strategy keeps each page simple and runnable without setup.

| Area | Choice | Reason | Decision record |
|------|--------|--------|-----------------|
| Technology | Plain HTML, CSS and vanilla JavaScript. No framework, no build step. | Lets a learner open a file and run it. (inferred) | [ADR-0002](../adr/0002-plain-html-css-and-javascript-without-build-tools.md) |
| Structure | One folder per lesson or project. Each folder holds its own files. No code is shared. | Keeps each topic self-contained and in learning order. (inferred) | [ADR-0003](../adr/0003-standalone-lesson-folders.md) |
| Data access | Browser code calls public APIs directly. No keys, no proxy. | The repository has no server and no secret store. | [ADR-0004](../adr/0004-browser-calls-public-apis-without-keys.md) |
| Video playback | Video.js loaded from a public CDN, pinned to 8.23.4, playing an HLS stream. | No package manager is used to install a library. | [ADR-0005](../adr/0005-video-js-from-cdn-for-hls-playback.md) |
| Decision records | Nygard-style ADRs in `docs/adr/`. | Records why the repository is shaped this way. | [ADR-0001](../adr/0001-record-architecture-decisions.md) |

## How the strategy shapes quality

- Zero setup supports learnability. A learner needs only a browser.
- No shared code means that a broken lesson does not break another lesson. It also means that fixes are repeated in several places.
- No keys in client code keeps the repository free of API secrets. The unauthenticated public APIs have rate limits (inferred).

Related: [5. Building block view](05-building-block-view.md), [9. Architecture decisions](09-architecture-decisions.md).

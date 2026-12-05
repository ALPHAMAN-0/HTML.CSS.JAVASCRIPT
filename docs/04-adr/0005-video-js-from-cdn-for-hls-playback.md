---
status: accepted
date: 2026-02-12
decision-makers: project maintainers
---

# Video.js from a CDN for HLS playback

## Context and Problem Statement

The combined project `Projects Using HTML CSS & JavaScript/Youtube VIdeo Play/` plays an HLS stream in m3u8 format with a player library. The repository has no package manager, so a library cannot be installed the usual way. How should the page load the player?

## Decision Drivers

* No build step (see ADR-0002)
* The player version should be fixed and visible in the page
* The lesson should show a player library, not only the native video element

## Considered Options

* Load Video.js from a public CDN, pinned to version 8.23.4
* Copy the Video.js files into the repository (inferred)
* Use the native HTML5 `video` element only (inferred)
* Install Video.js with a package manager and a bundler (inferred)

## Decision Outcome

Chosen option: "Load Video.js from a public CDN, pinned to version 8.23.4", because the page needs no install step, the version is fixed in the page, and the lesson shows a player library.

### Consequences

* Good, because the video demo needs no install step.
* Good, because the CDN version is fixed in the page.
* Bad, because the page needs network access to the CDN and to the demo stream.
* Bad, because the CDN tags have no `integrity` attribute. See [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), item R-10.

### Confirmation

`Projects Using HTML CSS & JavaScript/Youtube VIdeo Play/index.html` links `https://vjs.zencdn.net/8.23.4/video-js.css` and loads `video.min.js` from the same version path with `defer`. A change to another version or host is a change to this decision.

## Pros and Cons of the Options

### Copy the Video.js files into the repository (inferred)

* Good, because it works without the CDN, and the version is fixed in the repository.
* Bad, because it adds vendor files, and updates must be copied by hand.

### Use the native HTML5 video element only (inferred)

* Good, because it needs no library.
* Bad, because native HLS support differs between browsers, and the lesson would show less.

### Install Video.js with a package manager and a bundler (inferred)

* Good, because versions are managed in a manifest.
* Bad, because it needs Node.js and a build step, which ADR-0002 rules out.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. The date is the first commit that adds the video page (`17126d0`, 2026-02-12). Evidence: `Projects Using HTML CSS & JavaScript/Youtube VIdeo Play/index.html`. Playback has not been checked by reading the code alone: the stream is a third-party resource, and the RTM marks FR-14 `Unverified`. The original reasoning was not recorded; points marked (inferred) are reconstructed.

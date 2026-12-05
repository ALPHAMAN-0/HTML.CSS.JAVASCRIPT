# ADR-0005: Video.js from a CDN for HLS playback

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

`Projects Using HTML CSS & JavaScript/Youtube VIdeo Play/index.html` plays an HLS stream in m3u8 format. The page loads the Video.js stylesheet and script from the vjs.zencdn.net CDN, pinned to version 8.23.4. The stream comes from the demo.unified-streaming.com server. The repository has no package manager, so a library would have to be copied in by hand.

## Decision

We load Video.js from a public CDN, pinned to version 8.23.4, with a stylesheet link and a deferred script tag. We play the HLS stream through a Video.js `video` element.

## Alternatives Considered

### Alternative 1: Copy the Video.js files into the repository
- **Pros**: Works without the CDN. The version is fixed in the repository.
- **Cons**: Adds vendor files to the repository. Updates must be copied by hand.
- **Why not**: (inferred) The repository has no vendor folder and no update process.

### Alternative 2: Use the native HTML5 video element only
- **Pros**: No library. Some browsers play HLS natively.
- **Cons**: Native HLS support differs between browsers (inferred). The lesson would show less.
- **Why not**: (inferred) The page is meant to show a player library.

### Alternative 3: Install Video.js with a package manager and a bundler
- **Pros**: Versions are managed in a manifest.
- **Cons**: Needs Node.js and a build step.
- **Why not**: (inferred) ADR-0002 rules out a build step.

## Consequences

### Positive
- No install step for the video demo.
- The CDN version is fixed in the page.

### Negative
- The page needs network access to the CDN and to the demo stream.
- The CDN tags have no `integrity` attribute.

### Risks
- The demo stream is a third-party resource and may stop working. Playback has not been checked by reading the code. See [R-09 and R-10 in the risks section](../architecture/11-risks-and-technical-debt.md).

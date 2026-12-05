# Architecture Decision Records

This folder records the significant technical decisions of the HTML.CSS.JAVASCRIPT repository in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-plain-html-css-and-javascript-without-build-tools.md) | Plain HTML, CSS and JavaScript without build tools | accepted | 2026-01-20 |
| [0003](0003-standalone-lesson-folders.md) | Standalone lesson folders | accepted | 2026-01-25 |
| [0004](0004-browser-calls-public-apis-without-keys.md) | Browser calls public APIs without keys | accepted | 2026-01-30 |
| [0005](0005-video-js-from-cdn-for-hls-playback.md) | Video.js from a CDN for HLS playback | accepted | 2026-02-12 |

The dates of ADR-0002 to ADR-0005 are the first git commits that show the decision in the code. ADR-0001 is dated by the commit that adds the records. Dates are git commit dates.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title-in-kebab-case.md`.
2. Fill it in with `status: proposed` and add it to the same commit (or pull request) as the code change.
3. Set `status: accepted` when the change is merged, and add a row to this table and to [arc42 section 9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to `superseded by ADR-NNNN`. Do not edit the old ADR's content.

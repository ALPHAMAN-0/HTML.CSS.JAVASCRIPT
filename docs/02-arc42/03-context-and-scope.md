# 3. Context and scope

This section says who uses the repository, what goes in and out, and where the system ends.

## Business context

The repository supports self-study and university lab practice. Its users are learners who read and run the examples in a browser. It does not process orders, accounts or personal data. The only data it reads from outside is the public API responses.

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Learner | Opens an HTML file in a browser, types a value into a form or a search box, clicks a button. | Rendered pages and console output. |
| Maintainer | Adds and edits lesson files, and commits them with git. | A repository that learners clone. |

## Technical context

The C4 Level 1 diagram shows the repository, its users and the outside services: [C4 Level 1: System context](../03-c4-model/01-system-context.md). The browser is shown in [C4 Level 2](../03-c4-model/02-container.md).

| Interface | Protocol / format | Channel and use |
|-----------|-------------------|-----------------|
| JSONPlaceholder API | HTTPS GET, JSON list of users | `API /Get Request.html`, `DOM /08_Promise on Javascript/promises.js` |
| GitHub REST API | HTTPS GET, JSON | `DOM /07_API request and V8 engine/API_Request.html` (one user), `HTML Introduction/index.html` (user list) |
| GitHub REST API, base URL only | Defined in script, no request yet | `95+Projects/Github Profile Search/script.js` |
| Video.js CDN | HTTPS, stylesheet and script version 8.23.4 | `Projects Using HTML CSS & JavaScript/Youtube VIdeo Play/index.html` |
| Demo HLS stream | HTTPS, HLS playlist in m3u8 format | The same video page |
| Google Fonts | HTTPS, CSS `@import` | `95+Projects/Github Profile Search/style.css` |

No interface needs a key or a token. Endpoints are written in the page code, not read from environment variables. No interface receives data typed by the user.

## Scope

**Inside the system:** the lesson pages, the mini projects, the lab pages, the video demo, and the root notes that describe them.

**Outside the system:** the browser, the public APIs, the CDN, the demo stream, Google Fonts and GitHub, which hosts the repository. The repository does not run any of them.

Related: [4. Solution strategy](04-solution-strategy.md), [6. Runtime view](06-runtime-view.md).

**Evidence:** `API /Get Request.html`, `DOM /08_Promise on Javascript/promises.js`, `DOM /07_API request and V8 engine/API_Request.html`, `HTML Introduction/index.html`, `95+Projects/Github Profile Search/script.js`, `95+Projects/Github Profile Search/style.css`, `Projects Using HTML CSS & JavaScript/Youtube VIdeo Play/index.html`

# 2. Architecture constraints

This section lists the limits that the repository must work within. They shape every other section.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| The browser is the only runtime for the pages. There is no server-side code. | No server files, no Dockerfile and no backend code in the repository. |
| No package manifest or build tool at the repository root. | `git ls-files` lists no `package.json`, lock file, bundler or compiler config at the root. `ARCHITECTURE.md` makes the same observation. The only manifest is `.vscode/package.json`, which is editor tooling. See [ADR-0002](../04-adr/0002-plain-html-css-and-javascript-without-build-tools.md). |
| Some pages need network access. | `API /Get Request.html` calls JSONPlaceholder. `HTML Introduction/index.html` and `DOM /07_API request and V8 engine/API_Request.html` call the GitHub API. The video demo loads a CDN script and a remote stream. The search page imports Google Fonts. |
| A current desktop browser is needed. | The code uses `fetch`, `async` and `await`, arrow functions and template strings (inferred from the code). Browser versions are not stated. |
| Node.js is optional. | `README.md` lists Node.js as optional for running JavaScript files outside the browser. `.vscode/launch.json` runs the current file with `node`. |

## Organisational constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| The repository is public. | Anything committed is visible to everyone, which rules out committed secrets. |
| No CI, release or versioning process was found. | No GitHub workflow folder, no changelog and no tags. |
| The content is learning material. | `README.md`, folder names such as `AIUB/` (university lab tasks) and `Day 0` to `Day 5`. |

## Conventions

| Convention | Background / evidence |
|------------|-----------------------|
| DOM lesson folders use a two-digit number prefix, such as `01_All DOM selector`. | Folder listing of `DOM /`. |
| JavaScript basics are grouped by day, `Day 0` to `Day 5`. | Folder listing of `JavaScript Introduction/`. |
| Each mini project folder holds its own HTML, CSS and JavaScript. | `95+Projects/Github Profile Search/` and `95+Projects/Project_1(Price Range Slider with Min-Max Input using HTML CSS and JavaScript)/`. |
| Some folder names contain trailing spaces, `&`, `+` or parentheses. | `DOM /`, `API /`, `Projects Using HTML CSS & JavaScript/`, `95+Projects/`. Quote these paths in shell commands. `CLAUDE.md` says the same. |
| The `.gitignore` ignores `node_modules/`, `.DS_Store` and `*.log`. | `.gitignore`. |

Related: [5. Building block view](05-building-block-view.md), [11. Risks and technical debt](11-risks-and-technical-debt.md).

**Evidence:** `README.md`, `ARCHITECTURE.md`, `.gitignore`, `.vscode/launch.json`, `.vscode/package.json`, `API /Get Request.html`, `HTML Introduction/index.html`, `DOM /07_API request and V8 engine/API_Request.html`

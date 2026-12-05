# 2. Architecture constraints

## Technical constraints

| Constraint | Evidence |
|------------|----------|
| Browser is the only runtime for the pages. There is no server-side code. | No server files, no Dockerfile and no backend code in the repository. |
| No package manager or build tool at the root. | No package.json, go.mod, pyproject.toml or Cargo.toml file at the root. `ARCHITECTURE.md` makes the same observation. |
| Some pages need network access. | `API /Get Request.html` calls the JSONPlaceholder API. `DOM /07_API request and V8 engine/API_Request.html` and `HTML Introduction/index.html` call the GitHub API. The video demo loads a CDN script and a remote stream. |
| A modern browser is needed. | Pages use `fetch`, `async` and `await`, arrow functions and template strings (inferred from the code). |
| Node.js is optional. | `README.md` lists Node.js as optional for running JavaScript files outside the browser. `.vscode/launch.json` runs the current file with `node`. |

## Organisational constraints

| Constraint | Evidence |
|------------|----------|
| The repository is public on GitHub. | Anything committed is visible to everyone. |
| No CI, release or versioning process was found. | No GitHub workflows folder and no changelog in the repository. |
| Content is learning material. | README and folder names such as `AIUB/` (university lab tasks) and `Day 0` to `Day 5`. |

## Conventions

| Convention | Evidence |
|------------|----------|
| DOM lesson folders use a two-digit number prefix, such as `01_All DOM selector`. | Folder listing of `DOM /`. |
| JavaScript basics are grouped by day, `Day 0` to `Day 5`. | Folder listing of `JavaScript Introduction/`. |
| Each mini project folder holds its own HTML, CSS and JavaScript. | `95+Projects/Github Profile Search/` and `95+Projects/Project_1(Price Range Slider with Min-Max Input using HTML CSS and JavaScript)/`. |
| Some folder names contain spaces, trailing spaces, `&`, `+` or parentheses. | `DOM /`, `API /`, `Projects Using HTML CSS & JavaScript/`, `95+Projects/`. Quote these paths in shell commands. |
| The `.gitignore` file ignores node_modules folders, .DS_Store files and log files. | `.gitignore`. |

Related: [5. Building block view](05-building-block-view.md), [11. Risks and technical debt](11-risks-and-technical-debt.md).

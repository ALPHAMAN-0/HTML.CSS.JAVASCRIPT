# 7. Deployment view

This section says how the repository is used and run. The C4 deployment diagram is in [C4 Deployment](../03-c4-model/05-deployment.md).

## Build

Not applicable: there is no build step. No package manifest, bundler, compiler or task runner is used at the repository root. `.vscode/package.json` is editor tooling. Its `start` script runs `Day2/date.js` relative to the repository root, which does not exist. The real file is `JavaScript Introduction/Day 2/Dates.js`. See [§11](11-risks-and-technical-debt.md), R-07.

## Run

The learner runs the code in one of two ways, as the README describes:

1. Open an HTML file, such as `AIUB/Lab Task 0/index.html`, in a web browser.
2. Run a JavaScript file with Node.js (optional). `.vscode/launch.json` defines a "JavaScript Run" configuration that runs the current file with `node`.

## Hosting

Not applicable: no hosting configuration was found. The repository has no GitHub Pages setting in its files, no Vercel, Netlify or similar configuration, no Dockerfile and no compose file. Production hosting is unknown (inferred from the file list).

## Continuous integration

Not applicable: no CI workflow was found in the repository. No tests or linters run automatically.

## Environments

| Environment | Where it runs | How it is reached |
|-------------|---------------|-------------------|
| Learner's computer | A local clone, opened in a browser | Open the HTML file |
| Production | Not defined | Not applicable |

## Configuration

Not applicable: no code reads environment variables. The pages are static and need no configuration. The public endpoints and CDN addresses are written in the page code.

## Files that affect the deployment

| File | Effect |
|------|--------|
| `.gitignore` | Ignores `node_modules/`, `.DS_Store` and `*.log`. |
| `.vscode/launch.json` | Editor run configuration for JavaScript files with Node.js. |
| `.vscode/settings.json` | Editor settings for the Python extension. Not used by the pages. |
| `.vscode/package.json` | Editor script with a broken path. Not used by the pages. |

Related: [2. Architecture constraints](02-architecture-constraints.md), [8. Crosscutting concepts](08-crosscutting-concepts.md).

**Evidence:** `README.md`, `.gitignore`, `.vscode/launch.json`, `.vscode/package.json`, `.vscode/settings.json`, `AIUB/Lab Task 0/index.html`

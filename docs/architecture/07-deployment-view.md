# 7. Deployment view

## Build

Not applicable: there is no build step. No package manifest, bundler, compiler or task runner is used at the repository root. `.vscode/package.json` is editor tooling. Its `start` script points to a file named date.js in a Day2 folder, which does not exist (the real file is `JavaScript Introduction/Day 2/Dates.js`). See [11](11-risks-and-technical-debt.md).

## Run

The learner runs the code in two ways, as `README.md` describes.

1. Open an HTML file, such as `AIUB/Lab Task 0/index.html`, in a web browser.
2. Run a JavaScript file with Node.js (optional). `.vscode/launch.json` defines a "JavaScript Run" configuration that runs the current file with `node`.

```mermaid
flowchart LR
    clone["Clone the repository"] --> open["Open an HTML file in a browser"]
    clone --> node["Run a JS file with Node.js"]
    open --> ext["Public CDN and APIs over HTTPS"]
```

## Hosting

Not applicable: no hosting configuration was found. The repository has no GitHub Pages setting in its files, no Vercel, Netlify or similar config, no Dockerfile and no compose file.

## Continuous integration

Not applicable: no CI workflow was found in the repository. No tests or linters run automatically.

## Environment variables

Not applicable: no code reads environment variables. The pages are static and need no configuration.

## Files that affect the deployment

| File | Effect |
|------|--------|
| `.gitignore` | Ignores node_modules folders, .DS_Store files and log files. |
| `.vscode/launch.json` | Editor run configuration for JavaScript files. |
| `.vscode/settings.json` | Editor settings for the Python extension. Not used by the pages. |

Related: [2. Architecture constraints](02-architecture-constraints.md), [8. Crosscutting concepts](08-crosscutting-concepts.md).

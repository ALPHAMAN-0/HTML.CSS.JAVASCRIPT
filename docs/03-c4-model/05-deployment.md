# C4 Deployment view: where the pages run

This supplementary diagram shows where the parts run. The repository has no hosting configuration, so the only deployment is the learner's own computer, which opens the files, and the public services that the pages call. Production hosting is unknown: no Pages, Vercel, Netlify, Docker or CI configuration exists in the repository (inferred from the file list).

```mermaid
flowchart TB
    subgraph laptop ["Learner's computer [Deployment node: operating system with a web browser]"]
        browserI["<b>Web Browser</b><br/>[Container: browser runtime (inferred)]<br/>Runs the pages"]
        pagesI["<b>Lesson and Project Pages</b><br/>[Container: static files in a local clone]<br/>Opened directly from the file system"]
    end
    subgraph publicServices ["Public internet services [Deployment node: third-party hosts]"]
        jsonphI["<b>JSONPlaceholder API</b><br/>[External System]<br/>Sample user data"]
        ghapiI["<b>GitHub REST API</b><br/>[External System]<br/>Public GitHub user data"]
        cdnI["<b>Video.js CDN</b><br/>[External System]<br/>Player script and stylesheet"]
        streamI["<b>Demo HLS Stream</b><br/>[External System]<br/>HLS video playlist"]
        fontsI["<b>Google Fonts</b><br/>[External System]<br/>Web font"]
    end
    browserI -->|"Loads files<br/>[file system]"| pagesI
    browserI -->|"Requests user data<br/>[HTTPS]"| jsonphI
    browserI -->|"Requests user data<br/>[HTTPS]"| ghapiI
    browserI -->|"Loads player<br/>[HTTPS]"| cdnI
    browserI -->|"Streams video<br/>[HTTPS]"| streamI
    browserI -->|"Loads font<br/>[HTTPS]"| fontsI

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class browserI,pagesI c4container
    class jsonphI,ghapiI,cdnI,streamI,fontsI c4external
    style laptop fill:none,stroke:#444444
    style publicServices fill:none,stroke:#444444
```

## Environments

| Environment | Where the pages run | How it is reached |
|-------------|---------------------|-------------------|
| Learner's computer | A local clone of the repository, opened in a browser | Double-click or open an HTML file |
| Production | Not defined: no hosting configuration in the repository | Not applicable |

The repository is a public source of files. Learners get the files by cloning it, which is described in the [README](../../README.md). Node.js is optional: `.vscode/launch.json` runs a JavaScript file with `node` for one lesson, but no page needs it.

## Build and run

The README describes the run steps: clone the repository, open an HTML file in a browser, and optionally run a JavaScript file with Node.js. No build command exists. See [arc42 section 7](../02-arc42/07-deployment-view.md).

**Evidence:** `README.md`, `.vscode/launch.json`, `.vscode/package.json`, `.gitignore` (file list shows no Dockerfile, CI workflow or hosting file)

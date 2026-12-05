# C4 model: architecture diagrams

The C4 model (https://c4model.com) shows a software architecture as maps at different zoom levels, like a map service zoomed from a country to a street. These pages are the single source of the diagrams. The [arc42 pages](../02-arc42/README.md) link here instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [01-system-context.md](01-system-context.md) | The repository as one box, its users and the external services it calls | Everyone |
| 2 | [02-container.md](02-container.md) | The runnable parts (lesson pages, browser) and how they talk to outside services | Technical people |
| 3 | [03-component.md](03-component.md) | The lesson blocks and mini projects inside the lesson pages container | Developers |
| 4 | [04-code.md](04-code.md) | The code level: not applicable here, see the page | Developers |
| + | [05-deployment.md](05-deployment.md) | Where the pages and the outside services run | Developers |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

There is no data store in this repository: the pages keep no data, and nothing is written at run time.

## Names used on every page

These names are used in the C4 diagrams, in [arc42](../02-arc42/README.md), in the [ADRs](../04-adr/README.md) and in the [RTM](../05-rtm/README.md).

| Name | Type | Meaning |
|------|------|---------|
| Learner | Person | Reads and runs the pages in a browser |
| Maintainer | Person | Adds and edits the lesson files |
| HTML.CSS.JAVASCRIPT Learning Repository | Software system | The whole repository |
| Web Browser | Container (runtime, inferred) | Loads the pages and runs their scripts |
| Lesson and Project Pages | Container | Static HTML, CSS and JavaScript files, one folder per lesson or project |
| JavaScript Basics, DOM Lessons, API Examples, Price Range Slider, GitHub Profile Search, Video Player Demo, AIUB Lab Pages | Components | The blocks inside Lesson and Project Pages (Level 3) |
| JSONPlaceholder API | External system | Sample user data over HTTPS |
| GitHub REST API | External system | Public GitHub user data over HTTPS |
| Video.js CDN | External system | Serves the Video.js player script and stylesheet |
| Demo HLS Stream | External system | Serves an HLS video playlist |
| Google Fonts | External system | Serves a web font |

## Notation rules

1. **Every element** shows its name, its type in brackets, its technology (for containers and components) and a one-line responsibility.
2. **Every arrow** points one way and has a label: a verb phrase plus the protocol or technology.
3. **Every diagram** has a heading that says its level and scope.
4. **At most about 15 to 20 elements** per diagram.
5. **Same names everywhere**, as listed above.
6. **Only what exists.** Every element and arrow is backed by code or config. Platform behaviour that the code relies on is marked `(inferred)`.

**Evidence:** `README.md`, `ARCHITECTURE.md`, `HTML Introduction/index.html`, `API /Get Request.html`, `DOM /07_API request and V8 engine/API_Request.html`, `DOM /08_Promise on Javascript/promises.js`, `95+Projects/Github Profile Search/script.js`, `Projects Using HTML CSS & JavaScript/Youtube VIdeo Play/index.html`

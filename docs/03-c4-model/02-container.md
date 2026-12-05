# C4 Level 2: Container view, inside the repository

This diagram zooms into the repository box. It shows the two runnable parts, the lesson pages and the browser that runs them, and the outside services the pages call. It is for technical readers.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]<br/>Opens and runs the lesson pages"])
    maintainer(["<b>Maintainer</b><br/>[Person]<br/>Adds and edits lesson files"])
    subgraph boundary ["HTML.CSS.JAVASCRIPT Learning Repository [Software System]"]
        browser["<b>Web Browser</b><br/>[Container: browser runtime (inferred)]<br/>Loads the pages, runs their scripts and sends requests"]
        pages["<b>Lesson and Project Pages</b><br/>[Container: static HTML, CSS and JavaScript files]<br/>Lessons, mini projects and lab pages, one folder each"]
    end
    jsonph["<b>JSONPlaceholder API</b><br/>[External System]<br/>Sample user data"]
    ghapi["<b>GitHub REST API</b><br/>[External System]<br/>Public GitHub user data"]
    cdn["<b>Video.js CDN</b><br/>[External System]<br/>Player script and stylesheet"]
    stream["<b>Demo HLS Stream</b><br/>[External System]<br/>HLS video playlist"]
    fonts["<b>Google Fonts</b><br/>[External System]<br/>Web font"]

    learner -->|"Opens and uses the pages<br/>[Browser]"| browser
    maintainer -->|"Edits files and commits them<br/>[Git]"| pages
    browser -->|"Loads HTML, CSS and JavaScript files<br/>[file system or static HTTP]"| pages
    browser -->|"Requests sample user list<br/>[HTTPS, JSON]"| jsonph
    browser -->|"Requests public GitHub user data<br/>[HTTPS, JSON]"| ghapi
    browser -->|"Loads player script and stylesheet<br/>[HTTPS]"| cdn
    browser -->|"Streams HLS playlist<br/>[HTTPS, m3u8]"| stream
    browser -->|"Loads web font<br/>[HTTPS]"| fonts

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner,maintainer c4person
    class browser,pages c4container
    class jsonph,ghapi,cdn,stream,fonts c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Learner | Person | Web browser | Opens a page and uses it |
| Maintainer | Person | Git | Edits files and commits them |
| Web Browser | Container | Browser runtime (inferred) | Runs HTML, CSS and JavaScript, and sends the HTTP requests |
| Lesson and Project Pages | Container | Static HTML, CSS, JavaScript | Holds all lessons, mini projects, lab pages and the video demo. No server code |
| JSONPlaceholder API | External system | HTTPS, JSON | Sample user data |
| GitHub REST API | External system | HTTPS, JSON | Public GitHub user data |
| Video.js CDN | External system | HTTPS | Player script and stylesheet, version 8.23.4 |
| Demo HLS Stream | External system | HTTPS, m3u8 | Video used in the player demo |
| Google Fonts | External system | HTTPS | Web font for the GitHub search page |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | Web Browser | Opens and uses the pages | Browser |
| Maintainer | Lesson and Project Pages | Edits files and commits them | Git |
| Web Browser | Lesson and Project Pages | Loads the files for each page | File system or static HTTP (inferred) |
| Web Browser | JSONPlaceholder API | Requests the sample user list | HTTPS, JSON |
| Web Browser | GitHub REST API | Requests public GitHub user data | HTTPS, JSON |
| Web Browser | Video.js CDN | Loads the player script and stylesheet | HTTPS |
| Web Browser | Demo HLS Stream | Streams the HLS playlist and segments | HTTPS, m3u8 |
| Web Browser | Google Fonts | Loads the web font | HTTPS |

There is no database, no queue and no server in this view. The pages keep no state between visits.

**Evidence:** `.vscode/launch.json` (runs a file with Node.js, optional), `README.md` (open the HTML file in a browser), `API /Get Request.html`, `Projects Using HTML CSS & JavaScript/Youtube VIdeo Play/index.html`, `95+Projects/Github Profile Search/style.css`

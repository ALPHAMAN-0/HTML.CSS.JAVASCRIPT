# C4 Level 1: System context, whole repository

This diagram shows the repository as one box, the people who use it and the outside services that its pages call. It is for everyone, including readers who have never opened the code.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]<br/>Opens the lesson pages and runs them"])
    maintainer(["<b>Maintainer</b><br/>[Person]<br/>Adds and edits lesson files"])
    repo["<b>HTML.CSS.JAVASCRIPT Learning Repository</b><br/>[Software System]<br/>Static HTML, CSS and JavaScript lessons and mini projects"]
    jsonph["<b>JSONPlaceholder API</b><br/>[External System]<br/>Sample user data"]
    ghapi["<b>GitHub REST API</b><br/>[External System]<br/>Public GitHub user data"]
    cdn["<b>Video.js CDN</b><br/>[External System]<br/>Player script and stylesheet"]
    stream["<b>Demo HLS Stream</b><br/>[External System]<br/>HLS video playlist"]
    fonts["<b>Google Fonts</b><br/>[External System]<br/>Web font"]

    learner -->|"Opens and runs the pages<br/>[Web browser]"| repo
    maintainer -->|"Adds and edits lesson files<br/>[Git]"| repo
    repo -->|"Requests sample user list<br/>[HTTPS, JSON]"| jsonph
    repo -->|"Requests public GitHub user data<br/>[HTTPS, JSON]"| ghapi
    repo -->|"Loads player script and stylesheet<br/>[HTTPS]"| cdn
    repo -->|"Streams HLS playlist<br/>[HTTPS, m3u8]"| stream
    repo -->|"Loads web font<br/>[HTTPS, CSS import]"| fonts

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner,maintainer c4person
    class repo c4system
    class jsonph,ghapi,cdn,stream,fonts c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Learner | Person | Web browser | Reads and runs the lessons and mini projects |
| Maintainer | Person | Git | Adds lessons, fixes pages and keeps the docs current |
| HTML.CSS.JAVASCRIPT Learning Repository | Software system | HTML, CSS, vanilla JavaScript | Lessons, mini projects, lab pages and one video demo |
| JSONPlaceholder API | External system | HTTPS, JSON | Returns a sample list of users for the API lessons |
| GitHub REST API | External system | HTTPS, JSON | Returns public GitHub user data for the API lessons and the search page |
| Video.js CDN | External system | HTTPS | Serves Video.js 8.23.4 stylesheet and script |
| Demo HLS Stream | External system | HTTPS, m3u8 | Serves the video used in the player demo |
| Google Fonts | External system | HTTPS | Serves the Pacifico font used on the GitHub search page |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | HTML.CSS.JAVASCRIPT Learning Repository | Opens and runs the pages | Web browser |
| Maintainer | HTML.CSS.JAVASCRIPT Learning Repository | Adds and edits lesson files | Git |
| HTML.CSS.JAVASCRIPT Learning Repository | JSONPlaceholder API | Requests the sample user list | HTTPS, JSON |
| HTML.CSS.JAVASCRIPT Learning Repository | GitHub REST API | Requests public GitHub user data | HTTPS, JSON |
| HTML.CSS.JAVASCRIPT Learning Repository | Video.js CDN | Loads the player script and stylesheet | HTTPS |
| HTML.CSS.JAVASCRIPT Learning Repository | Demo HLS Stream | Streams the HLS playlist and segments | HTTPS, m3u8 |
| HTML.CSS.JAVASCRIPT Learning Repository | Google Fonts | Loads the web font | HTTPS, CSS import |

The arrows start at the repository because the browser runs the repository's code. The browser is shown in [Level 2](02-container.md).

**Evidence:** `API /Get Request.html`, `DOM /08_Promise on Javascript/promises.js`, `HTML Introduction/index.html`, `DOM /07_API request and V8 engine/API_Request.html`, `95+Projects/Github Profile Search/script.js`, `95+Projects/Github Profile Search/style.css`, `Projects Using HTML CSS & JavaScript/Youtube VIdeo Play/index.html`

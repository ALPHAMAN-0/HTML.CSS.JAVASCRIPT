# 3. Context and scope

## Business context

The repository supports self-study and university lab practice. Its users are learners who read and run the examples in a browser. The repository does not process orders, accounts or personal data. The only data it reads from outside are public API responses.

| Partner or user | Input to the repository | Output from the repository |
|-----------------|-------------------------|----------------------------|
| Learner | Opens an HTML file in a browser, types a value into a form or a search box, clicks a button. | Rendered pages and console output. |
| Repository maintainer | Edits lesson files. | A repository that learners clone. |

## Technical context

The diagram shows the browser, the files in the repository and the external services the pages call.

```mermaid
flowchart LR
    learner["Learner"] -->|"opens HTML file"| browser["Web browser"]
    browser -->|"reads static files"| repo["Repository files"]
    browser -->|"GET users"| jsonph["jsonplaceholder typicode API"]
    browser -->|"GET user data"| ghapi["GitHub REST API"]
    browser -->|"loads CSS and JS"| vjs["Video.js CDN"]
    browser -->|"streams HLS m3u8"| demo["unified-streaming demo stream"]
    browser -->|"loads font"| gfonts["Google Fonts"]
```

## External interfaces

| Interface | Used by | Protocol and data |
|-----------|---------|-------------------|
| JSONPlaceholder API (jsonplaceholder.typicode.com) | `API /Get Request.html`, `DOM /08_Promise on Javascript/promises.js` | HTTPS GET, JSON list of users. |
| GitHub REST API (api.github.com) | `DOM /07_API request and V8 engine/API_Request.html`, `HTML Introduction/index.html` | HTTPS GET, JSON. The first page reads a list of users, and the second reads one account. |
| GitHub REST API, base URL only | `95+Projects/Github Profile Search/script.js` | Defines the users base URL on api.github.com. No request is made yet. |
| Video.js CDN (vjs.zencdn.net) | `Projects Using HTML CSS & JavaScript/Youtube VIdeo Play/index.html` | HTTPS, Video.js 8.23.4 stylesheet and script. |
| Demo HLS stream (demo.unified-streaming.com) | `Projects Using HTML CSS & JavaScript/Youtube VIdeo Play/index.html` | HTTPS, HLS playlist in m3u8 format. |
| Google Fonts (fonts.googleapis.com) | `95+Projects/Github Profile Search/style.css` | HTTPS, web font import. |

No interface needs a key or token. No interface receives data from the user.

Related: [4. Solution strategy](04-solution-strategy.md), [6. Runtime view](06-runtime-view.md).

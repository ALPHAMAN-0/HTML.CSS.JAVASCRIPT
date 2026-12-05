# C4 Level 3: Component view, Lesson and Project Pages

This diagram zooms into the Lesson and Project Pages container. Each component is a block of related folders. The pages are plain files, so a component here is a group of pages, not a class or a module. Developers use it to find the right folder for a change.

Only this container has a component diagram. The Web Browser is not part of this repository, and the external services are outside it.

```mermaid
flowchart TB
    browser["<b>Web Browser</b><br/>[Container: browser runtime (inferred)]<br/>Runs the page scripts"]
    subgraph pagesBoundary ["Lesson and Project Pages [Container: static HTML, CSS and JavaScript files]"]
        jsb["<b>JavaScript Basics</b><br/>[Component: plain JavaScript]<br/>Day 0 to Day 5 examples of language features"]
        dom["<b>DOM Lessons</b><br/>[Component: HTML and JavaScript]<br/>Fourteen lessons on selectors, events, async code, objects and closures"]
        apiex["<b>API Examples</b><br/>[Component: fetch and XMLHttpRequest]<br/>GET requests to public APIs"]
        slider["<b>Price Range Slider</b><br/>[Component: HTML, CSS and JavaScript]<br/>Minimum and maximum price inputs with a gap of 500"]
        ghsearch["<b>GitHub Profile Search</b><br/>[Component: HTML, CSS and JavaScript]<br/>Holds the API base URL; the search is not built yet"]
        video["<b>Video Player Demo</b><br/>[Component: HTML with Video.js]<br/>Plays an HLS stream in a player"]
        lab["<b>AIUB Lab Pages</b><br/>[Component: HTML forms]<br/>Form controls for practice"]
    end
    jsonph["<b>JSONPlaceholder API</b><br/>[External System]<br/>Sample user data"]
    ghapi["<b>GitHub REST API</b><br/>[External System]<br/>Public GitHub user data"]
    cdn["<b>Video.js CDN</b><br/>[External System]<br/>Player script and stylesheet"]
    stream["<b>Demo HLS Stream</b><br/>[External System]<br/>HLS video playlist"]
    fonts["<b>Google Fonts</b><br/>[External System]<br/>Web font"]

    browser -->|"Runs the scripts of each page<br/>[JavaScript]"| pagesBoundary
    dom -->|"Requests sample user list<br/>[HTTPS, JSON]"| jsonph
    dom -->|"Requests one GitHub user<br/>[HTTPS, JSON]"| ghapi
    apiex -->|"Requests sample user list<br/>[HTTPS, JSON]"| jsonph
    apiex -->|"Requests GitHub user data<br/>[HTTPS, JSON]"| ghapi
    ghsearch -->|"Defines the base URL for requests (no request yet)<br/>[HTTPS]"| ghapi
    ghsearch -->|"Imports web font<br/>[CSS import]"| fonts
    video -->|"Loads player script and stylesheet<br/>[HTTPS]"| cdn
    video -->|"Streams HLS playlist<br/>[HTTPS, m3u8]"| stream

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class browser c4container
    class jsb,dom,apiex,slider,ghsearch,video,lab c4component
    class jsonph,ghapi,cdn,stream,fonts c4external
    style pagesBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| JavaScript Basics | Component | Plain JavaScript | Day 0 to Day 5 examples: variables, types, Math and Date, arrays and objects, functions, control flow, iteration | `JavaScript Introduction/` |
| DOM Lessons | Component | HTML and JavaScript | Fourteen numbered lessons: selectors, creating and editing elements, events, async code, promises, OOP, prototypes, call and bind, getters and setters, closures | `DOM /` |
| API Examples | Component | fetch and XMLHttpRequest | GET requests to public APIs, with a button and with a page load | `API /Get Request.html`, `HTML Introduction/index.html` |
| Price Range Slider | Component | HTML, CSS, JavaScript | Two linked price inputs and a slider, with bounds 0 to 10000 and a gap of 500 | `95+Projects/Project_1(Price Range Slider with Min-Max Input using HTML CSS and JavaScript)/` |
| GitHub Profile Search | Component | HTML, CSS, JavaScript | Page and style for a GitHub user search; the script defines the base URL only | `95+Projects/Github Profile Search/` |
| Video Player Demo | Component | HTML with Video.js 8.23.4 | One video element with controls and an HLS source | `Projects Using HTML CSS & JavaScript/Youtube VIdeo Play/index.html` |
| AIUB Lab Pages | Component | HTML forms | Lab 0 form with text, email, password, radio, checkbox, select and textarea controls; Task 1 is empty | `AIUB/` |

The DOM Lessons component also holds the multi-page mini project in `DOM /04_Projects_04/Project_01/`, whose navigation links are broken (see [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md)).

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Web Browser | Lesson and Project Pages | Runs the scripts of each page | JavaScript |
| DOM Lessons | JSONPlaceholder API | Requests the sample user list (lesson 08) | HTTPS, JSON |
| DOM Lessons | GitHub REST API | Requests one GitHub user (lesson 07) | HTTPS, JSON |
| API Examples | JSONPlaceholder API | Requests the sample user list | HTTPS, JSON |
| API Examples | GitHub REST API | Requests GitHub user data | HTTPS, JSON |
| GitHub Profile Search | GitHub REST API | Defines the base URL for requests that are not written yet | HTTPS |
| GitHub Profile Search | Google Fonts | Imports the web font | CSS import |
| Video Player Demo | Video.js CDN | Loads the player script and stylesheet | HTTPS |
| Video Player Demo | Demo HLS Stream | Streams the HLS playlist | HTTPS, m3u8 |

**Evidence:** `JavaScript Introduction/`, `DOM /`, `API /Get Request.html`, `HTML Introduction/index.html`, `95+Projects/Project_1(Price Range Slider with Min-Max Input using HTML CSS and JavaScript)/script.js`, `95+Projects/Github Profile Search/script.js`, `Projects Using HTML CSS & JavaScript/Youtube VIdeo Play/index.html`, `AIUB/Lab Task 0/index.html`, `DOM /08_Promise on Javascript/promises.js`, `DOM /07_API request and V8 engine/API_Request.html`

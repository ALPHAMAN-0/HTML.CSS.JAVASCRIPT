# 6. Runtime view

Four scenarios show the main runtime paths. The repository has no server, so every scenario runs in the browser.

## Scenario 1: price range slider

The slider is in `95+Projects/Project_1(Price Range Slider with Min-Max Input using HTML CSS and JavaScript)/script.js`. The price gap is 500. The allowed range is 0 to 10000. An input event on a number field or a slider runs the matching handler.

```mermaid
sequenceDiagram
    participant U as "Learner"
    participant N as "Number input"
    participant S as "script.js handler"
    participant R as "Range slider"
    U->>N: types a minimum or maximum price
    N->>S: input event
    alt minimum below 0 or maximum above 10000
        S->>N: alert and reset the value
    end
    alt gap of at least 500 is kept
        S->>R: set range values and bar position
    else gap is too small
        S->>R: move the other handle to keep the gap
    end
```

## Scenario 2: GET request with XMLHttpRequest

In `DOM /07_API request and V8 engine/API_Request.html`, the page starts a GET request to the GitHub users endpoint when it loads. When `readyState` is 4, it parses the response and logs it. The code does not check the HTTP status.

```mermaid
sequenceDiagram
    participant P as "Page script"
    participant X as "XMLHttpRequest"
    participant G as "api.github.com"
    P->>X: open GET for one user
    P->>X: send
    X->>G: HTTPS GET
    G-->>X: JSON response
    X-->>P: readyState 4
    P->>P: JSON.parse and console.log
```

## Scenario 3: button click and fetch

In `API /Get Request.html`, a button calls `getData`. The function calls `fetch` on the JSONPlaceholder users endpoint, reads the JSON and writes it into a `pre` element. The function has no `try` and `catch` block.

```mermaid
sequenceDiagram
    participant U as "Learner"
    participant B as "Load Data button"
    participant F as "getData function"
    participant A as "jsonplaceholder typicode"
    participant O as "pre output element"
    U->>B: click
    B->>F: onclick calls getData
    F->>A: fetch users
    A-->>F: JSON
    F->>O: write formatted JSON text
```

## Scenario 4: video playback

In `Projects Using HTML CSS & JavaScript/Youtube VIdeo Play/index.html`, the page loads Video.js 8.23.4 with a deferred script tag. A `video` element with `controls` points at an HLS playlist. The player requests the playlist and its segments from the demo server. Playback needs network access to both hosts. Playback has not been checked by reading the code. This is marked Unverified in [the RTM](../requirements/traceability-matrix.md).

```mermaid
sequenceDiagram
    participant B as "Browser"
    participant C as "vjs.zencdn.net"
    participant V as "Video element"
    participant D as "demo.unified-streaming.com"
    B->>C: GET video-js.css and video.min.js
    B->>V: parse video element with HLS source
    V->>D: GET m3u8 playlist
    D-->>V: playlist and media segments
```

Related: [3. Context and scope](03-context-and-scope.md), [10. Quality requirements](10-quality-requirements.md).

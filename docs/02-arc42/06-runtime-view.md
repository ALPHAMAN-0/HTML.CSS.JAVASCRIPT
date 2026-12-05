# 6. Runtime view

This section shows four runtime scenarios. The repository has no server, so every scenario runs in the browser. The participants use the same names as the [C4 model](../03-c4-model/README.md).

## Scenario 1: price range slider

The learner types a minimum or maximum price, or moves a slider handle. The script in `95+Projects/Project_1(...)/script.js` keeps the two values inside 0 to 10000 and keeps a gap of at least 500 between them. The script shows an alert when a value is out of range.

```mermaid
sequenceDiagram
    participant U as "Learner"
    participant N as "Price input"
    participant S as "script.js handlers"
    participant R as "Range slider"
    U->>N: types a minimum or maximum price
    N->>S: input event
    alt minimum below 0 or maximum above 10000
        S->>N: alert and reset the value to the limit
    end
    alt gap of at least 500 is kept
        S->>R: set range values and bar position
    else gap is too small
        S->>N: move the other value to keep the gap
    end
```

Notable points:

- The gap (500) and the limits (0 and 10000) are constants in the script, not configuration.
- A handle drag runs a second set of handlers, which move the price inputs to match.

## Scenario 2: GET request with XMLHttpRequest

In `DOM /07_API request and V8 engine/API_Request.html`, the page starts a GET request for one GitHub user when the page loads. When `readyState` is 4, it parses the response and logs it. The code does not check the HTTP status, so an error response would be parsed as if it were data.

```mermaid
sequenceDiagram
    participant P as "Page script"
    participant X as "XMLHttpRequest"
    participant G as "GitHub REST API"
    P->>X: open GET for one user
    P->>X: send
    X->>G: HTTPS GET
    G-->>X: JSON response
    X-->>P: readyState changes to 4
    P->>P: JSON.parse and console.log
```

## Scenario 3: button click and fetch

In `API /Get Request.html`, a button calls `getData`. The function calls `fetch` on the JSONPlaceholder users endpoint, reads the JSON and writes it, formatted, into a `pre` element. The function has no `try` and `catch` block, so a failed request leaves the output empty and an error in the console.

```mermaid
sequenceDiagram
    participant U as "Learner"
    participant B as "Load Data button"
    participant F as "getData function"
    participant A as "JSONPlaceholder API"
    participant O as "pre output element"
    U->>B: click
    B->>F: onclick calls getData
    F->>A: fetch users
    A-->>F: JSON
    F->>O: write formatted JSON text
```

## Scenario 4: video playback

In `Projects Using HTML CSS & JavaScript/Youtube VIdeo Play/index.html`, the page loads Video.js 8.23.4 with a deferred script tag. A `video` element with `controls` points at an HLS playlist, and the player requests the playlist and its segments from the demo server. Playback needs network access to both hosts. Reading the code cannot show that it plays, so the RTM marks FR-14 [`Unverified`](../05-rtm/README.md).

```mermaid
sequenceDiagram
    participant B as "Browser"
    participant C as "Video.js CDN"
    participant V as "Video element"
    participant D as "Demo HLS Stream"
    B->>C: GET video-js.css and video.min.js
    B->>V: parse video element with HLS source
    V->>D: GET m3u8 playlist
    D-->>V: playlist and media segments
```

Related: [3. Context and scope](03-context-and-scope.md), [10. Quality requirements](10-quality-requirements.md), [C4 Level 2](../03-c4-model/02-container.md).

**Evidence:** `95+Projects/Project_1(Price Range Slider with Min-Max Input using HTML CSS and JavaScript)/script.js`, `DOM /07_API request and V8 engine/API_Request.html`, `API /Get Request.html`, `Projects Using HTML CSS & JavaScript/Youtube VIdeo Play/index.html`

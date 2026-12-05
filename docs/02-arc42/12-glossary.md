# 12. Glossary

This section defines the terms used in the lessons and in these docs, sorted alphabetically.

| Term | Definition |
|------|------------|
| ADR | Architecture decision record: a short file about one decision. See the [ADR index](../04-adr/README.md). |
| arc42 | The 12-section template for architecture documentation used in this folder. |
| async and await | JavaScript syntax for waiting on a promise without nested callbacks. Used in `API /Get Request.html`. |
| Bind | A method that fixes `this` for a function. Used in `DOM /11_CAll And Blind/blind.html`. |
| C4 model | A way to draw architecture at zoom levels: context, container, component, code. See the [C4 model](../03-c4-model/README.md). |
| CDN | Content delivery network. Here it serves Video.js. |
| Call | A method that runs a function with a given `this`. See `DOM /11_CAll And Blind/call.js`. |
| Closure | A function that keeps access to variables of the scope where it was created. See `DOM /14_Lixcal Schope and Closure/closure.html`. |
| CSS | Cascading Style Sheets. The language that styles HTML. |
| DOM | Document Object Model. The browser's tree of page elements that scripts read and change. |
| Event listener | A function that runs when an event such as a click happens. See `DOM /05_Event/Events.html`. |
| Event loop | The mechanism that runs queued callbacks after the current code finishes. See the image `DOM /06_Async Code/Event Loop.png`. |
| fetch | A browser function that starts an HTTP request and returns a promise. |
| Getter and setter | Methods that read and write a property, here with a length check on the name. See `DOM /13_Getters and setters/14_Lexical scope and closure/getter_setter.js`. |
| HLS | HTTP Live Streaming. A video format that uses an m3u8 playlist. |
| HTML | HyperText Markup Language. The page structure. |
| IIFE | Immediately invoked function expression. A function that runs once as soon as it is defined. See `JavaScript Introduction/Day 4/04_IIFE.js`. |
| Lexical scope | Scope set by where code is written in the source. |
| m3u8 | The playlist file format used by HLS. |
| MADR | Markdown Architectural Decision Records, the ADR format used in `docs/04-adr/`. |
| Prototype | An object that another object inherits from. See `DOM /10_Prototype/prototype.js`. |
| Promise | A value that will be available later. Used in `DOM /08_Promise on Javascript/promises.js`. |
| RTM | Requirements traceability matrix: each requirement linked to its design, code and tests. See the [RTM](../05-rtm/README.md). |
| Video.js | An open-source web video player. Here it is version 8.23.4. |
| V8 | The JavaScript engine in Chrome and Node.js. The DOM 07 lesson links to its source. |
| XMLHttpRequest | An older browser API for HTTP requests. Used in `DOM /07_API request and V8 engine/API_Request.html`. |

**Evidence:** the source files named in each row.

# Requirements traceability matrix

This matrix links each requirement to its design, its code, its tests and its status. Requirements were not written down as a list in the repository. The README describes the contents, and the code shows what was built. Requirements that come only from the code are marked `Inferred from code`.

## Status legend

| Status | Meaning |
|--------|---------|
| `Implemented` | The code for the requirement exists and matches the description. |
| `Partial` | Some of the code exists. Something needed is missing, broken or empty. |
| `Not implemented` | The requirement is described but its code is missing. |
| `Unverified` | The code cannot be checked by reading. It needs a browser, a network or a human. |

## Requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Show HTML form controls: text, email, password, radio, checkbox, select and textarea. | `Inferred from code` | [§5](../architecture/05-building-block-view.md) | `AIUB/Lab Task 0/index.html` | None (no automated test) | Implemented |
| FR-02 | Teach JavaScript basics in lessons grouped by day, Day 0 to Day 5. | `README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-standalone-lesson-folders.md) | `JavaScript Introduction/Day 0/Intor_Basic.js`, `JavaScript Introduction/Day 4/04_function.js`, `JavaScript Introduction/Day 5/01.js` | None (no automated test) | Implemented |
| FR-03 | Teach DOM selection, element creation, editing and removal. | `README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-standalone-lesson-folders.md) | `DOM /01_All DOM selector/one.html`, `DOM /02_Create New Element/DOM.html`, `DOM /03_Edit And Remove DOM/index.html` | None (no automated test) | Implemented |
| FR-04 | Show event listeners, event propagation and event targets. | `README.md` | [§5](../architecture/05-building-block-view.md) | `DOM /05_Event/Events.html` | None (no automated test) | Partial |
| FR-05 | Show async timers, and stop a timer before it fires. | `Inferred from code` | [§6](../architecture/06-runtime-view.md) | `DOM /06_Async Code/2 Project/01_index.html`, `DOM /06_Async Code/2 Project/02_index.html` | None (no automated test) | Implemented |
| FR-06 | Show GET requests to public APIs, using XMLHttpRequest, fetch, async and await, and promises. | `README.md` | [§6](../architecture/06-runtime-view.md), [ADR-0004](../adr/0004-browser-calls-public-apis-without-keys.md) | `API /Get Request.html`, `DOM /07_API request and V8 engine/API_Request.html`, `DOM /08_Promise on Javascript/promises.js` | None (no automated test) | Implemented |
| FR-07 | Show prototypes and prototype inheritance. | `README.md` | [§5](../architecture/05-building-block-view.md) | `DOM /10_Prototype/prototype.js` | None (no automated test) | Implemented |
| FR-08 | Show object-oriented code: constructors, classes and borrowing with call and bind. | `README.md` | [§5](../architecture/05-building-block-view.md) | `DOM /09_OOP/oop.js`, `DOM /11_CAll And Blind/call.js`, `DOM /11_CAll And Blind/class.js` | None (no automated test) | Implemented |
| FR-09 | Show getters and setters with a check on the value. | `README.md` | [§5](../architecture/05-building-block-view.md) | `DOM /13_Getters and setters/14_Lexical scope and closure/getter_setter.js` | None (no automated test) | Implemented |
| FR-10 | Show lexical scope and closures, including a click handler that keeps its color. | `README.md` | [§5](../architecture/05-building-block-view.md) | `DOM /14_Lixcal Schope and Closure/closure.html`, `JavaScript Introduction/Day 4/04_scops.js` | None (no automated test) | Implemented |
| FR-11 | Price range slider with minimum and maximum number inputs, a gap of 500, and limits of 0 and 10000. | `README.md` | [§5](../architecture/05-building-block-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `95+Projects/Project_1(Price Range Slider with Min-Max Input using HTML CSS and JavaScript)/index.html`, `95+Projects/Project_1(Price Range Slider with Min-Max Input using HTML CSS and JavaScript)/script.js` | None (no automated test) | Partial |
| FR-12 | GitHub profile search: type a user name and show the profile. | `README.md` | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md), [ADR-0004](../adr/0004-browser-calls-public-apis-without-keys.md) | `95+Projects/Github Profile Search/index.html`, `95+Projects/Github Profile Search/script.js` | None (no automated test) | Partial |
| FR-13 | Multi-page mini project with navigation between pages. | `README.md` | [§5](../architecture/05-building-block-view.md) | `DOM /04_Projects_04/Project_01/main.html` | None (no automated test) | Partial |
| FR-14 | Play an HLS video with player controls in the browser. | `README.md` | [§6](../architecture/06-runtime-view.md), [ADR-0005](../adr/0005-video-js-from-cdn-for-hls-playback.md) | `Projects Using HTML CSS & JavaScript/Youtube VIdeo Play/index.html` | None (no automated test) | Unverified |
| FR-15 | University lab pages for practice. | `README.md` | [§5](../architecture/05-building-block-view.md) | `AIUB/Lab Task 0/index.html`, `AIUB/TASK 1/index.html` | None (no automated test) | Partial |
| NFR-01 | Runs with no install or build step: open the HTML file in a browser. | `README.md` | [§4](../architecture/04-solution-strategy.md), [ADR-0002](../adr/0002-plain-html-css-and-javascript-without-build-tools.md) | `AIUB/Lab Task 0/index.html` | None (no automated test) | Implemented |
| NFR-02 | Works in a current desktop browser without a plugin. | `Inferred from code` | [§2](../architecture/02-architecture-constraints.md) | `API /Get Request.html` | None (no automated test) | Unverified |
| NFR-03 | Lessons are numbered in learning order. | `README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-standalone-lesson-folders.md) | `DOM /01_All DOM selector/one.html`, `JavaScript Introduction/Day 0/Intor_Basic.js` | None (no automated test) | Implemented |

## Coverage summary

- Requirements: 18 in total, 15 functional (FR) and 3 non-functional (NFR).
- Automated tests: 0 of 18 requirements have an automated test. The repository has no test files or test runner.
- Status: 11 `Implemented`, 5 `Partial`, 2 `Unverified`, 0 `Not implemented`.

## Gaps

### Requirements without tests

All 18 requirements have no automated test (`None (no automated test)`). Manual checks in a browser would cover most of them.

### Partial and unverified requirements

- FR-04: the event lesson loads two images, 1.png and 2.png, from an Image folder. No Image folder exists.
- FR-11: the slider page links a stylesheet named style.css. The file in that folder is `95+Projects/Project_1(Price Range Slider with Min-Max Input using HTML CSS and JavaScript)/styple.css`, so the page loads without its styles.
- FR-12: the search page has an input and a base URL. The request and the display code are missing.
- FR-13: `DOM /04_Projects_04/Project_01/main.html` links to three pages. Two of the links point to files that do not exist. The page at `DOM /04_Projects_04/Project_01/Index/index.html` holds one placeholder line of text.
- FR-14: playback depends on a third-party CDN and a demo stream. It has not been checked.
- FR-15: `AIUB/TASK 1/index.html` and its stylesheet are empty.

### Documented features missing from the code

- `README.md` lists CSS Introduction, Problem Solve Using JS DSA, Roshni and 95+Projects Project_2. None of these exists.
- `README.md` says the DOM mini projects are four. Only `DOM /04_Projects_04/Project_01` exists.
- `README.md` lists "Registration forms" under the combined projects. The only form in the repository is `AIUB/Lab Task 0/index.html`. It posts to `#` and does not save data. The registration form is not in a combined project.

### Requirements not in this matrix

- The repository does not state a security requirement for credentials. Two files hold plaintext login values, which goes against the usual rule that public repositories hold no credentials. See [R-01 in the risks section](../architecture/11-risks-and-technical-debt.md). The values are not copied here.

# Requirements Traceability Matrix

Traced on 2026-12-06 against commit `a23aacc`. The code last changed in `d1fca60`; later commits only add the docs. The repository has no requirements list. The requirements below come from the README feature list (`README.md`) and from behaviour the code clearly implements (`Inferred from code`). Each requirement links to its design (arc42 and C4 pages, and ADRs), its code and its tests. Requirements that the README promises but the code lacks are kept, with status `Partial` or `Not implemented`.

**Status legend:** `Implemented` (code exists and does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in code) · `Unverified` (code exists, but reading it cannot tell whether it works) · `Removed` (dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Show HTML form controls: text, email, password, radio, checkbox, select and textarea. | `Inferred from code` | [arc42 §5](../02-arc42/05-building-block-view.md), [C4 Level 3](../03-c4-model/03-component.md) | `AIUB/Lab Task 0/index.html` | None (no automated test) | Implemented |
| FR-02 | Teach JavaScript basics in lessons grouped by day, Day 0 to Day 5. | `README.md` | [arc42 §5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-standalone-lesson-folders.md) | `JavaScript Introduction/Day 0/Intor_Basic.js`, `JavaScript Introduction/Day 4/04_function.js`, `JavaScript Introduction/Day 5/01.js` | None (no automated test) | Implemented |
| FR-03 | Teach DOM selection, element creation, editing and removal. | `README.md` | [arc42 §5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-standalone-lesson-folders.md) | `DOM /01_All DOM selector/one.html`, `DOM /02_Create New Element/DOM.html`, `DOM /03_Edit And Remove DOM/index.html` | None (no automated test) | Implemented |
| FR-04 | Show event listeners, event propagation and event targets. | `README.md` | [arc42 §5](../02-arc42/05-building-block-view.md) | `DOM /05_Event/Events.html` | None (no automated test) | Partial |
| FR-05 | Show async timers, and stop a timer before it fires. | `Inferred from code` | [arc42 §6](../02-arc42/06-runtime-view.md) | `DOM /06_Async Code/2 Project/01_index.html`, `DOM /06_Async Code/2 Project/02_index.html` | None (no automated test) | Implemented |
| FR-06 | Show GET requests to public APIs, using XMLHttpRequest, fetch, async and await, and promises. | `README.md` | [arc42 §6](../02-arc42/06-runtime-view.md), [ADR-0004](../04-adr/0004-browser-calls-public-apis-without-keys.md) | `API /Get Request.html`, `DOM /07_API request and V8 engine/API_Request.html`, `DOM /08_Promise on Javascript/promises.js` | None (no automated test) | Implemented |
| FR-07 | Show prototypes and prototype inheritance. | `README.md` | [arc42 §5](../02-arc42/05-building-block-view.md) | `DOM /10_Prototype/prototype.js` | None (no automated test) | Implemented |
| FR-08 | Show object-oriented code: constructors, classes and borrowing with call and bind. | `README.md` | [arc42 §5](../02-arc42/05-building-block-view.md) | `DOM /09_OOP/oop.js`, `DOM /11_CAll And Blind/call.js`, `DOM /11_CAll And Blind/class.js` | None (no automated test) | Implemented |
| FR-09 | Show getters and setters with a check on the value. | `README.md` | [arc42 §5](../02-arc42/05-building-block-view.md) | `DOM /13_Getters and setters/14_Lexical scope and closure/getter_setter.js` | None (no automated test) | Implemented |
| FR-10 | Show lexical scope and closures, including a click handler that keeps its color. | `README.md` | [arc42 §5](../02-arc42/05-building-block-view.md) | `DOM /14_Lixcal Schope and Closure/closure.html`, `JavaScript Introduction/Day 4/04_scops.js` | None (no automated test) | Implemented |
| FR-11 | Price range slider with minimum and maximum number inputs, a gap of 500, and limits of 0 and 10000. | `README.md` | [arc42 §5](../02-arc42/05-building-block-view.md), [arc42 §8](../02-arc42/08-crosscutting-concepts.md) | `95+Projects/Project_1(Price Range Slider with Min-Max Input using HTML CSS and JavaScript)/index.html`, `95+Projects/Project_1(Price Range Slider with Min-Max Input using HTML CSS and JavaScript)/script.js` | None (no automated test) | Partial |
| FR-12 | GitHub profile search: type a user name and show the profile. | `README.md` | [arc42 §5](../02-arc42/05-building-block-view.md), [arc42 §6](../02-arc42/06-runtime-view.md), [ADR-0004](../04-adr/0004-browser-calls-public-apis-without-keys.md) | `95+Projects/Github Profile Search/index.html`, `95+Projects/Github Profile Search/script.js` | None (no automated test) | Partial |
| FR-13 | Multi-page mini project with navigation between pages. | `README.md` | [arc42 §5](../02-arc42/05-building-block-view.md) | `DOM /04_Projects_04/Project_01/main.html` | None (no automated test) | Partial |
| FR-14 | Play an HLS video with player controls in the browser. | `README.md` | [arc42 §6](../02-arc42/06-runtime-view.md), [ADR-0005](../04-adr/0005-video-js-from-cdn-for-hls-playback.md) | `Projects Using HTML CSS & JavaScript/Youtube VIdeo Play/index.html` | None (no automated test) | Unverified |
| FR-15 | University lab pages for practice. | `README.md` | [arc42 §5](../02-arc42/05-building-block-view.md) | `AIUB/Lab Task 0/index.html`, `AIUB/TASK 1/index.html` | None (no automated test) | Partial |
| FR-16 | Show array and object iteration: for...of, for...in, Map, forEach and filter. | `Inferred from code` | [arc42 §5](../02-arc42/05-building-block-view.md), [C4 Level 3](../03-c4-model/03-component.md) | `JavaScript Introduction/Day 5/01.js` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Runs with no install or build step: open the HTML file in a browser. | `README.md` | [arc42 §4](../02-arc42/04-solution-strategy.md), [ADR-0002](../04-adr/0002-plain-html-css-and-javascript-without-build-tools.md) | `AIUB/Lab Task 0/index.html` | None (no automated test) | Implemented |
| NFR-02 | Works in a current desktop browser without a plugin. | `Inferred from code` | [arc42 §2](../02-arc42/02-architecture-constraints.md) | `API /Get Request.html` | None (no automated test) | Unverified |
| NFR-03 | Lessons are numbered in learning order. | `README.md` | [arc42 §5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-standalone-lesson-folders.md) | `DOM /01_All DOM selector/one.html`, `JavaScript Introduction/Day 0/Intor_Basic.js` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 19 (16 FR, 3 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 12 / 5 / 0 / 2 / 0 |

The repository has no test files and no test runner. The Verification column therefore says None for every row.

## Gaps

- **No automated test:** all 19 requirements. Most can be checked by hand in a browser: open each page and look at the result.
- **Partial:**
  - FR-04: the event lesson loads `Image/1.png` and `Image/2.png`. No `Image/` folder exists.
  - FR-11: the slider page links `style.css`, but the file is `styple.css`, so the page loads without its styles.
  - FR-12: the search page has an input and a base URL. The request and the display code are missing.
  - FR-13: `DOM /04_Projects_04/Project_01/main.html` links to `/about.html` and `/contact.html`, which do not exist at that path. The real pages are in `about/` and `contact/`, and both are empty files. `Index/index.html` holds one line of placeholder text.
  - FR-15: `AIUB/TASK 1/index.html` and its stylesheet are empty.
- **Unverified:**
  - FR-14: playback depends on a third-party CDN and a demo stream, and reading the code cannot show that it plays.
  - NFR-02: browser support is not stated, and the code uses `fetch`, `async` and arrow functions (inferred). Reading cannot show which browsers run it.

### README claims without code

- `README.md` lists a CSS Introduction folder, a `Problem Solve Using JS DSA/` folder, a `Roshni/` folder and a `95+Projects/Project_2`. None of them exists. `Roshni/` was deleted in commit `57abb11`. These are not rows above because the code does not show them.
- `README.md` says the DOM mini projects are four. Only `DOM /04_Projects_04/Project_01` exists.
- `README.md` lists "Registration forms" under the combined projects. The only form is `AIUB/Lab Task 0/index.html`, which posts to `#` and saves nothing. It is not in a combined project.

### Requirements not in this matrix

- The repository states no security requirement for credentials. Two tracked files hold a plaintext password variable and an account email literal, which goes against the usual rule that public repositories hold no credentials. See [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), item R-01. The values are not copied here.

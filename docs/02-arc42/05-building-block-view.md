# 5. Building block view

This section shows the parts of the repository and what each one is for. The diagrams are in the C4 model: [Level 2](../03-c4-model/02-container.md) and [Level 3](../03-c4-model/03-component.md). The blocks do not import one another.

## Level 1: whole repository

The [C4 Level 2 container view](../03-c4-model/02-container.md) shows the lesson pages as one container. Inside that container, the top-level folders are the blocks below.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| HTML Introduction | One HTML page with a heading. It fetches GitHub user data with `fetch` and logs the result. | `HTML Introduction/index.html` |
| JavaScript Introduction | JavaScript basics, grouped by day. | `JavaScript Introduction/Day 0/Intor_Basic.js` |
| DOM lessons | Fourteen lessons on the DOM, events, async code, promises, objects and closures. | `DOM /01_All DOM selector/one.html` |
| API examples | GET requests to public APIs. | `API /Get Request.html` |
| 95+Projects | Two mini projects in their own folders. | `95+Projects/Project_1(Price Range Slider with Min-Max Input using HTML CSS and JavaScript)/script.js`, `95+Projects/Github Profile Search/script.js` |
| Projects Using HTML CSS & JavaScript | One video player demo. | `Projects Using HTML CSS & JavaScript/Youtube VIdeo Play/index.html` |
| AIUB | University lab pages. Lab Task 0 is a form with text, email, password, radio, checkbox, select and textarea controls. The Task 1 files are empty. | `AIUB/Lab Task 0/index.html` |
| .vscode | Editor run configuration and settings. Not app code. | `.vscode/launch.json` |
| Root notes | Learner overview, architecture note, agent instruction file, one console demo. | `README.md`, `ARCHITECTURE.md`, `CLAUDE.md`, `test.js` |

## Level 2: JavaScript Introduction

| Day | Source paths | Topics, from file names and content |
|-----|--------------|-------------------------------------|
| Day 0 | `JavaScript Introduction/Day 0/Intor_Basic.js` | Console output, `var`, `let`, `const`, types, coercion and comparison. Contains plaintext credential values; see [§11](11-risks-and-technical-debt.md). |
| Day 1 | `JavaScript Introduction/Day 1/DataTypes.js` | Data types. |
| Day 2 | `JavaScript Introduction/Day 2/Math.js`, `JavaScript Introduction/Day 2/Dates.js` | `Math` and `Date` methods. |
| Day 3 | `JavaScript Introduction/Day 3/01_array.js`, `02_array.js`, `03_object.js`, `04_object.js` | Array and object basics. |
| Day 4 | `JavaScript Introduction/Day 4/` (`04_function.js`, `04_Arrow.js`, `04_IIFE.js`, `04_scops.js`, `04_controlFlow.js`, `04_iterations.js`, `04_objectAPI.js`) | Functions, arrow functions, IIFE, scope, control flow, loops, object APIs. |
| Day 5 | `JavaScript Introduction/Day 5/01.js` | `for...of`, `for...in`, `Map`, `forEach`, `filter`. |

## Level 2: DOM lessons

| Lesson folder | Topic | Source path |
|---------------|-------|-------------|
| 01 | DOM selectors | `DOM /01_All DOM selector/one.html` |
| 02 | Creating elements | `DOM /02_Create New Element/DOM.html` |
| 03 | Editing and removing elements | `DOM /03_Edit And Remove DOM/index.html` |
| 04 | Mini project 01, three linked pages | `DOM /04_Projects_04/Project_01/main.html` |
| 05 | Events | `DOM /05_Event/Events.html` |
| 06 | Async code and timers | `DOM /06_Async Code/2 Project/01_index.html`, `02_index.html` |
| 07 | API request with XMLHttpRequest, and V8 engine link | `DOM /07_API request and V8 engine/API_Request.html` |
| 08 | Promises and fetch | `DOM /08_Promise on Javascript/promises.js` |
| 09 | Object-oriented code | `DOM /09_OOP/oop.js` |
| 10 | Prototypes | `DOM /10_Prototype/prototype.js` |
| 11 | call, bind and classes | `DOM /11_CAll And Blind/call.js`, `class.js`, `blind.html` |
| 12 | Object internals: `Math.PI` and property descriptors | `DOM /12_Now You know Objects/mathpi.js` (topic from the file and the README) |
| 13 | Getters and setters | `DOM /13_Getters and setters/14_Lexical scope and closure/getter_setter.js` (the file sits in a nested folder) |
| 14 | Lexical scope and closures | `DOM /14_Lixcal Schope and Closure/closure.html` |

## Level 2: 95+Projects

| Project | Files | Notes |
|---------|-------|-------|
| Price range slider | `95+Projects/Project_1(Price Range Slider with Min-Max Input using HTML CSS and JavaScript)/index.html`, `95+Projects/Project_1(Price Range Slider with Min-Max Input using HTML CSS and JavaScript)/script.js`, `95+Projects/Project_1(Price Range Slider with Min-Max Input using HTML CSS and JavaScript)/styple.css` | The HTML links `style.css`, but the file is `styple.css`. See [§11](11-risks-and-technical-debt.md), R-02. |
| GitHub profile search | `95+Projects/Github Profile Search/index.html`, `script.js`, `style.css` | The script defines the API base URL only. See [§11](11-risks-and-technical-debt.md), R-06. |

## Important interfaces

There are no interfaces between blocks. Each page is self-contained. The only shared resources are the public services listed in [§3](03-context-and-scope.md).

Related: [6. Runtime view](06-runtime-view.md), [12. Glossary](12-glossary.md), [C4 Level 3](../03-c4-model/03-component.md).

**Evidence:** `README.md`, `ARCHITECTURE.md`, `JavaScript Introduction/`, `DOM /`, `API /Get Request.html`, `95+Projects/`, `Projects Using HTML CSS & JavaScript/Youtube VIdeo Play/index.html`, `AIUB/Lab Task 0/index.html`, `test.js`

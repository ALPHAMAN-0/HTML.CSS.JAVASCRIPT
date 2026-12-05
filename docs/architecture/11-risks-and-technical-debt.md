# 11. Risks and technical debt

Severity is an inferred judgement based on the code (inferred). Credential values are not copied into this document.

| ID | Risk or debt | Evidence | Suggested mitigation | Severity (inferred) |
|----|--------------|----------|----------------------|---------------------|
| R-01 | Plaintext login values in source files. | `test.js` and `JavaScript Introduction/Day 0/Intor_Basic.js` set an account identifier and a password as variables and print them with `console.table`. | If the values are real, rotate them with the service that issued them. Replace them with placeholder text. Remove them from the git history with the owner's approval. | High |
| R-02 | Broken stylesheet link. | `95+Projects/Project_1(Price Range Slider with Min-Max Input using HTML CSS and JavaScript)/index.html` links a stylesheet named style.css. The file in that folder is `95+Projects/Project_1(Price Range Slider with Min-Max Input using HTML CSS and JavaScript)/styple.css`. | Rename the link or the file so that they match. | Medium |
| R-03 | Missing image files. | `DOM /05_Event/Events.html` loads two image files, named 1.png and 2.png, from an Image folder. No Image folder exists. | Add the images or change the paths. | Medium |
| R-04 | Broken links in mini project 01. | `DOM /04_Projects_04/Project_01/main.html` links to Index/index.html, /about.html and /contact.html. Two of those targets do not exist. The real pages are `DOM /04_Projects_04/Project_01/about/about.html` and `DOM /04_Projects_04/Project_01/contact/contact.html`. | Fix the link paths. | Medium |
| R-05 | Empty files that look like lessons. | Zero-byte files: `AIUB/TASK 1/index.html`, `AIUB/TASK 1/style.css`, `DOM /04_Projects_04/Project_01/about/about.html`, `DOM /04_Projects_04/Project_01/contact/contact.html`. `DOM /04_Projects_04/Project_01/Index/index.html` holds one line of placeholder text. | Fill the files or remove them. | Low |
| R-06 | GitHub profile search is not finished. | `95+Projects/Github Profile Search/script.js` only sets the base URL. No request or rendering code exists. | Add the request, error handling and rendering. | Medium |
| R-07 | Broken script path in editor tooling. | `.vscode/package.json` defines a `start` script that runs a file named date.js in a Day2 folder. That file does not exist. The real file is `JavaScript Introduction/Day 2/Dates.js`. The file also makes the folder look like an npm project, which it is not. | Fix the path or remove the script. | Low |
| R-08 | README lists folders that do not exist. | `README.md` names CSS Introduction, Problem Solve Using JS DSA, Roshni and 95+Projects Project_2. None of them is in the repository. | Remove the rows or add the folders. | Low |
| R-09 | Runtime depends on third-party hosts. | Video.js from the vjs.zencdn.net CDN, an HLS demo stream, Google Fonts and two public APIs. None is pinned by hash. Public APIs may rate-limit unauthenticated calls (inferred). | Keep the CDN version pinned. Add `integrity` attributes to CDN tags. Handle failed requests. | Medium |
| R-10 | No `integrity` attribute on the CDN tags. | `Projects Using HTML CSS & JavaScript/Youtube VIdeo Play/index.html`. | Add subresource integrity hashes, or vendor the files. | Low |
| R-11 | No automated tests. | No test files or test runner in the repository. The root `test.js` is a console demo. | Add a small browser test for each interactive page, or a link check for the lesson files. | Medium |
| R-12 | Folder names with spaces, trailing spaces and symbols. | `DOM /`, `API /`, `Projects Using HTML CSS & JavaScript/`, `95+Projects/`. | Rename folders in a planned change. Plan the links that depend on them. | Low |
| R-13 | Forms that look secure but are not. | `AIUB/Lab Task 0/index.html` has a password field and posts to `#`. | Add a note in the lesson that the form does not send data. | Low |
| R-14 | Stale root notes use wiki links. | Root files such as `API.md`, `DOM.md` and `95+Projects.md` use double-bracket wiki links that work only in an Obsidian vault. | Keep the notes, or move them into `docs/` with normal links. | Low |

Related: [10. Quality requirements](10-quality-requirements.md), [8. Crosscutting concepts](08-crosscutting-concepts.md).

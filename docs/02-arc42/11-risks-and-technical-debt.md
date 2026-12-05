# 11. Risks and technical debt

This section lists the real risks and shortcuts found in the code, highest priority first. Severity is an inferred judgement (inferred). Credential values are not copied into this document.

| ID | Risk or debt | Evidence | Suggested mitigation | Severity (inferred) |
|----|--------------|----------|----------------------|---------------------|
| R-01 | Plaintext credential values in tracked source files. | `test.js` and `JavaScript Introduction/Day 0/Intor_Basic.js` each set a password variable and an account email literal, and print them with `console.table`. Committed values also stay in the git history until it is rewritten. | If the values are real, rotate them with the service that issued them. Replace them with placeholder text. Remove them from the history only with the owner's approval, because history rewriting is destructive. | High |
| R-02 | Broken stylesheet link. | `95+Projects/Project_1(Price Range Slider with Min-Max Input using HTML CSS and JavaScript)/index.html` links `style.css`. The file in that folder is `styple.css`. | Rename the link or the file so that they match. | Medium |
| R-03 | Missing image files. | `DOM /05_Event/Events.html` loads two image files, 1.png and 2.png, from an Image folder. No Image folder exists. | Add the images or change the paths. | Medium |
| R-04 | Broken links in mini project 01. | `DOM /04_Projects_04/Project_01/main.html` links to `/about.html` and `/contact.html`, which do not exist at that path. The real pages are the empty files in the `DOM /04_Projects_04/Project_01/about/` and `DOM /04_Projects_04/Project_01/contact/` folders. | Fix the link paths and fill in the two pages. | Medium |
| R-05 | Empty files that look like lessons. | Zero-byte files: `AIUB/TASK 1/index.html`, `AIUB/TASK 1/style.css`, `DOM /04_Projects_04/Project_01/about/about.html`, `DOM /04_Projects_04/Project_01/contact/contact.html`. `DOM /04_Projects_04/Project_01/Index/index.html` holds one line of placeholder text. | Fill the files or remove them. | Low |
| R-06 | GitHub profile search is not finished. | `95+Projects/Github Profile Search/script.js` only sets the base URL. No request or rendering code exists. | Add the request, error handling and rendering. | Medium |
| R-07 | Broken script path in editor tooling. | `.vscode/package.json` defines a `start` script that runs a date.js file in a Day2 folder. That file does not exist. The real file is `JavaScript Introduction/Day 2/Dates.js`. The file also makes the folder look like an npm project, which it is not. | Fix the path or remove the script. | Low |
| R-08 | README lists folders that do not exist. | `README.md` names a CSS Introduction folder, a Problem Solve Using JS DSA folder, a Roshni folder and a Project_2 folder inside 95+Projects. None is in the repository. The Roshni folder was deleted in commit `57abb11`. | Remove the rows or add the folders. | Low |
| R-09 | Runtime depends on third-party hosts, with no integrity pinning. | Video.js from the CDN, an HLS demo stream, Google Fonts and two public APIs. Public APIs may rate-limit unauthenticated calls (inferred). Several pages do not check the response status. | Keep the CDN version pinned. Add `integrity` attributes to CDN tags. Check response status and handle failed requests. | Medium |
| R-10 | No `integrity` attribute on the CDN tags. | `Projects Using HTML CSS & JavaScript/Youtube VIdeo Play/index.html`. | Add subresource integrity hashes, or vendor the files. | Low |
| R-11 | No automated tests. | No test files or test runner in the repository. The root `test.js` is a console demo. | Add a small browser test for each interactive page, or a link check for the lesson files. | Medium |
| R-12 | Folder names with trailing spaces and symbols. | `DOM /`, `API /`, `Projects Using HTML CSS & JavaScript/`, `95+Projects/`. | Rename folders in a planned change, and update the links that depend on them. | Low |
| R-13 | A form that looks secure but does nothing. | `AIUB/Lab Task 0/index.html` has a password field and posts to `#`. | Add a note in the lesson that the form does not send data. | Low |
| R-14 | Root notes use wiki links. | `ARCHITECTURE.md` uses double-bracket wiki links that work only in an Obsidian vault. | Replace them with normal relative links, or keep the note as a vault page. | Low |

Related: [10. Quality requirements](10-quality-requirements.md), [8. Crosscutting concepts](08-crosscutting-concepts.md).

**Evidence:** `test.js`, `JavaScript Introduction/Day 0/Intor_Basic.js`, `95+Projects/`, `DOM /05_Event/Events.html`, `DOM /04_Projects_04/Project_01/main.html`, `.vscode/package.json`, `README.md`, `ARCHITECTURE.md`, `AIUB/Lab Task 0/index.html`

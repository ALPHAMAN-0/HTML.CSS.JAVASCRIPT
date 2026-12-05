# 8. Crosscutting concepts

This section lists the concepts that run through several lessons. Each row says how the repository handles it and where the evidence is.

| Concept | How the repository handles it | Evidence |
|---------|-------------------------------|----------|
| Authentication and authorisation | Not applicable: there is no login and no server. The lab form in `AIUB/Lab Task 0/index.html` has a password field, but its `action` is `#`, so it sends nothing. | Form markup in that file. |
| Credentials | Two tracked files hold a plaintext password variable and an account email literal. They are printed to the console and not used for authentication. See [§11](11-risks-and-technical-debt.md), R-01. | `test.js`, `JavaScript Introduction/Day 0/Intor_Basic.js`. Values are not copied here. |
| Input validation | HTML attributes only in the forms (`required`, `type="email"`). The price slider checks bounds in script: minimum 0, maximum 10000, gap 500. | `AIUB/Lab Task 0/index.html`, `95+Projects/Project_1(Price Range Slider with Min-Max Input using HTML CSS and JavaScript)/script.js` |
| Error handling | A `catch` on the promise chain in `DOM /08_Promise on Javascript/promises.js`. A `try` and `catch` in the fetch example in `HTML Introduction/index.html`. No error handling in `API /Get Request.html` or in the XMLHttpRequest example. | Source files named. |
| User feedback | `alert()` for out-of-range prices in the price slider. | `95+Projects/Project_1(Price Range Slider with Min-Max Input using HTML CSS and JavaScript)/script.js` |
| Logging | `console.log`, `console.error` and `console.table`. No logging library. | Many lesson files. |
| Persistence | Not applicable: no database, `localStorage`, `sessionStorage`, cookies or files written by the pages (repository-wide search for these APIs found none in the lesson code). | Repository-wide search. |
| Styling | One CSS file per mini project and no shared stylesheet. The GitHub search page imports a Google font. | `95+Projects/Github Profile Search/style.css` |
| Internationalisation | Not applicable: the pages are in English (`lang="en"`) with no translation layer. Some pages have no `lang` attribute. | HTML `lang` attributes. |
| Third-party scripts | The video demo loads Video.js with `link` and `script` tags. The tags have no `integrity` attribute. | `Projects Using HTML CSS & JavaScript/Youtube VIdeo Play/index.html` |
| Testing | No automated tests. See [10](10-quality-requirements.md) and the [RTM](../05-rtm/README.md). | No test runner or test files. The root `test.js` is a console demo. |

Related: [7. Deployment view](07-deployment-view.md), [11. Risks and technical debt](11-risks-and-technical-debt.md).

**Evidence:** `AIUB/Lab Task 0/index.html`, `95+Projects/Project_1(Price Range Slider with Min-Max Input using HTML CSS and JavaScript)/script.js`, `DOM /08_Promise on Javascript/promises.js`, `HTML Introduction/index.html`, `API /Get Request.html`, `95+Projects/Github Profile Search/style.css`, `test.js`

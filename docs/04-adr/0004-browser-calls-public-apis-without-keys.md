---
status: accepted
date: 2026-01-30
decision-makers: project maintainers
---

# Browser calls public APIs without keys

## Context and Problem Statement

Several pages fetch data from public web APIs: the JSONPlaceholder users endpoint and the GitHub REST API. The repository has no server, so it has nowhere to keep a secret. How should the pages authenticate to these APIs?

## Decision Drivers

* The repository is public, so nothing secret can be committed
* The lessons should run from files alone, with no setup
* Only public, read-only endpoints are needed

## Considered Options

* Browser code calls the public endpoints directly over HTTPS, with no credentials
* A backend proxy that holds an API key (inferred)
* Authenticated GitHub requests with a personal token in the page (inferred)

## Decision Outcome

Chosen option: "Browser code calls the public endpoints directly over HTTPS, with no credentials", because the repository has no server and no secret store, and the lessons are meant to run from files alone. No request carries a key or a token.

### Consequences

* Good, because the pages hold no API keys and need no setup.
* Bad, because the pages fail without network access and cannot be used offline.
* Bad, because the GitHub endpoint allows only unauthenticated calls, which are subject to rate limits (inferred).
* Bad, because several pages do not check the response status. See [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), item R-09.

### Confirmation

Tracked files hold no key or token. `git grep` for the environment variable names and for `Authorization` headers finds none. A new call that needs a credential would change this decision and needs a new ADR.

## Pros and Cons of the Options

### A backend proxy that holds an API key (inferred)

* Good, because keys stay off the client, and rate limits could be managed on the server.
* Bad, because it needs a server, hosting and a secret store. None exists here.

### Authenticated GitHub requests with a personal token in the page (inferred)

* Good, because the GitHub rate limits are higher for authenticated calls.
* Bad, because a token in client code is visible to anyone who reads the page, and it would end up in the repository history.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. The date is the first commit that adds an API call (`92fe3a7`, `API /Get Request.html`, 2026-01-30). Evidence: `API /Get Request.html` (JSONPlaceholder), `DOM /08_Promise on Javascript/promises.js` (JSONPlaceholder, active `fetch` call), `HTML Introduction/index.html` (GitHub API), `DOM /07_API request and V8 engine/API_Request.html` (GitHub API), `95+Projects/Github Profile Search/script.js` (GitHub base URL only). The original reasoning was not recorded; points marked (inferred) are reconstructed.

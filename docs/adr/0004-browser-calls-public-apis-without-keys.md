# ADR-0004: Browser calls public APIs without keys

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

Several pages fetch data from public web APIs. `API /Get Request.html` calls the JSONPlaceholder API. `DOM /07_API request and V8 engine/API_Request.html`, `DOM /08_Promise on Javascript/promises.js` and `HTML Introduction/index.html` call the GitHub API. The repository has no server, so it has nowhere to keep a secret. No request carries a key or a token.

## Decision

Browser code calls public API endpoints directly over HTTPS, with no credentials.

## Alternatives Considered

### Alternative 1: A backend proxy that holds an API key
- **Pros**: Keys stay off the client. Rate limits could be managed on the server.
- **Cons**: Needs a server, hosting and a secret store. None exists in this repository.
- **Why not**: (inferred) The lessons are meant to run from files alone.

### Alternative 2: Authenticated GitHub requests with a personal token in the page
- **Pros**: Higher rate limits for GitHub calls.
- **Cons**: A token in client code is visible to anyone who reads the page. It would also end up in the repository history.
- **Why not**: (inferred) The repository is public, and a token in the page would leak.

## Consequences

### Positive
- The repository holds no API keys.
- The pages need no setup.

### Negative
- Calls fail without network access, and the pages cannot be used offline.
- The GitHub search page sets a public endpoint as its base URL. Unauthenticated calls to that endpoint are subject to rate limits (inferred).

### Risks
- Public APIs can change or go away. Several pages do not check the response status. See [R-09 in the risks section](../architecture/11-risks-and-technical-debt.md).

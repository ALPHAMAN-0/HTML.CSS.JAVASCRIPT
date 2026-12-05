# 10. Quality requirements

The repository defines no quality goals or measures. The tree and scenarios below are inferred from the code (inferred). No measured values exist. The status column says how each scenario was checked: "Read" means the code was read and nothing was run.

## Quality tree

```mermaid
flowchart TD
    q["Quality"]
    q --> learn["Learnability"]
    q --> port["Portability"]
    q --> acc["Correctness of examples"]
    q --> sec["Security"]
    q --> maint["Maintainability"]
    learn --> qs1["QS-01"]
    port --> qs2["QS-02"]
    acc --> qs3["QS-03"]
    sec --> qs4["QS-04"]
    maint --> qs5["QS-05"]
```

## Quality scenarios

| ID | Quality | Scenario | Current state | Status | Related requirement |
|----|---------|----------|---------------|--------|---------------------|
| QS-01 | Learnability | A learner double-clicks `AIUB/Lab Task 0/index.html` and the page renders with no server and no install. | The page has no external dependency. | Read | [NFR-01](../05-rtm/README.md#non-functional-requirements) |
| QS-02 | Portability | A learner opens `DOM /05_Event/Events.html` in a current desktop browser. | The page uses plain DOM code and needs no build. It also loads two images from an `Image/` folder that is missing. | Partial | [NFR-02](../05-rtm/README.md#non-functional-requirements) |
| QS-03 | Correctness | Each example loads all of its own assets and styles. | The price slider page links a stylesheet that does not exist. Several DOM and AIUB pages are empty or have broken links. See [§11](11-risks-and-technical-debt.md). | Not met | FR-04, FR-11, FR-13, FR-15 in the [RTM](../05-rtm/README.md) |
| QS-04 | Security | No login credentials are stored in repository files. | Two tracked files hold a plaintext password variable and an account email literal. | Not met | None stated (see [RTM](../05-rtm/README.md#requirements-not-in-this-matrix)) |
| QS-05 | Maintainability | A new lesson is added by creating a new folder, with no change to shared code. | There is no shared code, so the change is local. | Read | [NFR-03](../05-rtm/README.md#non-functional-requirements) |

## Targets for the next review

These targets follow from the scenarios above. They are not measured today.

- Each example opens without missing files (QS-03).
- No credentials appear in tracked files (QS-04).
- Each example is checked in one browser before release (QS-02).

Related: [1. Introduction and goals](01-introduction-and-goals.md), [11. Risks and technical debt](11-risks-and-technical-debt.md).

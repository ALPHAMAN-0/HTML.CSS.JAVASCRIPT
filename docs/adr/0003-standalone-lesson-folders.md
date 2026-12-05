# ADR-0003: Standalone lesson folders

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

The repository covers many topics in a set order: HTML, JavaScript by day, then the DOM lessons 01 to 14. The README asks learners to work through the DOM lessons in order. Each lesson is an example that a learner runs alone. Folder names carry the order, such as `01_All DOM selector` and `Day 4`.

## Decision

We give each lesson or project its own folder. The folder holds the HTML, CSS and JavaScript for that lesson. No lesson imports code from another lesson. Folder names carry a number prefix where order matters.

## Alternatives Considered

### Alternative 1: One shared app with a menu and a router
- **Pros**: One place for shared styles and shared helpers. A menu could show progress.
- **Cons**: One broken lesson can break the app. A learner has to understand the app before the lesson.
- **Why not**: (inferred) The repository is a set of examples, not one product.

### Alternative 2: One folder with all files for a topic, no sub-folders
- **Pros**: Flat, easy to search.
- **Cons**: Files for different lessons would mix, and the order would be harder to see.
- **Why not**: (inferred) The numbered folders make the order visible.

## Consequences

### Positive
- Each lesson can be read and run on its own.
- New lessons are added as new folders, with no change to shared code.

### Negative
- Styles and helper code are repeated across folders.
- Some folder names do not follow the number prefix, and some have spaces or trailing spaces.

### Risks
- Repeated code can drift. A fix in one lesson is not applied to the others.

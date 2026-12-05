---
status: accepted
date: 2026-01-25
decision-makers: project maintainers
---

# Standalone lesson folders

## Context and Problem Statement

The repository covers many topics in a set order: HTML, then JavaScript by day, then the DOM lessons 01 to 14. The README asks learners to work through the DOM lessons in order. Each lesson is an example that a learner runs alone. How should the lessons be organised so that each one stands alone and the order stays visible?

## Decision Drivers

* A learner can run and read one lesson without the others
* The learning order must be visible in the folder names
* A broken lesson should not break another lesson

## Considered Options

* One folder per lesson or project, with no code shared between folders
* One shared app with a menu and a router (inferred)
* One flat folder per topic, with no sub-folders (inferred)

## Decision Outcome

Chosen option: "One folder per lesson or project, with no code shared between folders", because each lesson can be read and run alone, and the number prefixes (`Day 0`, `01_All DOM selector`) show the order.

### Consequences

* Good, because each lesson can be read and run on its own.
* Good, because a new lesson is a new folder, with no change to shared code.
* Bad, because styles and helper code are repeated across folders.
* Bad, because some folder names break the pattern: `DOM /13_Getters and setters/` has a nested `14_Lexical scope and closure` folder, and some folder names carry trailing spaces.

### Confirmation

Lesson pages in `JavaScript Introduction/`, `DOM /` and `95+Projects/` have no `import` or `script src` that points into another lesson folder. A review of a new lesson checks this. The number prefixes are visible in the folder listing.

## Pros and Cons of the Options

### One shared app with a menu and a router (inferred)

* Good, because styles and helper functions live in one place, and a menu could show progress.
* Bad, because one broken lesson can break the app, and a learner must understand the app before the lesson.

### One flat folder per topic (inferred)

* Good, because it is flat and easy to search.
* Bad, because files for different lessons mix, and the order is harder to see.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. The date is the first commit that adds a lesson folder (`55def6e`, `JavaScript Introduction/Day 0/`, 2026-01-25). Evidence: `JavaScript Introduction/Day 0/Intor_Basic.js`, `DOM /01_All DOM selector/one.html`, `95+Projects/Github Profile Search/`. The original reasoning was not recorded; points marked (inferred) are reconstructed.

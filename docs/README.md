# Documentation index

This folder holds the architecture documentation, the decision records and the requirements traceability matrix for the HTML.CSS.JAVASCRIPT repository. The repository is a collection of static HTML, CSS and JavaScript practice pages. The documents were reconstructed from the code on 2026-12-05.

## What each folder holds

| Folder or file | Holds |
|----------------|-------|
| [architecture/](architecture/README.md) | arc42 architecture documentation, 12 sections (introduction, constraints, context, solution strategy, building blocks, runtime, deployment, crosscutting concepts, decisions, quality, risks, glossary) |
| [adr/](adr/README.md) | Architecture decision records: the index, the blank template and the accepted decisions |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix: each requirement linked to its design, code, tests and status |

## Existing notes outside this folder

The repository already has a few notes at its root. They are not copied into this folder.

- [../README.md](../README.md) is the learner-facing overview and folder list.
- [../ARCHITECTURE.md](../ARCHITECTURE.md) is a short architecture note with a directory map.
- [../CLAUDE.md](../CLAUDE.md) is an instruction file for AI coding agents.

## Docs as code

- Docs live in the repository next to the code. They are Markdown files with Mermaid diagrams.
- A change to the code that alters its structure, behaviour or requirements updates the matching doc in the same pull request.
- A new architectural decision gets a new ADR in [adr/](adr/README.md). An accepted ADR is never rewritten. To change a decision, write a new ADR that supersedes it and mark the old one as superseded.
- Every new requirement gets a row in the [traceability matrix](requirements/traceability-matrix.md).
- Diagrams use Mermaid so that they render on GitHub and need no separate tool.
- Each doc links to related docs with relative links.

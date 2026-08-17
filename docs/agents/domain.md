# Domain Docs

This repository uses a single domain context.

## Read before planning or implementation

- Read the root `CONTEXT.md` for the canonical domain vocabulary.
- Read the ADRs under `docs/adr/` that affect the area being changed.
- Read the current PRD under `docs/spec/` when implementing a product slice.

If one of these locations is absent, continue without inventing a replacement document. Create or amend domain documentation only when a real term or decision is resolved.

## Vocabulary

Use terms exactly as defined in `CONTEXT.md`. Avoid synonyms explicitly listed under `_Avoid_`. If a necessary concept is missing, surface the gap and resolve it through domain modeling before introducing competing terminology.

## ADR conflicts

If proposed work contradicts an accepted ADR, call out the conflict and identify the ADR before proceeding. Do not silently override an accepted decision.

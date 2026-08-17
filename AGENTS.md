# Agent Instructions

## Agent skills

### Issue tracker

Project work and PRDs are tracked in GitHub Issues for `MIchale-GPT/caiwu_wenshu`; external pull requests are not treated as incoming feature requests. See `docs/agents/issue-tracker.md`.

### Triage labels

The repository uses the default Matt Pocock engineering-skill label vocabulary. See `docs/agents/triage-labels.md`.

### Domain docs

This is a single-context repository. Read the root `CONTEXT.md` and relevant decisions under `docs/adr/` before planning or changing behavior. See `docs/agents/domain.md`.

## Repository safety

- Never commit credentials, `.env` files, database contents, uploaded documents, logs, generated vector indexes, or externally mounted model files.
- Treat `docs/adr/` as accepted architecture decisions. Surface conflicts explicitly instead of silently overriding them.
- Keep browser-facing access behind the product backend; internal service endpoints must not be exposed through the frontend.

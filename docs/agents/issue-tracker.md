# Issue tracker: GitHub

Issues and PRDs for this repository live in GitHub Issues at `MIchale-GPT/caiwu_wenshu`. Use the GitHub CLI (`gh`) for issue operations after authenticating it for the repository owner.

## Conventions

- Create an issue with `gh issue create --title "..." --body-file <file>`.
- Read an issue and its comments with `gh issue view <number> --comments`.
- List issues with `gh issue list` and request JSON output when another skill needs structured data.
- Comment with `gh issue comment <number> --body-file <file>`.
- Apply or remove labels with `gh issue edit <number> --add-label "..."` or `--remove-label "..."`.
- Close an issue with `gh issue close <number> --comment "..."`.
- Infer the repository from the configured Git remote when running inside this checkout.

## Pull requests as a triage surface

External pull requests are not treated as incoming feature requests. Collaborator PRs can still be reviewed explicitly, but `/triage` does not add them to the issue request queue.

## When a skill says “publish to the issue tracker”

Create a GitHub Issue in `MIchale-GPT/caiwu_wenshu`. If authenticated GitHub Issue tooling is temporarily unavailable, preserve the complete artifact under `docs/spec/` and publish it once tooling is restored; do not discard or shorten the local artifact.

## When a skill says “fetch the relevant ticket”

Run `gh issue view <number> --comments` and include labels in any structured result used by an automation.

## Wayfinding operations

If `/wayfinder` is used later, keep the map and tickets as GitHub Issues. Prefer native sub-issues and issue dependencies; where unavailable, use task-list links in the map plus a `Blocked by` section in each ticket.

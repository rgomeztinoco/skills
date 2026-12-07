---
name: implement
description: "Implement work from a specification or tickets through verification, review, and ready pull requests."
---

First assign yourself to the issue.

## Pull request plan

Before coding, default to one pull request for the requested deliverable. Use commits to organize implementation steps. Keep code, tests, and documentation for the same behavior together, including changes that span multiple screens or code layers.

If the user or repository requires a stack, or a split materially improves review or rollout, plan the fewest layers that achieve that benefit. Give each layer a concrete reason to review or merge separately, such as a separately deployable migration, distinct reviewer ownership, or a diff too large to review as a whole. Make each layer verifiable against its base and keep changes that need to ship together in the same layer.

## Implementation

Implement the work described by the user in the spec or tickets.

Use `/tdd` at agreed seams when a focused failing test can express the behavior.

After each coherent change, run the relevant test file and typecheck. Run the full test suite once at the end.

Show the changes, run the application and visually verify them, include screenshots or recordings in your response and in the pull request. Showing your work in a visual manner helps reviewers understand the impact of your changes and is really important.

When implementation and checks are complete, run `/code-review` and address its findings.

## Submission

Use the repository's normal pull request workflow for a single branch. For a planned stack, create and submit the chain through the repository's stack tool.

- **Graphite** when the repo is initialized for it (`.git/.graphite_repo_config` exists). Use `gt`.
- **GitHub** otherwise. Follow the `gh-stack` skill for commands and dependency order, using the layer boundaries from the plan above.

Document changes, relevant context, visual evidence and concerns in each pull request.
Show the work in a visual manner, with screenshots or recordings, to help reviewers understand the impact of your changes.

## Ready

Publish as ready once implementation, checks and code review are complete. Follow the `pr-ready` skill until every submitted pull request has green CI and all review comments addressed, including comments from the repo's review bots.

The work is done only when every pull request is ready. Then close the issue.

When an owner decision blocks the work, publish as draft, report the question and the pull requests it blocks, and stop.

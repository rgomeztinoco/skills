---
name: review-pr
description: "Review a pull request or stack before merge, fix confirmed findings, and drive every layer to ready. Show visual evidence and report findings with their outcomes. Supports explicitly read-only reviews."
---

# Review PR

Review one pull request or a whole stack as a single change at the tip. A normal review includes fixing confirmed findings and getting every pull request ready.

## Setup

Collect the pull requests. Given one layer of a stack, find the rest: `gh stack view --json`, `gt log` on Graphite, or follow the base branches. Check out the tip branch in its own worktree. Done when you hold every pull request bottom to top with its link, title, base and head.

## Review

1. **Code.** Run `/code-review` on the tip against its merge-base with trunk, using the linked issues as the spec. Use its findings as input to Fix and verify.
2. **Visual.** Start the app at the tip with the project's dev command, seed the data the change needs, and exercise every user-facing change. Take a screenshot of each changed screen or state, and a recording of each flow, interaction or animation; use the harness's browser preview and recording tools when it has them, otherwise Playwright. Where the change alters existing UI, capture trunk too, as before and after. For a change with no UI, show its observable effect: an API response, CLI output, a log line. Done when every user-facing change in the stack has visual evidence, or a stated reason why it can't be shown.
3. **Status.** Check each pull request against the ready definition in the `pr-ready` skill: checks, review bots, unaddressed comments, conflicts, draft state. Done when every pull request has a status.

## Fix and verify

For an explicitly read-only review, proceed to Report after reviewing.

Verify the findings and fix each confirmed issue within scope in the layer that owns the code. Run the relevant tests and refresh visual evidence for affected behavior. Commit the fixes and use the repository's workflow to restack and push affected branches.

Run `pr-ready` for every pull request. Fix actionable failures and review feedback as they arrive. Complete all work you can before handing back an owner decision or access blocker. Finish when every pull request is ready or each remaining action has a specific blocker.

## Report

Keep the report in this conversation. Post it to GitHub only when the owner asks.

- **Findings** ranked by severity, with the pull request title and link, what changed, and how the fix was verified. For findings left open or dismissed, explain why and give any specific owner action needed. For a read-only review, give the proposed fixes.
- **Summary** of the change under review.
- **Pull requests** with title, link, current check and review status, and readiness for each layer.
- **Visuals** with inline screenshots using absolute paths and links to recordings.

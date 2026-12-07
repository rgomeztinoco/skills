---
name: pr-ready
description: "Drive open pull requests to ready: CI green and every review comment addressed, waiting for the repo's review bots. Use after opening or pushing to PRs, before reporting PR work as done, or when asked to get PRs green or address review comments."
---

# PR ready

A pull request is **ready** when, on its current head commit:

- every check has finished and none failed;
- every review bot the repo uses has finished reviewing;
- every review thread, review body and conversation comment is addressed: fixed and its thread resolved, or answered with the reason it was declined;
- it is not a draft and merges cleanly into its base, which is the layer below it in the stack, or trunk.

A stack is ready when every layer is.

## Find the review bots

Look for the bots the repo expects: config files such as `.coderabbit.yaml`, `.greptile/`, `bugbot` or `.github/copilot-*`, and bot authors among the reviews and comments on the last few merged pull requests. No bot found means nothing to wait for. Done when you can name each bot or confirm there are none.

## Loop

1. **Inspect** the checks, reviews, draft state, and mergeability on each current head. Work through actionable items on all layers before waiting.
2. **Fix failed checks and conflicts.** Read failure logs (`gh run view <run> --log-failed`), reproduce locally, and fix in the layer that owns the cause. Rerun a failure that looks flaky once. A failure also present on trunk goes to the owner. Update the affected branch from its base and resolve conflicts within scope.
3. **Address comments.** Read every unresolved thread and comment:

   ```bash
   gh api graphql -F owner=<owner> -F repo=<repo> -F n=<number> -f query='
     query($owner:String!,$repo:String!,$n:Int!){repository(owner:$owner,name:$repo){pullRequest(number:$n){
       reviewThreads(first:100){nodes{id isResolved isOutdated path line
         comments(first:20){nodes{author{login} body url}}}}}}}'
   gh pr view <pr> --json reviews,comments
   ```

   Fix and verify valid points in the layer that owns the code. Reply with the reason to points you decline. Leave comments that need an owner decision open and report them.
4. **Publish fixes.** Use the repository's workflow to restack and push affected branches when their heads change. Resolve fixed threads after pushing (`resolveReviewThread` mutation with the thread ID). Mark completed drafts ready according to the repository's workflow so review can start.
5. **Wait** when checks or bot reviews on the current head are the only remaining work you can advance. Use the harness's pull request watch tool when available. Otherwise use `gh pr checks <pr> --watch`, then check the reviews. Return to step 1 when checks, reviews, or heads change.

Done when every pull request is ready, or each remaining action requires an owner decision or is blocked by access or an external failure. Report each pull request's state and the action needed to clear each blocker.

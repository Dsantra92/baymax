# Baymax research baseline

Can one engineer account for 1,000 pull requests in a day and still catch the one implementation that breaks an agreed decision? Test whether reviewing the shared decision first saves attention without hiding exceptions.

This is a product hypothesis for an individual GitHub reviewer. The evidence below comes from product documentation and Potpie source code. We have no measured throughput or user study results yet.

## A reviewer has two separate questions

1. Should we make this choice? A decision can precede any code. Show the proposal, scope, rationale, rejected alternatives, owner, and evidence. Let me endorse it, challenge it with a reason, or defer it until a named question has an answer.
2. Does this revision implement the choice? Show what changed, which constraints apply, and where the tests demonstrate the behavior. Let me review the diff, request changes, or select the revision for merge.

Endorsing a decision grants no GitHub approval. Merging a PR does not settle a disputed decision. Keep a personal opinion separate from the decision owner's recorded outcome.

## Existing tools cover parts of the workflow

| Source | Observed behavior | What to test in Baymax |
| --- | --- | --- |
| [Graphite PR inbox](https://graphite.com/docs/use-pr-inbox) | Sections organize PRs by review state across selected repositories. | Add a Decisions view beside PRs. Keep one count per distinct PR even if it touches several decisions. |
| [Greptile custom standards](https://www.greptile.com/docs/code-review/custom-standards) | Review standards can vary by directory and repository. | Show why a constraint applies and let the reviewer dispute the match. |
| [GitHub merge queues](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue) | GitHub checks changes against the target branch and earlier queued changes on supported repositories. | Show queue state separately from personal readiness. Never label a local hold as a repository block. |
| [Potpie context retrieval](https://docs.potpie.ai/cli/how-to-use) | Review intent retrieves scoped context. Users can record a decision. | Start with prior decisions and return the reviewer's confirmed reasoning to Potpie when they choose to publish it. |

The comparison leaves an open question: how often does a reviewer repeat the same reasoning across PRs? Measure that frequency before investing in batch actions.

## The first prototype should expose exceptions

Start with a read-only replay. The overview counts distinct open PRs, PRs waiting on me, and unresolved decisions. Show when each repository last synced and flag incomplete counts. Selecting a count opens the corresponding inbox filter.

The inbox switches between PRs and decisions without losing the selected repository or time window. Surface conflicts and missing evidence before routine matches. Keep unlinked PRs visible. A reviewer can split a mistaken group and revisit the original diff.

In the review pane, put the decision beside the behavior change. Link each claim to the exact source revision. On return, show new commits, changed decisions, and invalidated evidence since the last visit. See the [Potpie walkthrough](potpie.md).

The merge pane previews selected heads, personal holds, GitHub checks, required reviews, and queue position where available. In a later write-enabled version, refresh permissions, head, and checks before each action. Stop on drift and report each result separately. Do not promise atomic merges across repositories.

## The daily target depends on how often work repeats

Eight hours leave 28.8 seconds per PR with no breaks. In one hypothetical day, 30 deep reviews at 8 minutes consume four hours. Another 120 individual reviews at 1 minute consume two hours. That leaves two hours for 850 PRs, or 8.5 seconds each. Even 25 groups at 4 minutes each leave only 20 minutes for interruptions.

If most PRs require independent judgment, report the backlog. Count a PR as triaged only when it has an explicit disposition and reason. Report deferred, human-reviewed, policy-handled, and merged totals separately. Never count a generated summary as a review.

## Compare the same work with and without decision grouping

1. Sample a week of authorized PR history. Reconstruct only the evidence available at each review time. Have maintainers label shared decisions, exceptions, and unrelated lookalikes before the replay.
2. Compare a PR inbox with summaries against the same inbox with decision grouping. Alternate the order across reviewers and use matched, disjoint sets so nobody sees the same answer twice.
3. Time the first correct identification of the highest-priority issue and the total active minutes per 100 PRs. Ask reviewers to explain the decision and name the exception without reopening the summary.
4. Count missed conflicts, false links, unlinked PRs, and incorrect ready recommendations. Inspect each error against the original evidence. Report raw counts alongside rates.
5. Repeat with a 1,000-PR synthetic workload that includes unrelated changes, stale decisions, missing access, and commits after review. Use this run to test navigation and counting separately from real review quality.

Advance to a write-enabled pilot only if grouping saves time without increasing missed conflicts in the replay. Any critical exception marked ready stops the pilot. A clean replay alone cannot establish production safety.

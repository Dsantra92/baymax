# Who already reviews decisions alongside code?

Aviator comes closest to the proposed Baymax workflow. Its reviewers can challenge a decision, approve several PRs, and queue a stack. A decision tab beside a diff would give them little reason to switch.

Test Baymax with an engineer responsible for a migration across repositories. Start with a Potpie decision that changed overnight. Show which earlier assessments need another look, which still hold, and which PRs lack evidence. This question matters even when every branch is unchanged.

This comparison uses first-party documentation and product pages reviewed on December 29, 2026. It describes published workflows. We did not run the products or verify plan access, speed, or accuracy. An unanswered question below is a test for a trial, not a claim that a feature is absent.

## Three products set the bar

| Product | What the reviewer starts with | What brings work back | Question for a trial |
| --- | --- | --- | --- |
| Aviator | A review containing one or more PRs | A reviewer can reopen a settled decision with a reason. | Can a changed external decision bring back independent reviews from different authors? |
| CodeRabbit | A ranked queue across repositories | Changed findings, issue priority, dependencies, or merges can change the order. | Can a policy revision alone identify stale judgments without a new push? |
| Compadr | A reference from a decision to code | Code changes after a person checked a reference can raise a new signal. | Can a reviewer work backward from a revised rule to open PRs that never cited it? |

### Aviator distinguishes a decision from an approval

[Aviator decisions](https://docs.aviator.co/review/concepts/decisions) belong to a single review. A reviewer can distinguish an intentional behavior from an accepted risk or a follow-up. A follow-up is settled because someone chose to defer the work. An open question still needs an answer.

[The review workflow](https://docs.aviator.co/review/concepts/decisions/working-with-decisions) credits people and agents separately. Reviewers can reopen a decision without changing the verification check. [Approving a review](https://docs.aviator.co/review/reviewing/commenting-approving-and-merging) can approve several PRs. Queuing a stack can include PRs outside that review, with confirmation.

Baymax should show three distinct sets before an action: PRs the decision affects, revisions I inspected, and PRs GitHub would act on. A shared decision can span independent releases. Never derive a merge selection from decision membership.

### CodeRabbit makes a ranked inbox a strong control

[Triage](https://docs.coderabbit.ai/triage) puts open PRs across repositories in one queue. [Its priority rules](https://docs.coderabbit.ai/triage/prioritization) combine issue severity, linked issue priority, and the number of blocked PRs. A model verdict can override that score. A manual priority wins over both. A recommendation to close duplicate work stays separate from [automation that acts on it](https://docs.coderabbit.ai/triage/rules).

Compare Baymax against a reviewer who already knows which PR unblocks the most work. If five PRs depend on one unresolved compatibility question, show the question once with five affected PRs. Keep the urgent PR visible even when its decision group ranks lower.

### Compadr tracks what a person actually checked

[Compadr drift tracking](https://compadr.io/docs/drift/) records the date of the checked commit for a particular citation. A later code change can raise the signal again. [Its CI check](https://compadr.io/docs/check/) distinguishes broken references from probable drift that needs human review.

In Baymax, retain the exact claim a reviewer checked. A citation can still resolve while the behavior contradicts the latest decision. Conversely, a moved file can break the citation while preserving the behavior. Show those as different problems.

## Grouping changes the question a reviewer can answer

| Starting point | Documented workflow | Where to use it in Baymax |
| --- | --- | --- |
| Review state | [Graphite](https://graphite.com/docs/use-pr-inbox) supports custom, ordered inbox sections and shareable filters. | Keep a personal view of work waiting on me, including PRs without decisions. |
| Ticket | [Ensemble](https://ensemble.ac/dashboard) presents PRs across repositories grouped by ticket with readiness per row. | Use ticket groups as a cheap comparison. A migration can span tickets, and a ticket can contain unrelated choices. |
| Related code | [Devin Review](https://docs.devin.ai/work-with-devin/devin-review) explains groups of related changes within a PR beside the diff. | Open the relevant code group when the reviewer challenges a claim. |
| File revision | [Reviewable](https://docs.reviewable.io/files) shows files across revisions and lets reviewers filter by review state. | Let me see what changed since I checked the evidence, even if the PR title stayed the same. |
| New push | [GitHub Copilot](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-code-review) supports manual re-review and configurable review of new pushes. | Show which head the last review covered. A previous comment alone tells me little about the current head. |

These groups overlap. Two PRs can share an issue, implement different decisions, and depend on the same library. Preserve one PR identity and let the reviewer switch views without losing the selected revision.

## Cross-repository context already exists

[Greptile repository clusters](https://www.greptile.com/docs/code-review/cross-repo-context) give each member read-only context from related repositories. Administrators manage clusters. [CodeRabbit](https://docs.coderabbit.ai/knowledge-base/multi-repo-analysis) uses linked repositories to find problems such as API mismatches. [Qodo](https://docs.qodo.ai/governance/cross-repo-code-review) documents automatic and manual repository relationships. It also uses [explicitly linked PRs in the same repository](https://docs.qodo.ai/code-review/use-qodo-in-prs/use-related-prs-as-review-context) as review context.

For an individual, start with accessible evidence. A client on the default branch and a proposed client fix on an open branch answer different questions. Show whether the producer can ship today and whether the proposed pair would work together. If the client is inaccessible, leave compatibility unknown. Never present a proposed fix as deployed behavior.

## Decision checks and merge queues answer different questions

[EventCatalog](https://www.eventcatalog.dev/docs/development/agents/set-up-adr-compliance) checks changed code against selected architecture decisions and comments with the conflicting line and a suggested fix. It leaves merges alone. [Verdica](https://verdica.cloud/) describes repository decisions with path scopes and opt-in blocking per decision. A team with stable, explicit rules can start there.

[GitHub merge queues](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue) test against the target branch and earlier queue entries. [Trunk](https://docs.trunk.io/merge-queue/optimizations/batching) tests compatible PRs together. [Mergify](https://docs.mergify.com/merge-queue/batches/failures/) tests progressively longer prefixes of a failed batch to isolate where it breaks. A change can fail only in combination with an earlier one.

Use the host queue for integration checks. Baymax should explain why a reviewer might hold a green PR and why a failed batch does not implicate every member. A personal hold changes Baymax's recommendation. Only an enforced repository rule can guarantee that other merge paths respect it.

## When to use an existing tool instead

- If a reviewer mainly loses time finding the next PR, try a filtered or ranked inbox first.
- If the author already packages every related change into one review, compare directly with Aviator before building another decision editor.
- If the rule is stable and mechanically testable, add a repository check. Repeated human interpretation wastes time.
- If approved PRs spend most of their time waiting for CI, investigate queue configuration before changing review software.

Proceed with a Potpie-based view only if reviewers repeatedly reconstruct the same choice across independent reviews. The [replay](replay.md) tests whether that view adds anything beyond tickets, priority, and linked context.

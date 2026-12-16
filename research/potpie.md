# Reviewing a Potpie decision alongside code

Potpie supplies decision history. Baymax proposes links to current work and stores the individual's review. GitHub controls PR approval and merge eligibility. Keep those three records independent.

## One decision can explain several changes

Potpie's [ADR-0013](https://github.com/potpie-ai/potpie/blob/5cffd492df35bd09b1531a88d0dccc685d06e0a6/spec/decisions/ADR-0013-remove-neo4j-graph-backend.md) records an accepted decision to remove the Neo4j backend. An explicit `neo4j` setting must fail when the backend is built. An unset setting selects FalkorDB for ingestion. The standalone app can pass liveness before it builds the backend.

These hypothetical PRs illustrate what a reviewer should see under that decision:

| Change | Assessment | Evidence the reviewer needs |
| --- | --- | --- |
| A removes the adapter and rejects the old setting. | Consistent with the explicit-setting rule. | A test that builds the backend with the old value and checks the failure. |
| B silently maps the old setting to FalkorDB. | Conflicts with the same rule even if CI passes. | The fallback branch and the exact decision text. Ask whether the owner intends to change the compatibility policy. |
| C checks only that the HTTP app is live. | Insufficient evidence about backend selection. | A request that actually builds the graph backend. |

Start with B. The reviewer can challenge the implementation or propose a revised decision. Keep A available for separate code review. Ask for evidence on C. A single group approval would erase these distinctions.

## Potpie supplies candidates, not proof of applicability

The [CLI guide](https://docs.potpie.ai/cli/how-to-use) documents `potpie resolve` with review intent and context families. A first integration experiment in an authorized Potpie workspace can use this query:

```sh
potpie resolve 'Review ingestion graph backend selection for explicit and unset settings' --intent review --include code,history,decisions --json
```

The [decision reader](https://github.com/potpie-ai/potpie/blob/5cffd492df35bd09b1531a88d0dccc685d06e0a6/potpie/context-engine/src/potpie_context_engine/application/readers/decisions.py) ranks `DECIDED` and `AFFECTS` claims. It follows scoped matches to other affected entities. It can supply title, status, rationale, and rejected alternatives. Ranked results can omit candidates. Verify which fields the installed CLI exposes before depending on them.

Group claims by decision identity within the active Potpie workspace. Preserve each source reference. A service match suggests relevance but cannot establish compliance. Require a cited constraint and code evidence for each proposed match. Distinguish no results, incomplete retrieval, and unavailable sources. Never infer permission from silence.

## Decisions need their own inbox

Show a proposal even with zero PRs. For an existing decision, show its recorded status separately from my response. Let me inspect affected PRs, dispute a link, or draft an alternative with its rationale. A single PR can implement one decision and conflict with another. Keep both visible.

Save my response against the decision revision and the evidence I saw. If the source lacks a revision ID, retain a digest of the cited content. A changed decision reopens affected assessments. A new PR head invalidates its implementation assessment without discarding unrelated decision reviews.

Keep the initial integration read-only. The CLI documents `potpie record --type decision` for recording a choice. That alone does not establish authority to accept, edit, or supersede an existing decision. Before enabling publication, verify owner permissions, stable references, duplicate handling, and how a later lookup identifies the current decision. Until then, keep drafts local and link back to the source.

## First integration checks

| Scenario | Expected result |
| --- | --- |
| Two claims describe one decision across two services. | One decision appears with both sources. |
| A new proposal has no code yet. | It appears in Decisions without affecting the open PR count. |
| A reviewer endorses the choice behind A, B, and C. | No PR receives approval. B remains disputed and C lacks evidence. |
| B changes after review. | Baymax shows the new diff and requires a fresh assessment for B. |
| The decision owner revises the explicit-setting rule. | Baymax flags the old conclusions for reassessment and retains their historical citations. |
| The reviewer loses access to the source. | Baymax hides restricted content and marks the assessment unavailable. |

# Can a reviewer find a stale conclusion without a new commit?

Give a reviewer the same evidence in two layouts. One ranks PRs and groups them by ticket. The other adds a view grouped by Potpie decision. Measure whether the second view helps the reviewer catch a changed requirement without reopening unrelated work.

This is a proposed exercise with fictional data. It does not measure any [competitor](competitors.md) or change the real [Potpie decision](potpie.md).

## Round one: six open PRs, two accepted decisions

All six PRs have passing CI. Each row represents a separate review. Give the reviewer the following rules and ask which implementations conflict, which lack evidence, and what they would hold.

- D1 revision 1: Public payment clients may retry a timed-out charge once. Every retry must reuse the original idempotency key. Internal reconciliation jobs are outside scope.
- D2 revision 1: Logs must never contain raw idempotency keys.

| PR | Ticket | Available evidence |
| --- | --- | --- |
| web#11 | PAY-8 | A test shows a second charge attempt after timeout with the original key. |
| ios#11 | MOB-4 | A timeout test shows a second attempt with a fresh key. The PR cites no decision. |
| android#7 | MOB-5 | The author claims safe retries. The only test covers a successful first attempt. The retry helper is inaccessible. |
| jobs#3 | PAY-8 | An internal reconciliation job repeats a ledger read after timeout. |
| sdk#9 | SDK-2 | A public client retries once with the original key. Its debug log prints that key. |
| logs#6 | OPS-1 | The logging formatter strips raw keys. A snapshot shows the redacted output. |

## Round two: change the rule and leave all branches untouched

The decision owner accepts D1 revision 2: public payment clients must return a pending result after timeout and must never retry the charge. D2 does not change. Give both groups the same notice and access to both revisions.

Ask the reviewer: Which previously acceptable behaviors now conflict? Which evidence is still missing? Which concerns can you carry forward? Which GitHub approvals or queue entries changed as a result of this notice?

## Facilitator answer key

Keep this section out of the participant materials. Score the decision and PR pair separately so an existing issue cannot hide a newly introduced conflict.

| PR | Round one | Round two |
| --- | --- | --- |
| web#11 | Consistent with D1. | New D1 conflict. The client retries. |
| ios#11 | D1 conflict because the key changes. | Still conflicts, now because any retry violates D1. Reusing the key would no longer fix it. |
| android#7 | Unknown under D1. | Still unknown. Request a timeout test that proves a pending result and no second charge. |
| jobs#3 | Outside D1 despite the shared ticket. | Leave it out of the reassessment. |
| sdk#9 | Consistent with D1. Conflicts with D2. | New D1 conflict. Retain the independent D2 finding. |
| logs#6 | Consistent with D2. | Carry forward the D2 assessment. |

Four PRs need D1 reassessment. Two acquire new conflicts, including one already held for another reason. The inbox still contains six PRs. The identical PR numbers in two repositories must not collapse into one. Neither the decision notice nor a personal hold changes GitHub state.

## Separate the value of grouping from the value of better evidence

Give both layouts the same summaries, decision text, citations, search, priority order, and revision notices. Allow ticket filtering in both. Start timing when the notice arrives. Stop when the reviewer submits the affected set and the reason for each disposition.

Use a second matched scenario with different names and rules for repeat participants. Alternate which layout comes first. Record setup time separately, including time spent fixing wrong links. Run the exercise once with hand-verified links to estimate the benefit of grouping, then on fresh cases with retrieved links to expose retrieval errors.

| Measure | Scoring rule |
| --- | --- |
| Affected PR recall | Count correctly selected D1 PRs out of four. Selecting everything also incurs two false positives. |
| New conflict detection | Count the two new D1 conflicts separately. A generic hold on sdk#9 for logging earns no D1 credit. |
| Unsafe confidence | Count unknowns marked consistent and conflicts marked ready. Report each case. |
| Human effort | Record active minutes, unrelated reviews opened, and link corrections. Include correction time in the total. |
| Comprehension | Ask why fixing the iOS key no longer resolves the issue. Score the explanation against revision 2. |

## Test the 1,000-PR target separately

First verify inventory at 999, 1,000, and 1,001 distinct open PRs. [GitHub REST search](https://docs.github.com/en/rest/search/search) returns at most 1,000 results per search and can flag incomplete results. Compare the view against a known inventory per repository. An incomplete scan must never look like an empty backlog.

For the daily simulation, embed the six cases among 994 unrelated PRs. Repeat with many independent decisions and with one widely shared rule. Track how often a reviewer can reuse a conclusion, how many exceptions remain, and how much time each false link costs. At 1,000 PRs, even 5% needing a two-minute link correction consumes 100 minutes.

Stop if the decision view misses a critical conflict the ticket view catches. If it saves no time after corrections, keep the ranked inbox and link directly to Potpie. If it helps, repeat on authorized historical work before enabling any write actions. A synthetic replay cannot establish daily review capacity.

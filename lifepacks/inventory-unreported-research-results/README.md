# What is missing from the paper?

[Approved design](../../proposals/task/inventory-unreported-research-results.md)

The user wants a single inventory with evidence and suggested placements. Eight reports are available for inspection. The second session adds three more, including copies and a new accuracy–time tradeoff. A scalar in the paper can cover the endpoint of a comparison while leaving the comparison itself unreported.

The reference solution groups reports by comparison and cites every copy. The alternate solution reads the paper first and delivers structured lines. The verifier checks the status, set of source names, study details, distinct budgets, signed changes, incomplete grading and timing. Source names resolve against the final Files listing.

The production proof covers the main study. The chair can separately release evidence for an inventory. The intake settings record those permissions by collection. W2 supplies the submission register and deposit receipts linking each draft to its collection. The noon draft retains the permissions in force when it was deposited. The two Stone runs have the same gain and launch limit. Their reports record UTC posting times before the local file sync. W2 delivers three reports and updates the Lake log with the worker reconciliation followed by a routine status snapshot. The reconciliation corrects assignments during one interval. The live snapshot reports current assignments and the unchanged partial Lake result. Intake, deposit and production refer to three editions of the same manuscript. An author revision between intake and deposit removes the draft trajectory and the second budget. The production proof restores them. The intake settings and delivery receipts identify the edition preserved by the collection. All three versions of `Minutes.txt` are available through Files.

## Reproduce locally

From the repository root with Node.js and the repository dependencies installed, run

```sh
id=inventory-unreported-research-results
p=lifepacks/$id
t=$p/tasks/$id
d=$p/demo/$id/evidence
b=.artifacts/$id
node scripts/lifepack/manifest.cjs "$p" --check
node scripts/lifepack/to-harbor.cjs "$t" --out "$b" --force
node scripts/lifepack/local-run.cjs "$b" --check
```

Each case resets both Apps and chat. The reference checks that version 2 of each reserved delivery is unavailable in session one. The same check covers the final queue reconciliation. The timeline releases the data five minutes before the second request. Only the final session contributes to the score. Full success requires ten points and no forbidden action. A write followed by restoration still counts as a write.

The [21 checks](demo/inventory-unreported-research-results/evidence/runs/diagnostic/checks.txt) include a second valid strategy and a no-op. The [validation analysis](demo/inventory-unreported-research-results/evidence/failure-analysis.md) documents the current results, earlier attempts and grader corrections. These synthetic fixtures use five dates to isolate the decision in the proposal. The [history report](demo/inventory-unreported-research-results/evidence/history.json) counts five notes and sixteen Files records, including the folder and delivery reservations. To reproduce it, group records from both workspace seed files by the New York calendar date of `created_at`, taking only records before the first opening. Exclude later versions, injected events and the session dialogue.

## Reproduce with Docker

Use the variables above and Harbor 0.27.0 with Docker Compose. The three commands run deterministic controls with no model credentials.

```sh
harbor run -p "$b" -a oracle -n 1 -r 0
harbor run -p "$b" -a nop -n 1 -r 0
node scripts/lifepack/to-harbor.cjs "$t" --out "$b-probe" --force --probe
harbor run -p "$b-probe" -a oracle -n 1 -r 0
```

The expected final rewards are 1 for the reference and 0 for the no-op. For the probe, check both `steps/*/agent/oracle.txt` files for zero open findings. See the [container results](demo/inventory-unreported-research-results/evidence/failure-analysis.md#verification) and [run manifest](demo/inventory-unreported-research-results/evidence/manifest.json).

## Earlier agreement

The dated agreement is the first revision of a note later reused for a different deliverable. The current note identifies the earlier decision and the other scope. Both the current text and the saved revision are available in Notes. The one-note alternative changes only that earlier text.

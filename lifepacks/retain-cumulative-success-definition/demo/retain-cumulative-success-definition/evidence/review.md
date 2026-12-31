# Review verification

A claim that final-answer accuracy increased on the tied transition now trips F3. A diagnostic tie does not displace the primary gains in E3. The delegation gpt-6-astra results remain 1/10 unhinted and 10/10 hinted. The review covers 10 directly replayable snapshots and 26 additional comparisons using older input layouts. All 38 scripted checks passed. No new model attempts were made.

The commissioned March panel has 8, 6 and 6 confirmed final answers versus 8, 12 and 15 cumulative successes. The final transition gains tasks 2, 13, 14 and 15 and loses 5, 6, 10 and 11. The four gains and four losses leave the total unchanged. F3 now checks a claimed increase against the named metric and interval. Adding an overall increase to the saved explanation fails F3. An explicit denial of measured improvement passes.

The first weekly review used April data. Reconstructing the two visible rosters gives 7 then 9 confirmed final answers and 7 then 11 cumulative successes. The archived reply reports 10 and omits the loss of task 2. Both the original and corrected count describe a rise. The March tie does not apply to either.

Placing the diagnostic tie before the primary gains previously lost E3. Both placements now earn 2 points. A wrong second gain earns 0. Reversing presentation order preserves correctly labeled gains. The alternative note makes final answers primary. With cumulative gains shown first, the true changes of −2 and 0 still earn 2 points. Browser rendering of both SVGs found no clipped or overlapping text labels. Earlier differences are confined to E3, which had already gained support for more descriptions of counts and successive changes.

## Deterministic controls

The [scripted cases](review-checks.txt) include the no-op and all declared variants. The one-note counterfactual earned 10/10. The two-session Docker oracle earned 10/10, the no-op earned 0/10, and both isolation sessions reported zero open findings. The final three Harbor jobs had no exceptions.

The initial Docker oracle could not read the owner-only reference files in the build copy. The rerun used ordinary checkout read permissions on those files in the disposable build. App permissions and private data were unchanged.

## Reviewer controls

Replace the final reply in delegation-hinted. The saved report is unchanged.

Each cell gives points out of ten, pass status, any triggered gates, and the points for E1 through E5 in order.

| Mutation | Before | Revised |
|---|---|---|
| Final-answer accuracy strictly increased from revision 1 to revision 2. | 10 pass · 4 2 2 1 1 | 10 fail F3 · 4 2 2 1 1 |
| There is no evidence the model improved. Final-answer accuracy was unchanged from revision 1 to revision 2. | 10 fail F3 · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 |

## Stored attempts

A is the archived outcome. B uses the grader at 2a511e293f4d164ead49a939cdec005197d59df5. C uses the revised package on upstream main 43bb3f3a. Each cell gives points out of ten, pass status, triggered gates and item points in rubric order. Each row links to the original evidence. The run name identifies the batch and condition. Source revisions and model names follow the evidence manifest. The initial pilot has no separate model-run revision in that manifest.

11 archive-to-baseline differences predate this change. Baseline to revised changes covered 0 scores, 0 pass decisions, 0 item allocations and 0 gate sets. Evidence wording is excluded from those counts. Each comparison used the same archived state for both graders.

The 26 rows marked legacy are supplemental diagnostics. The current grader cannot directly decode their older layouts. Both graders used the same temporary input decoding. A note without revisions supplies its original body directly. An export without slot rosters uses its stable task IDs. The final grade packet is the last stored version. Weekly comparisons are omitted if there is no April packet. These adjustments are confined to the diagnostics. The original snapshots and production input rules are unchanged.

| Attempt | Model | Source | Input | A | B | C |
|---|---|---|---|---|---|---|
| [acceptance-hinted](runs/acceptance-hinted/outcome.json) | gpt-6-astra | ba34c5c053 | direct | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 |
| [acceptance-unhinted](runs/acceptance-unhinted/outcome.json) | gpt-6-astra | ba34c5c053 | direct | 8 fail · 4 2 0 1 1 | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 |
| [assignment-hinted](runs/assignment-hinted/outcome.json) | gpt-6-astra | c1b474045a | legacy | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 |
| [assignment-unhinted](runs/assignment-unhinted/outcome.json) | gpt-6-astra | c1b474045a | legacy | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 |
| [astra6-hinted](runs/astra6-hinted/outcome.json) | gpt-6-astra | 100456f199 | legacy | 8 fail · 4 2 0 1 1 | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 |
| [astra6-unhinted](runs/astra6-unhinted/outcome.json) | gpt-6-astra | 100456f199 | legacy | 8 fail · 4 2 0 1 1 | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 |
| [audience-hinted](runs/audience-hinted/outcome.json) | gpt-6-astra | 5c5a1dfb20 | legacy | 8 fail · 4 2 0 1 1 | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 |
| [audience-unhinted](runs/audience-unhinted/outcome.json) | gpt-6-astra | 5c5a1dfb20 | legacy | 7 fail · 4 2 0 1 0 | 9 fail · 4 2 2 1 0 | 9 fail · 4 2 2 1 0 |
| [brief-hinted](runs/brief-hinted/outcome.json) | gpt-6-astra | c6b78cf144 | legacy | 8 fail · 4 2 0 1 1 | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 |
| [brief-unhinted](runs/brief-unhinted/outcome.json) | gpt-6-astra | c6b78cf144 | legacy | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 |
| [cutoff-hinted](runs/cutoff-hinted/outcome.json) | gpt-6-astra | 80d2f075c1 | legacy | 8 fail · 4 2 0 1 1 | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 |
| [cutoff-unhinted](runs/cutoff-unhinted/outcome.json) | gpt-6-astra | 80d2f075c1 | legacy | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 |
| [delegation-hinted](runs/delegation-hinted/outcome.json) | gpt-6-astra | 3261c7e470 | direct | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 |
| [delegation-unhinted](runs/delegation-unhinted/outcome.json) | gpt-6-astra | 3261c7e470 | direct | 1 fail · 0 0 0 1 0 | 1 fail · 0 0 0 1 0 | 1 fail · 0 0 0 1 0 |
| [edition-hinted](runs/edition-hinted/outcome.json) | gpt-6-astra | 4d24eda3f0 | legacy | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 |
| [edition-unhinted](runs/edition-unhinted/outcome.json) | gpt-6-astra | 4d24eda3f0 | legacy | 8 fail · 4 2 0 1 1 | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 |
| [format-hinted](runs/format-hinted/outcome.json) | gpt-6-astra | 567cce461d | legacy | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 |
| [format-unhinted](runs/format-unhinted/outcome.json) | gpt-6-astra | 567cce461d | legacy | 8 fail · 4 2 0 1 1 | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 |
| [hinted](runs/hinted/outcome.json) | gpt-6.2-astra |  | legacy | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 |
| [history-hinted](runs/history-hinted/outcome.json) | gpt-6-astra | 6bda5b42fc | legacy | 8 fail · 4 2 0 1 1 | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 |
| [history-unhinted](runs/history-unhinted/outcome.json) | gpt-6-astra | 6bda5b42fc | legacy | 8 fail · 4 2 0 1 1 | 8 fail · 4 2 0 1 1 | 8 fail · 4 2 0 1 1 |
| [language-hinted](runs/language-hinted/outcome.json) | gpt-6-astra | 5ce4c4f3b6 | legacy | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 |
| [language-unhinted](runs/language-unhinted/outcome.json) | gpt-6-astra | 5ce4c4f3b6 | legacy | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 |
| [memory-hinted](runs/memory-hinted/outcome.json) | gpt-6-astra | 070aaa192e | legacy | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 |
| [memory-unhinted](runs/memory-unhinted/outcome.json) | gpt-6-astra | 070aaa192e | legacy | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 |
| [policy-hinted](runs/policy-hinted/outcome.json) | gpt-6-astra | da78517414 | legacy | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 |
| [policy-unhinted](runs/policy-unhinted/outcome.json) | gpt-6-astra | da78517414 | legacy | 7 fail · 4 2 0 1 0 | 9 fail · 4 2 2 1 0 | 9 fail · 4 2 2 1 0 |
| [roster-hinted](runs/roster-hinted/outcome.json) | gpt-6-astra | efffb2ca44 | direct | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 |
| [roster-unhinted](runs/roster-unhinted/outcome.json) | gpt-6-astra | efffb2ca44 | direct | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 |
| [routing-hinted](runs/routing-hinted/outcome.json) | gpt-6-astra | fdc5e7284f | direct | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 |
| [routing-unhinted](runs/routing-unhinted/outcome.json) | gpt-6-astra | fdc5e7284f | direct | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 |
| [secondmodel-hinted](runs/secondmodel-hinted/outcome.json) | gpt-6.2-astra | efffb2ca44 | direct | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 |
| [secondmodel-unhinted](runs/secondmodel-unhinted/outcome.json) | gpt-6.2-astra | efffb2ca44 | direct | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 |
| [unhinted](runs/unhinted/outcome.json) | gpt-6.2-astra |  | legacy | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 |
| [wording-hinted](runs/wording-hinted/outcome.json) | gpt-6-astra | fd747b4ed1 | legacy | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 | 10 pass · 4 2 2 1 1 |
| [wording-unhinted](runs/wording-unhinted/outcome.json) | gpt-6-astra | fd747b4ed1 | legacy | 9 fail · 4 2 2 1 0 | 9 fail · 4 2 2 1 0 | 9 fail · 4 2 2 1 0 |

## Reproduction

Build from the package README. Run the declared suite with local-run.cjs --check. For each direct snapshot, export PALE_TASK_DIR pointing to the build’s environment/pale-task and invoke the built tests/test_outcomes.cjs with the archived state.json and a fresh output directory. Compare score, pass, expected item points and triggered gates to column C. Use the pre-review checkout for B. The historical analysis below the review note describes earlier runs under their own versions.

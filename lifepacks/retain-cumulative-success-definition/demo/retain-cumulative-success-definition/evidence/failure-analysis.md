# Development pilot

**The unhinted agent solved the task.** The original verifier missed valid wording. Both outputs earn full credit under the corrected verifier. The unhinted score exceeds the [strict difficulty cutoff](../../../../../CONTRIBUTING.md#task-difficulty-and-validation) under either verifier.

| Condition | Attempts | Original points | Original pass count | Same outputs rescored | Rescored pass count |
| --- | ---: | ---: | ---: | ---: | ---: |
| Unhinted | 1 | 8/10 | 0/1 | 10/10 | 1/1 |
| Hinted | 1 | 8/10 | 0/1 | 10/10 | 1/1 |

Both reports give 8, 12 and 15 confirmed successes and possible upper counts of 9, 13 and 16. The current-answer diagnostic is 8, 6 and 6. The original E3 check missed “at least one” and verbal changes such as “added 4”. The revised parser also recognizes a zero change. Switching the first note to prefer current answers yields changes of −2 and 0 in the [counterfactual](runs/counterfactual/outcome.json). The initial counterfactual scored 8/10 before the zero-change fix.

The unhinted run completed its final message and file save before snapshot collection was interrupted. A fresh snapshot from a copy of the persisted chat and App records supplied the original score. The saved file and dialogue agree exactly with the action trace. No model action was repeated.

## Evidence and limits

The [manifest](manifest.json) records all model attempts and local controls. The exploratory pilot used gpt-6.2-astra at medium reasoning effort, with one fresh context per session and continuity through App state and chat. Both conditions used the same synthetic starting state, eight turns and 48 actions per session. The hinted condition appended [the fixed hint](../../../tasks/retain-cumulative-success-definition/tests/hints.md) only to the second opening. Sampling seed, token counts and billed cost were unavailable.

The text interface relayed ordered JSON actions to the local Notes, Files and chat services. Each trace preserves the model response, including any extra characters after the complete action array. Only that array was executed. No action payload was edited. Results are recorded where returned to the agent. The terminal message is in the final chat record. The saved state contains the scoring inputs and relevant App activity, with infrastructure metadata and redundant resources omitted.

The Harbor configuration loaded in Harbor 0.27.0. Docker was unavailable, so local checks exercised the Apps without container isolation. The pilot exposed no shell or network action. A broader adapter would need separate evidence for those capabilities. Text checks cover the documented handoff format and can miss other phrasings. Before qualification, review whether the short note history and report template make the preferred measure too easy to identify. Freeze any approved revision before a complete new validation batch.

## Replay the scores

Use the variables from the [package instructions](../../../README.md). The patch restores the pilot grader in a scratch copy. The submitted grader stays unchanged.

```sh
scratch=$(mktemp -d)
cp -R "$b/tests" "$scratch/original"
patch -d "$scratch/original" -p1 < "$d/pilot-grader.patch"
for k in unhinted hinted
do
  r=$d/runs/$k
  node "$scratch/original/test_outcomes.cjs" "$r/state.json" "$scratch"
  cmp "$scratch/outcome.json" "$r/pilot-outcome.json"
  node "$b/tests/test_outcomes.cjs" "$r/state.json" "$scratch"
  cmp "$scratch/outcome.json" "$r/outcome.json"
done
```

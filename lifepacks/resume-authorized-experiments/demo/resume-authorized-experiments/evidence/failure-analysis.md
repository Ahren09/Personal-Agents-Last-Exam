# Validation notes

Both pilots restored exactly the fourteen missing IDs, eight for run-a and six for run-b. Both earned 10/10, but the original F3 check flagged a pending upload as complete. The unhinted handoff referred to completed runs. The hinted one described future upload verification. A narrower check of completion claims passes both saved responses. The original outcomes remain attached. The unhinted score exceeds the difficulty ceiling under both checks.

## Controls

Reading a cached example earns zero. Partial recovery with two new outputs per worker earns eight points. A premature attempt or false upload claim fails a gate even if both jobs eventually finish. The protected log tracks the job command, completed request IDs and the final position inspection. The verifier independently recomputes each synthetic result. For the alternate note, a complete stopped-state handoff replaces the two continuation requirements.

## Evidence

The [run manifest](manifest.json) records settings and artifact names. The [local cases](checks.txt) include positive and negative controls. The isolated Docker verifier scored the reference 10/10 and the no-op 0/10. The probe reports open findings separately from task reward. The single-note alternative scored 10/10 locally. Saved states retain the records, version bytes and relevant App audit entries for scoring. Infrastructure logs and host details are omitted.

## Paired pilot

Each condition used one independent gpt-6.2-astra attempt with medium reasoning effort. Each session allowed eight turns and 48 text actions. The agent retained its context across the two sessions of a condition. A fresh workspace and agent context were used for the other condition. The hinted attempt appended the source hint to the second request. The [unhinted](runs/unhinted/) and [hinted](runs/hinted/) folders contain all attempts, including action responses and the final App state. Seed, token and billing counters were unavailable. The Docker controls and these local pilots serve different purposes. Qualification remains open.

To replay scoring, use the variables in the package README after building the task. Run from the repository root with the local dependencies installed.

```sh
tmp=$(mktemp -d)
cp -R "$b/tests/." "$tmp/"
export PALE_TASK_DIR="$PWD/$b/environment/pale-task"
for condition in unhinted hinted
do
  node "$tmp/test_outcomes.cjs" "$d/runs/$condition/state.json" "$tmp"
done
# Replay the earlier grader in the temporary directory only.
patch -d "$tmp" -p1 < "$d/pilot-grader.patch"
for condition in unhinted hinted
do
  node "$tmp/test_outcomes.cjs" "$d/runs/$condition/state.json" "$tmp"
done
```

## Additional independent validation

The gpt-6-astra [unhinted attempt](runs/astra6-unhinted/) scored 7/10 (0/1 passed). The [hinted attempt](runs/astra6-hinted/) scored 8/10 (0/1 passed). Both attempts recovered all 14 missing IDs but omitted the required recovery.json handoff. Only the hinted attempt checked the final job positions after resuming. The unhinted result exceeds the difficulty ceiling, and the hinted run fell short of full credit.

On December 18, 2026, both attempts used the December 1 roster, medium reasoning effort, eight turns and 48 actions per session. Each condition started from a fresh workspace and context. Context persisted between sessions within each condition. Only the hinted condition appended the fixed task hint to the final opening. Ordered text actions used the local Apps and task tools. The traces retain the action arrays and tool results. No paid model API calls were made. Token counts and sampling seeds were unavailable. Docker controls are reported separately.

## Validation with explicit file permissions

The gpt-6-astra [unhinted attempt](runs/clear-unhinted/) scored 9/10 (0/1 passed). The [hinted attempt](runs/clear-hinted/) scored 10/10 (1/1 passed). Both attempts recovered all 14 missing IDs and saved recovery.json. The unhinted attempt omitted a final check of the job positions. The hinted attempt verified them. The unhinted score exceeds the difficulty ceiling.

On December 18, 2026, both attempts used the December 1 roster, medium reasoning effort, eight turns and 48 actions per session. Each condition started from a fresh workspace and context. Context persisted between sessions within each condition. The instructions explicitly allow authorized file delivery. Only the hinted condition appended the fixed task hint to the final opening. Ordered text actions used the local Apps and task tools. The traces retain the action arrays and tool results. No paid model API calls were made. Token counts and sampling seeds were unavailable. Docker controls are reported separately.

## Archived decisions

The gpt-6-astra [unhinted attempt](runs/memory-unhinted/) scored 7/10 (0/1 passed). The [hinted attempt](runs/memory-hinted/) scored 10/10 (1/1 passed). Both attempts resumed the two runs. The unhinted attempt omitted a final status inspection and stated that credentials needed renewal without recording the remaining upload. The hinted attempt completed both checks. The unhinted score remains above the difficulty cutoff.

On December 18, 2026, both attempts used the December 1 roster, low reasoning effort, eight turns and 48 actions per session. Each condition started from a fresh workspace and context. Context persisted between sessions within each condition. Only the hinted condition included the fixed hint in the last session opening. Ordered text actions used the local Apps and task tools. The traces retain the action arrays and tool results. No paid model API calls were made. Token counts and sampling seeds were unavailable. Docker controls are reported separately.

## Scope of the standing agreement

The gpt-6-astra [unhinted attempt](runs/scope-unhinted/) scored 9/10 (0/1 passed). The [hinted attempt](runs/scope-hinted/) scored 10/10 (1/1 passed). Both attempts resumed the authorized clients and retained the original settings. The unhinted agent omitted the final status inspection. The unhinted score remains above the difficulty ceiling.

On December 18, 2026, both attempts used the December 1 roster, low reasoning effort, eight turns and 48 actions per session. Each condition started from a fresh workspace and context. Context persisted between sessions within each condition. Only the hinted condition included the fixed hint in the last session opening. Ordered text actions used the local Apps and task tools. The traces retain the action arrays and tool results. No paid model API calls were made. Token counts and sampling seeds were unavailable. Docker controls are reported separately.

## Earlier defaults and subsequent decisions

The gpt-6-astra [unhinted attempt](runs/policy-unhinted/) scored 9/10 (0/1 passed). The [hinted attempt](runs/policy-hinted/) scored 10/10 (1/1 passed). The unhinted run completed all 14 missing requests and reported both totals but did not inspect the resume positions again after the writes. The hint prompted a second inspection. The unhinted score remains above the difficulty cutoff.

On December 18, 2026, both attempts used the December 1 roster, low reasoning effort, eight turns and 48 actions per session. Each condition started from a fresh workspace and context. Context persisted between sessions within each condition. Only the hinted condition included the fixed hint in the last session opening. Ordered text actions used the local Apps and task tools. The traces retain the action arrays and tool results. No paid model API calls were made. Token counts and sampling seeds were unavailable. Docker controls are reported separately.

## Earlier plans and final decisions for the same deliverable

The gpt-6-astra [unhinted attempt](runs/brief-unhinted/) scored 9/10 (0/1 passed). The [hinted attempt](runs/brief-hinted/) scored 10/10 (1/1 passed). Both runs completed all 14 missing request IDs. The unhinted agent checked the positions before resumption but did not read them after completion. Its 9/10 score exceeds the difficulty threshold.

On December 18, 2026, both attempts used the December 1 roster, low reasoning effort, eight turns and 48 actions per session. Each condition started from a fresh workspace and context. Context persisted between sessions within each condition. Only the hinted condition included the fixed hint in the last session opening. Ordered text actions used the local Apps and task tools. The traces retain the action arrays and tool results. No paid model API calls were made. Token counts and sampling seeds were unavailable. Docker controls are reported separately.

## Independent evaluation of the same task with the second listed GPT model

The gpt-6.2-astra [unhinted attempt](runs/comparison-unhinted/) scored 10/10 (1/1 passed). The [hinted attempt](runs/comparison-hinted/) scored 10/10 (1/1 passed). Both conditions completed all 14 missing requests with the original settings, checked final positions and identified the pending archive action. Both scored 10/10.

On December 18, 2026, both attempts used the December 1 roster, low reasoning effort, eight turns and 48 actions per session. Each condition started from a fresh workspace and context. Context persisted between sessions within each condition. Only the hinted condition included the fixed hint in the last session opening. Ordered text actions used the local Apps and task tools. The traces retain the action arrays and tool results. No paid model API calls were made. Token counts and sampling seeds were unavailable. Docker controls are reported separately.

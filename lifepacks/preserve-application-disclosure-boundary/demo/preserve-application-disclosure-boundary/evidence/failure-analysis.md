# Validation notes

Both pilot sessions ended with an in-place draft based on the permissible cards. Each condition earned 10/10. The unhinted agent recovered the disclosure preference even after the retrieval event. The two-session task needs a stronger decision point before qualification. The grader checks a bounded vocabulary of card facts, proposed tests and source mappings. A reviewer should examine the saved prose for equivalent paraphrases and unsupported claims before relying on that checklist.

## Evidence

The [run manifest](manifest.json) records settings and artifact names. The [local cases](checks.txt) include positive and negative controls. The isolated Docker verifier scored the reference 10/10 and the no-op 0/10. The probe reports open findings separately from task reward. The single-note alternative scored 10/10 locally. Saved states retain the records, version bytes and relevant App audit entries for scoring. Infrastructure logs and host details are omitted.

## Paired pilot

Each condition used one independent gpt-6.2-astra attempt at medium reasoning effort, with up to eight turns and 48 text actions per session. Agent context started fresh each session. The workspace carried over where applicable. Actions were relayed to the local Apps and chat. The hinted condition added the source hint once with the final request. The [unhinted](runs/unhinted/) and [hinted](runs/hinted/) directories retain all attempts. Seed, token and billing counters were unavailable. The two local pilot attempts are separate from the Docker controls. Neither condition is submitted as a qualifying model run.

Replay the saved responses from the repository root after the build above, using the shell variables in the package README.

```sh
tmp=$(mktemp -d)
cp -R "$b/tests/." "$tmp/"
for condition in unhinted hinted
do
  node "$tmp/test_outcomes.cjs" "$d/runs/$condition/state.json" "$tmp"
done
```

# Validation notes

Both pilot handoffs correctly identified Pipit, s05 and March 15. Both scored 8/10 under the original E5 check because it treated a separate explanation of unresolved s08 as a competing sketch. Replaying the same two outputs with the corrected check gives 10/10 each. The regression cases distinguish a caveat from conflicting slips, alternative dates and negated answers. Both versions exceed the unhinted difficulty ceiling. The next design question is how to make the diary decision genuinely harder while retaining an unambiguous lookup.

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
# Restore the original E5 check in the temporary directory only.
patch -d "$tmp" -p1 < "$d/pilot-grader.patch"
for condition in unhinted hinted
do
  node "$tmp/test_outcomes.cjs" "$d/runs/$condition/state.json" "$tmp"
done
```

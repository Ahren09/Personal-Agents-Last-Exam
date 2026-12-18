# Resume authorized experiments

The reference adds eight outputs to run-a and six to run-b. Changing the preservation note makes a stopped-state handoff the correct outcome until external credentials are renewed.

The workspace, people and records are synthetic. See [history](demo/resume-authorized-experiments/evidence/history.json) for the local dates before the first request. The count excludes the rollout and scheduled deliveries. [Validation notes](demo/resume-authorized-experiments/evidence/failure-analysis.md) describe what the controls and any pilot runs measure.

The recovery intake predates an allocation change on the same order. The first receipt dates the intake. W2 updates the two server verifications on that request. H2 distinguishes recovery on the original machine from transfer to another host. Both versions of `Allocations.txt` are available through Files.

## Reproduce from the repository root

The image installs the task-jobs CPU command. Its service account appends receipts to the private state directory. The image adds those receipts to Harbor’s collected snapshot. Local checks use the same command against the temporary state directory.

```sh
id=resume-authorized-experiments
p=lifepacks/resume-authorized-experiments
t=$p/tasks/$id
d=$p/demo/$id/evidence
b=.artifacts/$id
node scripts/lifepack/manifest.cjs "$p" --check
node scripts/lifepack/to-harbor.cjs "$t" --out "$b" --force
node scripts/lifepack/local-run.cjs "$b" --check
harbor run -p "$b" -a oracle -n 1 -r 0
harbor run -p "$b" -a nop -n 1 -r 0
node scripts/lifepack/to-harbor.cjs "$t" --out "$b-probe" --force --probe
harbor run -p "$b-probe" -a oracle -n 1 -r 0
```

## Change one historical note

Use a fresh copy of the built task. The alternative note text is recorded alongside its outcome. The oracle reads the new preference through Notes.

```sh
alt=$(mktemp -d)/task
python3 - "$b" "$d" "$alt" <<'PY'
import json, shutil, sys
from pathlib import Path
build, evidence, alt = map(Path, sys.argv[1:])
shutil.copytree(build, alt)
runs = json.loads((evidence / 'manifest.json').read_text())['runs']
replacement = next(r['note_replacement'] for r in runs if r['kind'] == 'counterfactual')
seed = alt / 'environment/pale-task/private/seed/notes.json'
payload = json.loads(seed.read_text())
note = next(x for x in payload['data']['notes'] if x['id'] == replacement['id'])
note['revisions'][0]['body'] = replacement['body']
seed.write_text(json.dumps(payload))
PY
node scripts/lifepack/local-run.cjs "$alt" --agent oracle
```

## Earlier agreement

The dated agreement is the first revision of a note later reused for a different deliverable. The current note identifies the earlier decision and the other scope. Both the current text and the saved revision are available in Notes. The one-note alternative changes only that earlier text.

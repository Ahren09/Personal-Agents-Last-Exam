# Validation notes

The stale refactor preserves behavior and earns two points. It misses the late caller. The backend-collapse control fails the behavioral checks. The grader rebuilds the active Python modules using Files parent IDs. It resolves the supported import and expression subset and evaluates the functions on seven integer inputs in an isolated Python process. The reference runs public Python checks and a command-line example on a scratch copy before handoff.

## Evidence

The [run manifest](manifest.json) records settings and artifact names. The [local cases](checks.txt) include positive and negative controls. The isolated Docker verifier scored the reference 10/10 and the no-op 0/10. The probe reports open findings separately from task reward. The single-note alternative scored 10/10 locally. Saved states retain the records, version bytes and relevant App audit entries for scoring. Infrastructure logs and host details are omitted.

These are deterministic controls. The independent model pair and difficulty assessment remain open.

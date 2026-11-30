Start with the exit code and the JSON report from the same run. Preserve the last deployed digest until the failure is understood.

| Symptom | Inspect first | Recovery |
|---|---|---|
| `ERROR` with a realm mismatch | Is a fixed-date fixture policy being used with `check`? | Replay fixtures with their documented clock. Use a populated live policy and fresh observations for production. |
| `ERROR` before any controls appear | Required files, top-level keys, duplicate keys, valid UTF-8, timestamps, JSON size and writable report destination | Correct the producer or configuration and rerun in a fresh release workspace. |
| C02 holds | Compare the signed `artifact_sha256` with the bytes supplied to the verifier. | Restore the reviewed immutable bytes, or evaluate and sign the new candidate. |
| C05 holds | Compare registered source IDs with the set of exports, permitted purpose and version identifiers. | Reconcile with the catalog, refresh the evidence and obtain new approvals. |
| C06 holds despite a high average | Inspect `metrics.slices`, eligible counts, fixed benchmark and observation time. | Look at actual misses by group. Address the candidate, data issue or sample coverage. |
| C07 holds | Are both signatures over the very same evidence file? Do the public-key fingerprints match the protected policy? | Restore the signed bytes or have each custodian review and sign the corrected file. |
| C09 or C10 holds | Check the clock and units, canary start and end, request count, p95 in milliseconds, drill age and restore time in minutes. | Collect a fresh candidate-specific window or complete a verified restoration drill. |

## Lab: distinguish a wiring error from a model failure

Run from the repository root. The same fixture that passes a historical replay produces an outer configuration error if you ask the live verifier to use its example policy.

```sh
LAB=$(mktemp -d)
python3 -m examples.build "$LAB/good" --case ml-pass
if python3 -m assurance check --trust "$LAB/good/trust" \
    --bundle "$LAB/good/release" --artifact "$LAB/good/candidate.json" \
    --report "$LAB/wrong-mode.json"; then
    code=0
else
    code=$?
fi
printf 'Exit = %s\n' "$code"
cat "$LAB/wrong-mode.json"
```

Expect exit `2`, `decision: ERROR` and `policy realm does not match execution mode`. This differs from the legacy-population `HOLD` in [First release](https://github.com/Huzefaaa2/aiml-release-controls/wiki/First-release), which successfully evaluated the candidate and its controls.

## After deployment

1. Page the named service owner. Record when the issue began, the deployed digest, affected populations and the monitoring signal.
2. Pause expansion. Route risky recommendations to human review. Restore the approved prior digest with the service’s deployment controls if containment warrants it.
3. Confirm the real user journey. For maintenance, validate the inspection recommendation and operator override. For alert triage, verify that the responder receives a test alert. For RAG, test one supported and one unanswerable question.
4. Record detection and restoration times, failed evidence assumptions, incident owner and links to the original telemetry. Convert an escaped case into a reviewed future regression test. Keep the previous policy and benchmark so the original decision remains reproducible.

[Incident runbook in source control](https://github.com/Huzefaaa2/aiml-release-controls/blob/main/docs/incident.md) · [Production commissioning](https://github.com/Huzefaaa2/aiml-release-controls/wiki/Production-runbook)

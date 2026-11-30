**Use case:** an operations model suggests which incoming alerts merit an on-call review. Two service groups, interactive and batch, have different failure patterns. A responder makes the paging decision. During evaluation, a confirmed urgent incident is a positive label.

## Lab: 95% accuracy can miss the paging target

From the repository root, run this synthetic exercise against the verifier’s actual scoring function. Each group has ten urgent and ten routine alerts. The candidate misses two urgent batch alerts. The benchmark stays under the evaluator’s control.

```sh
python3 - <<'PY'
from assurance.io import Invalid
from assurance.metrics import benchmark_digest, evaluation

reference = [
    {"id": f"{group}-{n}", "slice": group, "expected": int(n < 10)}
    for group in ("interactive", "batch") for n in range(20)
]
policy = {
    "profile": "binary-ml", "slices": ["interactive", "batch"],
    "benchmark_sha256": benchmark_digest(reference), "min_cases_per_slice": 10,
    "min_overall_pct": 90, "min_slice_pct": 90,
}
for name, missed in [("candidate-a", {"batch-0", "batch-1"}),
                     ("candidate-b", {"batch-0"})]:
    rows = [dict(r, observed=0 if r["id"] in missed else r["expected"])
            for r in reference]
    details = {}
    outcome = "PASS"
    try:
        evaluation({"observed_at": "2026-11-30T12:00:00Z", "cases": rows},
                   policy, details)
    except Invalid as error:
        outcome = f"HOLD ({error})"
    print(name, outcome, details["correct"], "/", details["total"], details["slices"])
PY
```

Candidate A scores 38/40, with 10/10 urgent interactive alerts caught and 8/10 urgent batch alerts caught. C06 holds. Candidate B gets 39/40 and 9/10 batch alerts, meeting this **scoring** criterion. This short lab calls only the scoring function. A real promotion still requires the signed bundle and all ten checks.

## Run it beside the paging system

1. **Freeze the decision.** Use `binary-ml` with `expected=1` for a confirmed urgent incident. Register the owner, approved alert sources, cohorts and minimum positive count. Split the evaluation by incident or time window to avoid scoring duplicate alerts from the same incident as independent successes.
2. **Shadow the existing route.** Send a copy of incoming events to the candidate. Keep the existing human paging route active. Record what the candidate would have recommended and link it to the later responder disposition using an opaque incident ID.
3. **Separate model quality from service health.** Send labeled outcomes to `evaluation`. Send inference request counts, request errors and p95 latency to `monitor`. Too many false pages and slow time-to-acknowledge need independent operational limits. A healthy HTTP response says little about whether a real incident was caught.
4. **Constrain the service account.** Permit a read of approved alert metadata, record a successful probe, and record a denial for changing an incident state. Keep any remediation write path under separate human authorization.
5. **Promote or restore.** Run the [production gate](https://github.com/Huzefaaa2/aiml-release-controls/wiki/Production-runbook) on the exact triage-model manifest. On a regression, route suggestions back to the previous digest or use the existing manual queue. Verify that the next test alert reaches on-call and record restoration time.

**What goes into the change record:** candidate digest, labeled evaluation period, urgent denominator per group, false pages per shift, responder sign-off, canary window and rollback target. Keep sensitive log bodies in the controlled operations platform. Archive the minimized report with the release.

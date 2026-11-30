**Use case:** a maintenance model recommends which machines a technician should inspect. A missed defect delays inspection. The release owner needs an overall score and a separate measure of how often defects are found on older equipment.

## Reproduce the population failure

Run from the cloned repository. The script compares the two real fixture candidates on the same positive legacy cases. A lower decision threshold changes which scores trigger inspection.

```sh
python3 - <<'PY'
from examples.build import fixture_rows, inspection_threshold

for name in ("ml-hold", "ml-pass"):
    cases = fixture_rows(name)
    defects = [r for r in cases if r["slice"] == "legacy" and r["expected"] == 1]
    missed = [r["id"] for r in defects if r["observed"] == 0]
    correct = sum(r["expected"] == r["observed"] for r in cases)
    print(name, "threshold", inspection_threshold(name), "correct", correct,
          "legacy hits", len(defects) - len(missed), "/", len(defects),
          "missed", missed)
PY
```

At threshold 65, the model misses `case-80`, `case-82`, `case-84` and `case-86`. At threshold 55, only `case-80` remains missed. The policy stays at 90% per group. In production, measure the extra false alarms and inspection capacity before approving a lower threshold. This verifier implements overall accuracy and per-slice recall. Add a separately tested precision or capacity criterion if your decision depends on it.

## Fit the gate into training and delivery

| Pipeline stage | Action | Hand off |
|---|---|---|
| Register | Save immutable model weights, preprocessing version, feature schema and serving threshold. | Registry release ID and a manifest pinned by digest |
| Evaluate | Run the actual candidate on the frozen holdout. Calculate observed labels using the serving threshold. Keep id, slice and expected labels from the independent benchmark. | `evaluation` rows and UTC observation time |
| Stage | Deploy the candidate in a limited shadow or canary environment. Collect service-level requests, errors and p95 latency for one interval. | `monitor`, audit samples, access probes and data lineage |
| Review | The business owner checks intended use. The evaluator checks slices. Two custodians sign the assembled observations. | Evidence file and detached signatures |
| Promote | Run the live verifier on the immutable candidate, archive the report and promote the verified digest under the deployment lock. | Deployment record and a link to the report |

**Threshold change rule.** A model with identical weights and a different serving threshold can return different answers. Put that threshold inside the candidate bytes or immutable manifest. Re-evaluate, canary and sign the new version.

**When labels arrive late.** Use an approved recent benchmark for release, then measure delayed outcomes per population after deployment. Page the owner when a population degrades. Feed confirmed misses into a separately reviewed future benchmark and retain the original set for replay. [Production runbook](https://github.com/Huzefaaa2/aiml-release-controls/wiki/Production-runbook) · [Incident response](https://github.com/Huzefaaa2/aiml-release-controls/wiki/Troubleshooting)

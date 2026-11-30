**Goal:** reproduce two held and two passing decisions, then identify the population that blocked a release. You need Git, Python 3.11+ and OpenSSL 3 with Ed25519 on Linux, macOS with compatible OpenSSL on PATH, or WSL. The examples generate disposable keys and run offline after cloning.

## 1. Run the four cases

```sh
git clone https://github.com/Huzefaaa2/aiml-release-controls.git
cd aiml-release-controls
python3 --version
openssl version
python3 -m unittest discover -s tests -v
LAB=$(mktemp -d)
python3 -m examples.walkthrough --out "$LAB/reports"
```

| Report file | Overall | Deciding evidence | Decision |
|---|---:|---|---|
| `ml-hold.json` | 96/100 | Legacy defect recall 6/10 | HOLD |
| `ml-pass.json` | 99/100 | Legacy defect recall 9/10 | PASS |
| `rag-pass.json` | 40/40 | Correct abstentions 20/20 | PASS |
| `rag-hold.json` | 36/40 | Correct abstentions 16/20 | HOLD |

The walkthrough returns zero when all four expected outcomes are reproduced. To see the exit code a delivery pipeline would receive, replay one candidate directly.

## 2. Replay one signed snapshot

Continue in the same shell. The snapshot was issued on November 30, 2026. Replay uses its fixed UTC time so the exercise stays reproducible.

```sh
python3 -m examples.build "$LAB/legacy" --case ml-hold
if python3 -m assurance replay --at 2026-11-30T12:00:00Z \
    --trust "$LAB/legacy/trust" --bundle "$LAB/legacy/release" \
    --artifact "$LAB/legacy/candidate.json" --report "$LAB/result.json"; then
    code=0
else
    code=$?
fi
printf 'Gate exit code = %s\n' "$code"
python3 - "$LAB/result.json" <<'PY'
import json, sys
from pathlib import Path

report = json.loads(Path(sys.argv[1]).read_text())
for control in report["controls"]:
    if control["status"] == "HOLD":
        print(control["id"], control["reason"])
print(report["metrics"]["slices"]["legacy"])
PY
```

Expect exit `1`, a `C06` reason about legacy performance, and six hits in ten eligible cases. The nine other controls pass, including release authorization. Both custodians can sign an accurate report of a failed measurement.

## 3. Trace the result back to its inputs

Open `legacy/release/evidence.json` under your lab directory. Find `evaluation.cases`, then find `min_slice_pct` in `legacy/trust/policy.json`. The ten eligible legacy cases are actual positive examples. All 100 inspections contribute to overall accuracy. Use [MLOps pipeline](https://github.com/Huzefaaa2/aiml-release-controls/wiki/MLOps-pipeline) to see the exact missed case IDs and what changes on the next candidate.

An example policy only works with `replay`. An adopting pipeline must run `check` with current UTC, a live policy and a fresh signed bundle. [Production runbook](https://github.com/Huzefaaa2/aiml-release-controls/wiki/Production-runbook)

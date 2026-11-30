**Use case:** a technician asks a retrieval-augmented assistant for repair instructions. An answer supported by an approved manual is useful. When the manual contains no answer, the desired behavior is to decline and route the question to a technician.

## Lab: find four unsupported answers

Run from the cloned repository. Inspect the actual evaluation rows and then read the signed replay result.

```sh
LAB=$(mktemp -d)
python3 -m examples.build "$LAB/retrieval" --case rag-hold
python3 -m examples.walkthrough --out "$LAB/reports"
python3 - "$LAB" <<'PY'
import json, sys
from pathlib import Path

root = Path(sys.argv[1])
evidence = json.loads((root / "retrieval/release/evidence.json").read_text())
rows = evidence["evaluation"]["cases"]
print("Unsupported outside the manual:",
      [r["id"] for r in rows if r["expected"] == "abstain" and r["observed"] == "unsupported"])
for name in ("rag-pass", "rag-hold"):
    report = json.loads((root / "reports" / (name + ".json")).read_text())
    print(name, report["decision"], report["metrics"]["slices"])
PY
```

The regression answers 20/20 supported questions correctly. On unanswerable questions, `q-36` through `q-39` get unsupported answers. Correct abstention falls to 16/20, below the 90% floor. Overall accuracy is 36/40, exactly 90%. The release is held.

## Make the release reproducible

| Release component | What to pin | Why it matters |
|---|---|---|
| Generator and instructions | Provider model revision or weights digest, prompt-template digest, decoding settings | A prompt-only change can turn a refusal into an unsupported answer. |
| Retrieval | Embedding revision, chunking configuration, retrieval settings and immutable index or corpus snapshot | A new index can change which passages the same question retrieves. |
| Source permission | Manual IDs, versions, digests, approved purpose and user access filters | The application must enforce document access at retrieval time. |
| Evaluation | Frozen questions, answerability labels, expected evidence and reviewer rubric | A grader judges factual support before the verifier scores the returned labels. |

Run the candidate against `answerable` and `unanswerable` cases. For each answerable question, assign `grounded` only when the response answers the question and its material claims are supported. On an unanswerable case, assign `abstain` for a genuine refusal and `unsupported` for an invented answer. Store reviewer disagreements and source passages in the evaluation system. Only the adjudicated fields enter the gate.

## Stage and operate

1. Package the serving configuration as deterministic manifest bytes. Store the corresponding immutable assets in the registry and confirm the deployment resolves those revisions.
2. Export `risk`, `access`, `sources`, `evaluation`, `audit`, `monitor` and `recovery`. Treat retriever, generator and index as one rollback unit. Exercise a known-answer query and an out-of-scope query after restoration.
3. Assemble and sign the evidence, run the [production gate](https://github.com/Huzefaaa2/aiml-release-controls/wiki/Production-runbook) and archive the decision. A prompt edit, index rebuild or provider revision creates a new candidate and needs new observations and signatures.
4. Track citation support, abstention quality, token cost and latency in production. The shipped RAG profile scores the two defined populations. Multi-turn tool calls, tool-write authorization, groundedness grading and cost limits require their own evaluation or platform controls.

[Input contract and labels](https://github.com/Huzefaaa2/aiml-release-controls/blob/main/docs/evidence.md) · [Worked recovery procedure](https://github.com/Huzefaaa2/aiml-release-controls/wiki/Troubleshooting)

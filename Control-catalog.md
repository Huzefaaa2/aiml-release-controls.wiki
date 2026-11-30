Each row identifies who supplies evidence, what the verifier inspects and what the owner does when the check fails. The policy covers one system and deployment target. The gate evaluates all ten control checks once the outer documents can be read.

| ID and control | Accountable evidence source | What must be true | What to do on failure |
|---|---|---|---|
| C01 · Purpose and policy | Business owner and policy registry | Signed purpose, realm and policy hash match. Evidence is fresh. | Compare policy versions and approved use. Reassemble and sign against the reviewed policy. |
| C02 · System inventory and ownership | Service owner and artifact registry | System, owner and profile are registered. Candidate bytes match the signed digest. | Retrieve the immutable release. Reconcile the inventory owner and version. |
| C03 · Impact and human oversight | Risk reviewer and service lead | Approved risk tier and human decision point match. Harm, mitigation and residual risk are documented. | Identify who can intervene, how to reach them and what risk remains after intervention. |
| C04 · Identity and access | IAM owner and application probes | Reported grants stay within the allowlist. Each effective grant has a successful probe and forbidden actions have denials. | Repair the role at the application boundary and export fresh observations. |
| C05 · Data provenance and permitted use | Data steward and source catalog | Every registered source appears once with a version, digest and matching permitted purpose. | Check the actual snapshot and permission with the steward. Rebuild the affected evidence. |
| C06 · Evaluation by population | Independent evaluator | Frozen case IDs, labels and slices match. Overall score, every slice floor and minimum eligible counts pass. | Inspect misses and denominators. Correct the candidate or collect a separately approved benchmark change. |
| C07 · Release authorization | Release owner and independent reviewer | Two enrolled, distinct Ed25519 public keys validate signatures on the exact evidence bytes. | Verify key enrollment and custody. Have each signer review the same final file. |
| C08 · Audit evidence and privacy | Service security and logging owners | Candidate-linked metadata contains sampled allow and deny events within the age and retention limits. | Correct event fields, timestamps or retention configuration at the source. |
| C09 · Operational monitoring | SRE or service owner | A recent canary meets minimum volume, error and p95 latency limits and identifies an alert route. | Inspect the window and route, then rerun with adequate traffic. |
| C10 · Incident recovery | Incident commander | A verified drill restored a distinct approved digest within the target and names an owner and runbook. | Rehearse restoration, validate service behavior and export the measured duration. |

## Read the report in order

1. Check `mode`, `decision` and `evaluated_at`. An outer configuration or parsing error can produce `ERROR` before the control list exists.
2. Use `artifact_sha256` to locate the evaluated bytes, `policy_sha256` for the exact rules and `evidence_sha256` for the signed observations.
3. For `HOLD`, assign each failed control to its evidence owner. Open `metrics.slices` for the underlying counts when C06 reached scoring.
4. Archive the signed inputs alongside the report. A signature proves the registered key endorsed those bytes. Independent review of source telemetry establishes whether the observation is credible.

The [field contract](https://github.com/Huzefaaa2/aiml-release-controls/blob/main/docs/evidence.md) lists exact JSON fields, types and units. The [implemented checks](https://github.com/Huzefaaa2/aiml-release-controls/blob/main/assurance/gate.py) define how the verifier evaluates them.

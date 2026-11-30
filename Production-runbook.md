**Outcome:** one delivery lane in which only a fresh verified candidate can reach promotion. The verifier reads local files and emits a JSON decision. The deployment platform owns traffic shifts, ongoing monitoring and rollback. Use the historical exercises in [First release](https://github.com/Huzefaaa2/aiml-release-controls/wiki/First-release) while setting up a real lane.

## 1. Establish trust outside the candidate

Assign the business owner, service owner, independent evaluator, two signing custodians and incident lead. Register one system, approved purpose, profile and deployment target. Have the business owner approve the benchmark, minimum eligible count and thresholds per slice. Establish a distinct known-good rollback digest. Document who can change those choices.

Start from the shape of a generated example policy. Set `realm` to `live` and populate the fields from your own systems. Calculate `benchmark_sha256` on the independent reference IDs, slices and expected labels. Enroll the two public Ed25519 keys under different custodians. Put the policy and public keys on the protected side of the deployment. Each signer retains custody of their private key. [Enrollment, key generation and rotation](https://github.com/Huzefaaa2/aiml-release-controls/blob/main/docs/operate.md)

| Protected inputs | Candidate and observed inputs |
|---|---|
| `assurance/`, `governance/policy.json`, `governance/owner.pem`, `governance/reviewer.pem` | `candidate.bin`, operational `export.json`, `release/evidence.json`, `release/owner.sig` and `release/reviewer.sig` |

## 2. Prepare and review a release

The following commands assume the files in the table exist and use a fresh workspace per release. For a hosted model, `candidate.bin` can be a deterministic manifest of immutable provider, prompt, index and serving revisions. Have the deployment controller validate the referenced artifacts. Collect the seven observation groups using the [field contract](https://github.com/Huzefaaa2/aiml-release-controls/blob/main/docs/evidence.md).

```sh
python3 -m assurance.prepare \
  --policy governance/policy.json --artifact candidate.bin \
  --export export.json --release release-001 --out release/evidence.json
```

Give both signing custodians the identical final evidence file. Each reviews dates, release digest, source observations and measured results. For protected noninteractive key files, execute each line on its respective custodian’s signing host. For encrypted keys use the interactive OpenSSL procedure in the [signing guide](https://github.com/Huzefaaa2/aiml-release-controls/blob/main/docs/operate.md).

```sh
python3 -m assurance sign --evidence release/evidence.json \
  --key "$OWNER_KEY" --out release/owner.sig
python3 -m assurance sign --evidence release/evidence.json \
  --key "$REVIEWER_KEY" --out release/reviewer.sig
```

## 3. Verify inside CI and at promotion

Install the [supplied workflow](https://github.com/Huzefaaa2/aiml-release-controls/blob/main/integrations/release-gate.yml) as `.github/workflows/release-gate.yml` in the adopting repository. Vendor the reviewed verifier. For a PR, the workflow takes the verifier and policy from the protected base and reads the candidate files from the proposed merge. Require **AI-ML release evidence** from GitHub Actions in the main-branch ruleset. Protect workflow, policy and verifier changes with independent code owners. The repository’s own **Evidence verifier tests** job exercises the implementation and fixtures. The adopting workflow checks a specific release.

On an immutable snapshot, immediately before deployment, run:

```sh
python3 -m assurance check --trust governance --bundle release \
  --artifact candidate.bin --report decision.json
```

| Process result | Delivery action |
|---|---|
| Exit 0 · PASS | Read `artifact_sha256` from this run, retrieve those exact bytes and promote under the deployment lock. |
| Exit 1 · HOLD | Stop promotion. Assign each failed control to an owner with the report and release ID. |
| Exit 2 · ERROR or no new report | Stop promotion. Check input shape, realm, read permissions, OpenSSL and runner diagnostics. |

Use a fresh report path per attempt. Revalidate time-bound evidence after queue delays. Serialize promotions per target and reject older releases that arrive after a newer deployment. Publish the decision whether the gate passes or fails. The sample CI artifact retention is 14 days. Retain policy, public keys, evidence, signatures, immutable candidate and report under your organization’s retention policy.

## 4. Commission the lane in staging

| Rehearsal | Expected result |
|---|---|
| Reviewed live candidate with a healthy canary and recent successful drill | Exit 0 and deployed digest equals `artifact_sha256`. |
| Same healthy candidate with a missing reviewer signature | C07 holds. Deployed digest is unchanged. |
| Same signed bundle with altered candidate bytes | C02 holds. Deployed digest is unchanged. |
| Historical example passed to the live verifier | Exit 2 on policy realm. No promotion or stale report reuse. |
| Incident after a successful release | Pager reaches the owner, the platform restores the approved version, and functional probes confirm recovery. |

Choose the thresholds for your own risk and traffic. The implementation accepts up to 50,000 evaluation rows and up to 8 MiB per JSON input. For larger benchmarks, design a reviewed extension or a predeclared, representative evaluation set. Avoid dropping hard cases to fit a limit. [Protected branches and required checks](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)

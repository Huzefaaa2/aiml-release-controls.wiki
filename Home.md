Welcome to the aiml-release-controls wiki!

**Start with a release decision.** A maintenance model gets 96 of 100 inspections right. It finds six of ten defects on older machines. The policy requires nine. Run the verifier, find the failed control and compare the signed candidate that passes.

| What you want to do | Open this guide | What you will have |
|---|---|---|
| Run the code for the first time | [First release](https://github.com/Huzefaaa2/aiml-release-controls/wiki/First-release) | Four JSON decisions and a single failure you can reproduce |
| Decide what evidence to collect | [Control catalog](https://github.com/Huzefaaa2/aiml-release-controls/wiki/Control-catalog) | Ten checks with owners, evidence and failure actions |
| Ship a maintenance classifier | [MLOps pipeline](https://github.com/Huzefaaa2/aiml-release-controls/wiki/MLOps-pipeline) | A population-aware evaluation and promotion procedure |
| Introduce an alert-triage model | [AIOps pipeline](https://github.com/Huzefaaa2/aiml-release-controls/wiki/AIOps-pipeline) | A runnable incident-triage scoring exercise and a shadow-rollout plan |
| Update a retrieval assistant | [GenAIOps pipeline](https://github.com/Huzefaaa2/aiml-release-controls/wiki/GenAIOps-pipeline) | An abstention regression test and a versioned release manifest design |
| Install the gate in delivery | [Production runbook](https://github.com/Huzefaaa2/aiml-release-controls/wiki/Production-runbook) | Signing, CI configuration, deployment handoff and an acceptance test |
| Diagnose a blocked release or incident | [Troubleshooting](https://github.com/Huzefaaa2/aiml-release-controls/wiki/Troubleshooting) | Failure isolation, evidence renewal and rollback steps |

## Where it fits

The evaluator supplies observations, two custodians sign the same evidence, and the verifier compares it with a protected policy. An adopting delivery pipeline acts on the result. Only exit `0` qualifies a candidate for promotion. Exit `1` records a control failure. Exit `2` signals an input or execution error. Keep the running version for either nonzero result.

Start in **example** mode to learn the mechanics. Use **live** mode with independently collected evidence and protected trust roots for a real release. The supported profiles are binary classification and adjudicated retrieval-augmented answers.

[Source repository](https://github.com/Huzefaaa2/aiml-release-controls) · [Evidence field reference](https://github.com/Huzefaaa2/aiml-release-controls/blob/main/docs/evidence.md) · [Release workflow](https://github.com/Huzefaaa2/aiml-release-controls/blob/main/integrations/release-gate.yml)

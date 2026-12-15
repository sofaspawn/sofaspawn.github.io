---
title: RecoveryBench
seoTitle: RecoveryBench, a benchmark for program repair across five languages
description: Tests whether a coding model can fix a bug after an earlier repair attempt has made things worse.
technologies: [Python, Rust, Podman]
order: 10
featured: true
status: Evaluation harness
repository: https://github.com/sofaspawn/regbench
demo: https://github.com/sofaspawn/regbench/blob/main/protocol.md
demoLabel: Read the study protocol
---

## Same issue, different starting code

Does a model have an easier time fixing the original bug or picking up where someone else went wrong? In the payment ledger task, a declined charge consumes its transaction ID, so a retry fails. One attempted fix lets the retry through but also allows a successful charge to go through twice.

I kept the issue and examples fixed and varied the code the model sees. Each task starts with the original bug, a misleading edit, a partial fix, or a regression. Three programs across five languages give me 15 matched sets and 60 starting points.

## Grading a repair

The Rust runner mounts the submitted file read-only in a fresh Podman container with networking disabled. Outside the container, Python compares the program’s output with the reference behaviour.

The model gets feedback from visible examples before its final submission. The grader also runs targeted probes and 64 seeded sequences of operations per starting point. That gives me a way to replay the exact sequence that exposed a bad repair.

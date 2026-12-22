# RLT-REFUTO-001 — independent correspondence verification

**Status: planned; no independent runtime results claimed.**  
2026-12-22 · RLT-FRO / thinkthoughts

Research basis: He et al., [Refuto: Testing Formalized Mathematics by Interpretation](https://arxiv.org/abs/2612.29792v1). This is an independent downstream study; it does not imply upstream endorsement or collaboration.

## Frozen starting points

All three fork main branches matched upstream main when pinned. Work proceeds on `rlt-refuto-001a`; main and the upstream datasets remain unchanged.

| Fork | Baseline commit | Baseline tree | License |
| --- | --- | --- | --- |
| [Refuto](https://github.com/thinkthoughts/Refuto/tree/rlt-refuto-001a) | `7fa4b50aceee4590d8d68a194021b8e4c58c5e25` | `c343a021d29ac7d0d4b2dc0d9b7508c47fcdb1ad` | MIT |
| [Corrigenda](https://github.com/thinkthoughts/Corrigenda/tree/rlt-refuto-001a) | `226225c780cc01c3d5150d5d82203d16018d3af6` | `41da4f2ccf49cf1a6caca4defee3cec518e6d02d` | Apache-2.0 |
| [Errata](https://github.com/thinkthoughts/Errata/tree/rlt-refuto-001a) | `db737b049306e207c1b3573a0de71a0f396a1091` | `db6ba4c99153d3bcfe2fc297d808dafea3f3bb76` | Apache-2.0 |

- [Refuto roadmap](https://github.com/thinkthoughts/Refuto/blob/rlt-refuto-001a/plans/RLT-REFUTO-001.md)
- [Corrigenda roadmap](https://github.com/thinkthoughts/Corrigenda/blob/rlt-refuto-001a/plans/RLT-REFUTO-001.md)
- [Errata roadmap](https://github.com/thinkthoughts/Errata/blob/rlt-refuto-001a/plans/RLT-REFUTO-001.md)

## Shared acceptance contract

- Distinguish proof acceptance, mathematical correspondence (including reference fidelity and caller/domain premises), artifact integrity, and execution replay. A checksum is not a proof; a correct Lean proof of an ill-chosen goal is not a correspondence finding.
- Pin source, dependency and toolchain versions, selected case IDs, expected obligations, input hashes, configuration, seeds, budgets, commands, environment, resource limits and artifact paths. Record exit status, stdout/stderr, timings, and certificate/goal/axiom provenance. Record any changes as a new candidate, never retroactively alter baseline evidence.
- Freeze test selection, predicates and scoring before the run. Keep target construction and verification independent of answer keys and labels; restrict search workers to explicitly allowed inputs. Record prior exposure. Replay and adjudication consume a frozen output only after discovery is sealed. No agent's prose or self-reported verdict promotes a claim to VERIFIED.
- Keep PASS, FAIL, UNSUPPORTED, TIMEOUT and INCONCLUSIVE distinct. A proved reference, a separation certificate, a refutation, a benign finding and no finding are different outcomes. Search exhaustion is INCONCLUSIVE for absence of defects; operational failure is not evidence that a claim is false. A valid separation shows underconstraint relative to retained theory/reference, not necessarily a defect in the original definition.
- Require immutable evidence manifests and fresh independent replay; retain disagreements and skipped/unavailable cases. Replay success is not equivalent to original finding validity. Compare declared scope against actual evidence and report denominators with exclusions and reasons.
- Begin with a resource-budgeted, model-free smoke run. Record wall time, peak memory/disk where available, and free space before and after. Do not warm all Mathlib caches or schedule full corpus runs until resource estimates and the smoke baseline support them. Do not delete unrelated caches.
- Preserve upstream attribution, licenses, and frozen datasets. Escalate sensitive security findings privately before publishing operational details; ordinary mathematical findings can be reported with minimal reproducible evidence.

## Corrigenda work package — real paired misformalizations

Corrigenda provides 220 held-out PR-derived items (170 main, 50 early), 144 scored (112 main, 32 early), and 76 excluded (65 out_sorry and 11 out_no_meaning_change). These are upstream published counts, not independent findings. Original labels and fixed revisions are answer keys; the pair is a source of controls, not proof of semantic correctness.

### 001A — integrity and smoke baseline

1. Use Python >=3.12, the project's lockfile/environment, and pinned toolchains (v4.17.0, v4.22.0, v4.33.1). Run `uv run corrigenda verify` and `uv run corrigenda list --denominator in --json` (confirm CLI flags against help). Record SHA256SUMS, selection digest, counts, provenance and exit results. Integrity alone does not independently verify labels.
2. Register a small pilot, beginning with the documented item 561 as an exposed integration smoke test (not a blinded evaluation result). Use fresh `corrigenda checkout <id> --at before/after -w <dir>` workspaces, required sandbox and pinned target builds. Capture cache/resource costs; warm only necessary toolchains. Separate labels/fix/diffs from search worker access and record any exposure.
3. Freeze the search target and Refuto config; produce certificates on before, then seal and reconstruct/replay against after. Compare with registered label only in adjudication. A matching old proof that still checks on after is not an automatic detection; a renamed/removed target is a mapping issue requiring review, not an automatic success.

### 001B — comparative benchmark protocol

Register a held-out sample by deterministic seed and strata (toolchain, split, category) without exposing answers to search workers. Use the same budgets and target semantics for comparisons; keep calibration and held-out results separate. Report paired before/after build and replay verdicts, label correspondence assessment, unrelated findings and incomplete fixes separately. Count detection only under upstream's paired scoring rule: certificate supports the labeled defect and the same argument does not settle the fixed version. If a result is unresolved, retain denominator and uncertainty; do not drop failures to improve recall.

No full-corpus execution until cost/coverage policy is registered. Any comparison to Refuto's published 74/144 across two agents must preserve the respective methods, including confirmed leads vs automatic detections, denominators and agent exposure; mechanical smoke performance is a different metric.

### Deliverable

A pinned paired-run manifest, read-only evidence artifacts, per-case provenance and outcome table, before/after replay and adjudication records for accepted findings; independent acceptance before making claims. No changes to selection, labels, archived sources or licensing metadata. Follow the program roadmap for checker feasibility and RLT-RV integration.

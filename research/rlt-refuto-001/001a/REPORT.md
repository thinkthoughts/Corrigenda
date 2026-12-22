# RLT-REFUTO-001A: Corrigenda integrity baseline

Baseline `226225c780cc01c3d5150d5d82203d16018d3af6`, tree `41da4f2ccf49cf1a6caca4defee3cec518e6d02d`. Recorded on 2026-12-22 by
the harness in [thinkthoughts/Refuto](https://github.com/thinkthoughts/Refuto/tree/rlt-refuto-001a/research/rlt-refuto-001/001a),
candidate `3155a19dd4044eac5e9605ab1c60b52a3ff4115b`. `evidence/results.json` holds every check; `MANIFEST.sha256` seals this directory.

## Results

| Subject | Status | Evidence |
| --- | --- | --- |
| Commit, tree, fork main and upstream main | PASS | All equal the registered identities |
| `corrigenda verify`, mypy, 13 tests | PASS | Upstream's own checks |
| Checksums | PASS | 894 of 894 digests match; every tracked dataset file is listed |
| Counts, recounted independently | PASS | 220 held out (170 main, 50 early); 144 scored (112, 32); 76 excluded (65 `out_sorry`, 11 `out_no_meaning_change`) |
| Splits | PASS | main, early and pilot are disjoint; the exposed list and the held-out items are disjoint |
| Provenance of all 220 items | PASS | Upstream history yields the recorded parent, merge commit, toolchain, path and diff text |
| Exclusions re-derived by `corrigenda review --scope all` | PASS | 220 items, 310 declarations, 0 mismatches |
| Item 561 materialized at `before` and `after` | PASS | Files equal the upstream blobs; the workspaces carry no Git history |
| Build of item 561 | UNSUPPORTED | `FormalConjectures.Util.ProblemImports` imports all of Mathlib at Lean v4.17.0, beyond the resource policy |

These checks establish artifact integrity and provenance. Whether each label describes the mathematics correctly remains open:
`labels/review.md` states that human mathematical verdicts have yet to be recorded, and the labels come from language models.
Upstream's build records (220 before, 144 after, 20 pilot, all exit 0) were read, and rebuilding them remains to be done.

## Findings

**F-005. Two exclusions depend on looking at one file only.** `labels/prompt.md` defines `out_sorry` as "every affected
theorem's old statement contains sorry". Items 1220 and 5829 change a definition with no affected theorem in the audited file, so the rule
holds vacuously, as their label notes say. Other files at the same `before` commits use the changed definitions in statements free of `sorry`:

- 5829, `SimpleGraph.antiRamseyNum`: `erdos_1105.parts.i` and `erdos_1105.parts.ii` in `ErdosProblems/1105.lean`
- 1220, `Set.IsIsosceles`: `erdos_503.variants.R2`, `R3`, `upper_bound` and `lower_bound` in `ErdosProblems/503.lean`

Read across files, the scored denominator could be 146 instead of 144. The published count follows upstream's stated single-file scope.
The frozen labels stay as they are; any comparison with 144 should name that scope.

**F-004. The default sandbox mode falls back silently.** With `--sandbox auto`, a missing or unusable bubblewrap leads to a build
outside any sandbox and without a warning. The README says "when available", so this is a hardening point. Pass `--sandbox bwrap` to
make a missing sandbox an error.

## Re-verify

```bash
cd research/rlt-refuto-001/001a && sha256sum -c MANIFEST.sha256
```

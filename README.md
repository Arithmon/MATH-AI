# K3 verification artifact

This repository is the minimal executable artifact accompanying the paper:

> Brieuc de La Fournière. *Failure-Driven Verification in Human–AI Mathematics: An Explicit K3 Case Study.* Accepted as a poster at the [6th Workshop on Mathematical Reasoning and AI (MATH-AI)](https://neurips.cc/virtual/2026/loc/atlanta/workshop/137559), NeurIPS 2026, Atlanta, December 12, 2026 (non-archival). Preprint: [doi:10.5281/zenodo.23117970](https://doi.org/10.5281/zenodo.23117970).

The bundle was prepared for double-blind review and is unchanged since; only this README was updated after de-anonymization.

The mathematical test object is an explicit K3 surface: the complete intersection of three diagonal quadrics in `P^5` with parameters `(1, 2, 3, 5, 7, 11)`. The submission studies the verification workflow rather than claiming that this artifact constitutes an independent peer review of the underlying K3 theorem.

## What is included

- `certificates/`: thirteen records. Nine are checked directly by the verifier; four additional certificates are supporting inputs consumed by replayed producers.
- `verification/producers/`: the producers required for the five replayed certificates and the one recomputed coverage certificate, plus their shared surface model.
- `verification/verify.py`: a one-command verifier specialized to this anonymous review bundle.

The three hour-scale certificates are included as frozen artifacts and checked by SHA-256. Their full producing closures are deliberately not included in this minimal review bundle: reproducing them requires a substantially larger computational workspace and is not part of the one-command review path.

The four supporting inputs (`closure_skeleton`, `exact_transitions`, `gluing_contract`, and `uniform_chart_lemma`) are shipped because the replayed producers read them. They are not promoted to independently verified claims by this artifact.

No paper source or original K3 repository history is included. The complete K3 atlas, with its full production closure, is archived at [doi:10.5281/zenodo.22047469](https://doi.org/10.5281/zenodo.22047469).

## Run

```bash
python -m pip install -r requirements.txt
python verification/verify.py
```

A full run has three evidence regimes:

1. **Replay** — five inexpensive certificates are regenerated. Every check and perturbation test must pass, the semantic outcome must equal its complete expected value, and the shipped certificate is checked independently of regenerated output.
2. **Recompute** — the coverage enumeration is rerun over `71,807,792` boxes and ten deterministic fields are compared with the shipped certificate. The verifier also requires evidence that recomputation rewrote the exact file being compared.
3. **Hash** — three hour-scale artifacts are checked against frozen SHA-256 values.

For a fast integrity check only:

```bash
python verification/verify.py --quick
```

## Why perturbations are present

The producers include targeted perturbation tests: coefficients, signs, bounds, or related assumptions are deliberately changed and the corresponding check is required to fail. These are regression tests for specific failure modes, not a substitute for formal proof or expert mathematical peer review.

## Scope

This artifact supports the methodological claims of the accompanying submission: in particular, that apparently green computations can survive while the mathematical statement, encoded specification, shipped artifact, or verifier is wrong. It does not claim autonomous mathematical discovery, model independence, or a fully formalized K3 proof.

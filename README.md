# Bounded Scalar Curvature Forces Smooth Extension on 4D Orbifolds

**Author:** Dave Goel (ORCID: [0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** v2  
**Permanent record:** https://mathpreprints.org/USYDE.NMZLM  
**Preprint (Zenodo, v2):** https://doi.org/10.5281/zenodo.25548862  

## Abstract

We prove that every smooth Ricci flow on a closed connected four-dimensional Riemannian orbifold with isolated quotient singularities and uniformly bounded scalar curvature obeys uniform full curvature bounds and extends smoothly on the same orbifold past any finite time `T`, settling a question of Simon. Geodesic `ε`-ball excision around the singular points and lifting the odd-degree boundary Gauss–Bonnet density to smooth uniformizing covers yield Satake's orbifold Gauss–Bonnet formula and uniform global `L²`-curvature and `L⁴`-Ricci bounds. To eliminate curvature concentration loci that meet pre-existing quotient singularities, we introduce an orbifold-stopped curvature radius that keeps exterior necks inside the smooth regular locus and prove an equivariant static bubble-tree inequality preserving all orbifold points.

---

## Preprint (`paper/` & `figs/`)

- [`paper/four_orbifold_ricci_scalar_v2.pdf`](paper/four_orbifold_ricci_scalar_v2.pdf) — Preprint PDF (`v2`, `16` pages, US Letter).
- [`paper/four_orbifold_ricci_scalar_v2.tex`](paper/four_orbifold_ricci_scalar_v2.tex) — Clean standalone LaTeX source (with the figures in `figs/`).
- [`figs/`](figs/) — Figures 1–2 (`fig1_p2_4d_orbifold_landscape.pdf`, `fig2_p2_orbifold_stopped_tree.pdf`).

---

## Companion Paper & Shared Lean 4 Formalization

This paper is the standalone 4-orbifold companion to:

- **Smooth 4-manifold companion:** Dave Goel, *Local Scalar-Curvature Bounds Force Smooth Extension in Four-Dimensional Ricci Flow* (Zenodo Concept DOI: [10.5281/zenodo.25245389](https://doi.org/10.5281/zenodo.25245389), GitHub: [`david44hello/paper_local-ricci-scalar-4d`](https://github.com/david44hello/paper_local-ricci-scalar-4d)).

## Lean 4 Verification

Lean 4 source: https://github.com/david44hello/paper_local-ricci-scalar-4d/tree/v2.00/lean (checked with `lake comparator` using `nanoda` 0.4.32). 5 of 18 checked statements are proved unconditionally (linear algebra of freely acting orthogonal groups for this paper, two groups of estimates about numbers, probability measures, and rotations for the companion paper, which shares this Lean code, and two consistency checks of the inputs on trivial data), and 13 (abstract versions of Theorems 1.1 and 2.1 and of six results of the companion paper, and five groups of proof steps, one of them for this paper) are proved from cited results and steps that the two papers prove by hand, which for Theorem 2.1 already contain the main conclusions, passed as theorem inputs (not formalized in Lean, and not custom Lean axioms). Theorem 1.1 and Theorem 2.1 are not formalized as stated.

The shared Lean 4 (`v4.35.0`, Mathlib `v4.35.0`, `module` mode) formalization covering both papers — including the orbifold-specific core statements (`lem_5_1_o4_free_action_in_so4_and_equivariant_vanishing`, `thm_2_1_so4_orbifold_cone_injectivity_bound`, `lem_5_1_D2_satake_excision_limit_and_ray_avoidance`) and conditional deduction schemes (`lem_5_1`, `thm_1_3`), checked from standard axioms with `lake comparator` and `nanoda 0.4.32` — is archived under Apache License 2.0 in [`david44hello/paper_local-ricci-scalar-4d`](https://github.com/david44hello/paper_local-ricci-scalar-4d).

---

## Repository Layout & Checksums

| Path | Role |
|---|---|
| `paper/` | Preprint PDF (`v2`, `16` pages) and standalone LaTeX source |
| `figs/` | Figures 1–2 (`fig1_p2_4d_orbifold_landscape.pdf`, `fig2_p2_orbifold_stopped_tree.pdf`) |
| `SHA256SUMS` | SHA-256 manifest for preprint, figures, and repository metadata |
| `CITATION.cff` | Citation metadata |
| `LICENSE` | Copyright and licensing terms (`All rights reserved`) |

Verify file integrity from the repository root:

```bash
sha256sum -c SHA256SUMS
```

## License

All rights reserved. Copyright © 2026 Dave Goel (see [LICENSE](LICENSE)). The shared Lean 4 formalization in [`david44hello/paper_local-ricci-scalar-4d`](https://github.com/david44hello/paper_local-ricci-scalar-4d) is licensed separately under Apache License 2.0.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v2`** — [`timestamps/v2/TIMESTAMP_PROOF.md`](timestamps/v2/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v2/SHA256SUMS.txt`](timestamps/v2/SHA256SUMS.txt) (2 files: PDF, TeX source) | RFC 3161 (DigiCert): `2026-12-23 01:56:12 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981260** (`2026-12-23 02:16:05 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->

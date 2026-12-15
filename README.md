# Bounded Scalar Curvature Forces Smooth Extension on 4D Orbifolds

**Author:** Dave Goel (ORCID: [0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v1.06` (First version: December 15, 2026)

## Abstract

We prove that every smooth Ricci flow on a closed connected four-dimensional Riemannian orbifold with isolated quotient singularities and uniformly bounded scalar curvature obeys uniform full curvature bounds and extends smoothly on the same orbifold past any finite time `T`, settling a question of Simon. Geodesic `ε`-ball excision around the singular points and lifting the odd-degree boundary Gauss–Bonnet density to smooth uniformizing covers yield Satake's orbifold Gauss–Bonnet formula and uniform global `L²`-curvature and `L⁴`-Ricci bounds. To eliminate curvature concentration loci that meet pre-existing quotient singularities, we introduce an orbifold-stopped curvature radius that keeps exterior necks inside the smooth regular locus and prove an equivariant static bubble-tree inequality preserving all orbifold points.

---

## Preprint (`paper/` & `figs/`)

- [`paper/P_151A_P2_v1.06_f5a07541.pdf`](paper/P_151A_P2_v1.06_f5a07541.pdf) — Preprint PDF (`v1.06`, `16` pages, US Letter).
- [`paper/P_151A_P2_v1.06.tex`](paper/P_151A_P2_v1.06.tex) — Clean standalone LaTeX source (compiles directly from `paper/` against `../figs/`).
- [`figs/`](figs/) — Figures 1–2 (`fig1_p2_4d_orbifold_landscape.pdf`, `fig2_p2_orbifold_stopped_tree.pdf`).

---

## Companion Paper & Shared Lean 4 Formalization

This paper is the standalone 4-orbifold companion to:

- **Smooth 4-manifold companion:** Dave Goel, *Local Scalar-Curvature Bounds Force Smooth Extension in Four-Dimensional Ricci Flow* (Zenodo Concept DOI: [10.5281/zenodo.25245389](https://doi.org/10.5281/zenodo.25245389), GitHub: [`david44hello/paper_local-ricci-scalar-4d`](https://github.com/david44hello/paper_local-ricci-scalar-4d)).

The shared Lean 4 (`v4.35.0`, Mathlib `v4.35.0`, `module` mode) formalization covering both papers — including the orbifold-specific unconditional engines (`lem_5_1_o4_free_action_in_so4_and_equivariant_vanishing`, `thm_2_1_so4_orbifold_cone_injectivity_bound`, `lem_5_1_D2_satake_excision_limit_and_ray_avoidance`) and conditional deduction schemes (`lem_5_1`, `thm_1_3`), checked from standard axioms with `lake comparator` and `nanoda 0.4.32` — is archived under Apache License 2.0 in [`david44hello/paper_local-ricci-scalar-4d`](https://github.com/david44hello/paper_local-ricci-scalar-4d).

---

## Repository Layout & Checksums

| Path | Role |
|---|---|
| `paper/` | Preprint PDF (`v1.06`, `16` pages) and standalone LaTeX source (`P_151A_P2_v1.06.tex`) |
| `figs/` | Figures 1–2 (`fig1_p2_4d_orbifold_landscape.pdf`, `fig2_p2_orbifold_stopped_tree.pdf`) |
| `SHA256SUMS` | SHA-256 manifest for preprint, figures, and repository metadata |
| `CITATION.cff` | Citation metadata (`v1.06`) |
| `LICENSE` | Copyright and licensing terms (`All rights reserved`) |

Verify file integrity from the repository root:

```bash
sha256sum -c SHA256SUMS
```

## License

All rights reserved. Copyright © 2026 Dave Goel (see [LICENSE](LICENSE)). The shared Lean 4 formalization in [`david44hello/paper_local-ricci-scalar-4d`](https://github.com/david44hello/paper_local-ricci-scalar-4d) is licensed separately under Apache License 2.0.

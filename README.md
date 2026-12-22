# Hereditary Evolution Algebras (`arXiv:2610.22248`, Question 12, Lean 4)

[![Lean 4](https://img.shields.io/badge/Lean-v4.36.0-blue.svg)](https://lean-lang.org/) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25542788.svg)](https://doi.org/10.5281/zenodo.25542788)
[![Dependencies](https://img.shields.io/badge/Dependencies-Init--only-brightgreen.svg)](HereditaryEvolutionAlgebras.lean)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Unsolved Science PR #4993](https://img.shields.io/badge/Unsolved%20Science-PR%20%234993-purple.svg)](https://github.com/Okidoki9903/unsolved-science/pull/4993)

Machine-checked Lean 4 formalization and resolution of **Question 12 (`q:hered`, Hereditary evolution algebras)** from:

> I. Kaygorodov, C. Martín González, and A. Viruel, *Evolution algebras: a survey of results and a list of open problems*, `arXiv:2610.22248` (October 2026; catalog ID `FORM-20857`).

## Problem Statement

> **Question 12 (Hereditary evolution algebras).** Characterise the evolution algebras all of whose subalgebras are evolution algebras. Is this property detected by the graphs? Is it preserved by tensor products and direct sums? What about ideals?

## Summary of Results

Over an arbitrary field $K$, call an evolution $K$-algebra $E$ **hereditary** if every subalgebra of $E$ is an evolution algebra, and **ideal-hereditary** if every ideal of $E$ is an evolution algebra. We establish and formally verify from first principles (pure `Init`-only Lean 4 `v4.36.0`, zero external imports, standard axioms only):

1. **Direct sums (Negative, every field $K$):** Neither heredity nor ideal-heredity is preserved by direct sums. The 2-dimensional nilpotent algebra $`A_2`$ ($`e_0^2 = e_0 + e_1`$, $`e_1^2 = -(e_0 + e_1)`$) is hereditary, yet $`A_2 \oplus A_2`$ contains a 3-dimensional ideal with no natural basis over $K$ (`directSum_not_idealHereditary`, `directSum_not_hereditary`).
2. **Tensor products (Negative, every field $K$, even for indecomposable/simple factors):** Neither heredity nor ideal-heredity is preserved by tensor products. Both $`A_2`$ (indecomposable, dim 2) and the simple cyclic algebra $`C_2`$ ($`f_0^2 = f_1`$, $`f_1^2 = f_0`$) are hereditary, yet $`A_2 \otimes C_2`$ contains a 3-dimensional ideal with no natural basis over $K$ (`tensorProd_not_idealHereditary`, `tensorProd_not_hereditary`).
3. **Graph detection (Sharp dichotomy across all fields $K$):**
   - If $|K| \ge 3$: **No** — neither heredity nor ideal-heredity is detected by the associated digraph $\Gamma(E, B)$, witnessed in minimal dimension 3 by $`E_3`$ vs. the perfect algebra $`E_3'(\alpha)`$ ($\alpha \in K \setminus \{0, 1\}$) (`not_graph_detected_of_card_ge_three`).
   - If $|K| = 2$: **Yes** (trivially), because over $`\mathbb{F}_2`$ the support digraph uniquely determines the structure matrix (`graph_detected_of_card_eq_two`).
4. **Ideals vs. subalgebras (Strict separation in minimal dimension 4, every field $K$):** Ideal-heredity is strictly weaker than heredity. Over every field $K$, the 4-dimensional evolution algebra $`E_4`$ ($`e_0^2 = e_0 + e_1`$, $`e_1^2 = -(e_0 + e_1)`$, $`e_2^2 = e_2 + e_3`$, $`e_3^2 = -e_1`$) is ideal-hereditary (all ideals are explicitly classified and have natural bases), yet not hereditary (it contains the 2-dimensional non-ideal subalgebra $`U_2`$) (`idealHereditary_not_hereditary_dim4`).
5. **Complete characterization in dimension $\le 3$ and sharp dimension-4 threshold:**
   - Every evolution algebra of dimension $\le 2$ over any field $K$ is hereditary (`hereditary_dim_le_two`).
   - Every perfect evolution algebra of any dimension $n$ over any field $K$ is hereditary (`hereditary_of_perfect`, a self-contained Lean 4 proof of the Ladra–Pérez-Rodríguez theorem via RREF and Hadamard products).
   - Over any field $K$ with $\operatorname{char} K \ne 2$, for any 3-dimensional evolution algebra $E$:

     $$E \text{ is hereditary} \;\Longleftrightarrow\; E \text{ is ideal-hereditary} \;\Longleftrightarrow\; E^2 \text{ is an evolution algebra}$$

     (`dim3_hereditary_iff_idealHereditary_iff_square_evol`).
   - In dimension 4, both reverse implications fail over every field $K$: $`E_4`$ is ideal-hereditary but not hereditary, while $`(A_2 \oplus A_2)^2`$ is an evolution algebra (a 2-dimensional zero algebra) even though $`A_2 \oplus A_2`$ is not ideal-hereditary (`square_evol_not_idealHereditary_dim4`).

Scope note: An intrinsic classification of all hereditary evolution algebras in arbitrary dimension $n \ge 4$ remains open.

## Files

- `HereditaryEvolutionAlgebras.lean` — Standalone pure Lean 4 (`v4.36.0`, `Init`-only, 2,829 lines) formalization of all definitions and 11 main theorems.
- `lean-toolchain` — Specifies `leanprover/lean4:v4.36.0`.
- `verify_all.py` — Portable stdlib-only Python verification script (exact arithmetic over $\mathbb{Q}$ and exhaustive checks over finite fields, plus static hygiene checks).
- `REPORT.md` — Full technical report with theorem statements, proof architecture, and axiom audit.
- `LICENSE` — MIT License.

## Reproduction

```bash
lean HereditaryEvolutionAlgebras.lean
python3 verify_all.py
```

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25542788](https://doi.org/10.5281/zenodo.25542788)
- **Concept DOI (all versions):** [10.5281/zenodo.25542787](https://doi.org/10.5281/zenodo.25542787)
- **Zenodo Record:** https://zenodo.org/record/25542788

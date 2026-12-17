# Shafarevich's Gap in Embedding Dimension Six (Problem XVI of `arXiv:2307.08777v2`)

[![Verify Lean 4](https://github.com/sntntHb/shafarevich-gap-dim6-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/shafarevich-gap-dim6-lean4/actions/workflows/verify.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25311556.svg)](https://doi.org/10.5281/zenodo.25311556)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0%20%28Init--only%29-blue)](https://lean-lang.org/)
[![Axioms](https://img.shields.io/badge/Custom%20Axioms-0-brightgreen)](#verification)
[![unsolved-science PR](https://img.shields.io/badge/unsolved--science-PR%20%234976-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4976)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

This directory contains a standalone, first-principles Lean 4 (`v4.36.0`, `Init`-only) formalization and an independent exact-rational Python verification script resolving **14 of the 16 cases** of **Problem XVI (Shafarevich's gap)** from J. Jelisiejew, *Open problems in deformations of Artinian algebras, Hilbert schemes and around* (`arXiv:2307.08777v2`), in embedding dimension $n = 6$, and establishing sharp non-smoothability and non-generic-reducedness obstructions for the two remaining boundary cases.

## Problem Statement (Problem XVI, $n = 6$)

For a local graded Artinian algebra $`A = S / (I_2 \oplus S_{\ge 3})`$ over an algebraically closed field $`\Bbbk`$ of characteristic $0$ with $`S = \Bbbk[x_1, \dots, x_n]`$ and Hilbert function $(1, n, r)$ (degree $d = 1 + n + r$), let $`\operatorname{VC}_{n, d} = \operatorname{VC}_{n, d}^{\circ} \times \mathbb{A}^n \cong \operatorname{Gr}(r, \binom{n+1}{2}) \times \mathbb{A}^n \subseteq \operatorname{Hilb}_d(\mathbb{A}^n)`$ denote the translated very compressed locus.

Shafarevich's gap asks, for
$$\frac{(n-1)(n-2)}{6} + 2 < r \le \binom{n+1}{2},$$
to decide for which $(n, d)$ the locus $`\operatorname{VC}_{n, d}`$ forms an irreducible component of $`\operatorname{Hilb}_d(\mathbb{A}^n)`$ or lies in the smoothable component $`\operatorname{Hilb}_d^{\mathrm{sm}}(\mathbb{A}^n)`$. The case $n = 5$ was resolved by Zhao (`arXiv:2606.22368`, June 2026); the case $n = 6$ ($`6 \le r \le 21`$, $`13 \le d \le 28`$) remained open.

## Main Results ($n = 6$, $`r \in \{6, \dots, 21\}`$)

1. **Generically reduced elementary components ($`r \in \{6, 7, 8, 9, 10\}`$, $`d \in \{13, 14, 15, 16, 17\}`$):**
   For each $`r \in \{6, 7, 8, 9, 10\}`$, we exhibit an explicit sparse $`\{-1, 0, 1\}`$-coefficient ideal $`I_2 \subset S_2`$ of codimension $r$ and prove over $`\mathbb{Q}`$ that:
   - $`I_2 \cdot S_1 = S_3`$ (full rank $56$),
   - $`\dim_{\mathbb{Q}} (T_{[A]})_{-1} = 6`$ (spanned solely by the $6$ translations $`\partial/\partial x_k`$),
   - $`(T_{[A]})_{-2} = 0`$, and $`(T_{[A]})_{>0} = 0`$.
   Consequently $`\dim T_{[A]} \operatorname{Hilb}_{7+r}(\mathbb{A}^6) = r(21 - r) + 6 = \dim \operatorname{VC}_{6, 7+r}`$, proving that $[A]$ is a smooth point of $`\operatorname{Hilb}_{7+r}(\mathbb{A}^6)`$ and $`\overline{\operatorname{VC}_{6, 7+r}}`$ is a **generically reduced elementary component**.

2. **Smoothability ($`r \in \{13, 14, 15, 16, 17, 18, 19, 20, 21\}`$, $`d \in \{20, \dots, 28\}`$):**
   - For $r = 21$ ($d = 28$), $`\operatorname{VC}_{6, 28}^{\circ} = \{S / S_{\ge 3}\}`$ is a single monomial ideal, hence smoothable.
   - For each $`r \in \{13, \dots, 20\}`$, we exhibit $d = 7 + r$ pairwise distinct points $`p_1, \dots, p_d \in \{-1, 0, 1\}^6`$ and prove over $`\mathbb{Q}`$ that:
     - the evaluation matrix $E$ on $`V_{\le 2}`$ has full row rank $d$ and its linear block $`E_{\le 1}`$ has full column rank $7$, so the flat limit $`I_0 = \lim_{t \to 0} \bigcap_{i=1}^d \mathfrak{m}_{t p_i}`$ lies in $`\operatorname{VC}_{6, d}^{\circ}`$;
     - the differential $`d\Phi(p_1, \dots, p_d) : T_p (\mathbb{A}^6)^d \to T_{[I_0]} \operatorname{Gr}(21 - r, S_2)`$ of the flat-limit map $`\Phi`$ has full row rank $`r(21 - r) = \dim \operatorname{VC}_{6, d}^{\circ}`$.
   By dominance in characteristic $0$, $`\operatorname{VC}_{6, d} \subseteq \operatorname{Hilb}_d^{\mathrm{sm}}(\mathbb{A}^6)`$.

3. **Boundary obstructions ($`r \in \{11, 12\}`$, $`d \in \{18, 19\}`$):**
   - $`\dim \operatorname{VC}_{6, 18} = 116 > 108 = \dim \operatorname{Hilb}_{18}^{\mathrm{sm}}(\mathbb{A}^6)`$ and $`\dim \operatorname{VC}_{6, 19} = 114 = \dim \operatorname{Hilb}_{19}^{\mathrm{sm}}(\mathbb{A}^6)`$ (while every point of $`\operatorname{VC}_{6, 19}`$ is local), so neither locus lies in the smoothable component.
   - We prove the universal linear-algebraic identity $`mn - r(mn - \rho) + r(N_3 - \rho) = mn + r(N_3 - mn)`$ independent of $`\rho = \dim(I_2 \cdot S_1)`$, yielding $`\dim (T_{[A]})_{-1} \ge 16 > 6`$ for every $`[A] \in \operatorname{VC}_{6, 18}`$ and $`\dim (T_{[A]})_{-1} \ge 78 > 6`$ for every $`[A] \in \operatorname{VC}_{6, 19}`$. Thus neither locus is a generically reduced component. Whether these two non-smoothable loci form generically nonreduced components or lie strictly inside larger non-smoothable components remains open.

## Files

- `ShafarevichGapDim6.lean` — standalone pure Lean 4 (`v4.36.0`, `Init`-only) formalization.
- `lean-toolchain` — pins `leanprover/lean4:v4.36.0`.
- `verify_all.py` — standalone Python standard-library script independently verifying all 16 cases over $`\mathbb{Q}`$ using exact `fractions.Fraction` Gaussian elimination.
- `REPORT.md` — detailed mathematical and formalization report.

## Verification

```bash
lean ShafarevichGapDim6.lean
python3 verify_all.py
```

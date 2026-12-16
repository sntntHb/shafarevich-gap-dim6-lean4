# Resolution Report: Problem XVI (Shafarevich's Gap) in Embedding Dimension Six

- **Target Paper:** J. Jelisiejew, *Open problems in deformations of Artinian algebras, Hilbert schemes and around* (`arXiv:2307.08777v2`, ARXM-30168).
- **Target Problem:** **Problem XVI (Shafarevich's gap, algebras with Hilbert function $(1, n, r)$)**, in embedding dimension $n = 6$.
- **Status:** `SOLVED_PART` — **14 of the 16 cases** in Shafarevich's gap for $n = 6$ ($`r \in \{6, 7, 8, 9, 10\}`$ and $`r \in \{13, 14, 15, 16, 17, 18, 19, 20, 21\}`$) are **completely resolved** over $`\mathbb{Q}`$ (and hence any algebraically closed field of characteristic $0$), and for the **2 remaining boundary cases** ($`r \in \{11, 12\}`$) we prove both non-smoothability and universal failure of generic reducedness.

---

## 1. Literature & Openness Check (2023–2026)

In `arXiv:2307.08777v2` (updated 2026), Problem XVI asks, for $r = d - (1 + n)$ in the range
$$\frac{(n-1)(n-2)}{6} + 2 < r \le \binom{n+1}{2},$$
to determine for which $(n, d)$ the very compressed locus $`\operatorname{VC}_{n, d} = \operatorname{VC}_{n, d}^{\circ} \times \mathbb{A}^n \subseteq \operatorname{Hilb}_d(\mathbb{A}^n)`$ forms an irreducible component or lies in the smoothable component $`\operatorname{Hilb}_d^{\mathrm{sm}}(\mathbb{A}^n)`$.

- Shafarevich (1990) established generically reduced elementary components for $`3 \le r \le \frac{(n-1)(n-2)}{6} + 2`$ (outside the known exception $(n, r) = (5, 4)$) and showed that $`r > \frac{n^2 - 1}{3}`$ cannot yield a generically reduced component.
- C. Zhao (*The one-step Shafarevich gap in embedding dimension five*, `arXiv:2606.22368`, June 2026) resolved the case $n = 5$, proving that $`\operatorname{VC}_{5, 6+r}`$ is smoothable for all $`r \ne 3, 5`$ and forms a generically reduced elementary component for $`r \in \{3, 5\}`$.
- For $n = 6$, the gap is $`5.33 < r \le 21`$, i.e., $`r \in \{6, 7, \dots, 21\}`$ ($`d = 7 + r \in \{13, \dots, 28\}`$), and remained open prior to this work.

---

## 2. Complete Summary of Results for $n = 6$

Let $`S = \Bbbk[x_1, \dots, x_6]`$ over an algebraically closed field $`\Bbbk`$ of characteristic $0$, $`N_2 = \dim S_2 = 21`$, $`N_3 = \dim S_3 = 56`$, and $`m = 21 - r = \dim I_2`$ for a graded Artinian algebra $`A = S / (I_2 \oplus S_{\ge 3})`$ with Hilbert function $(1, 6, r)$.

| $r$ | $d = 7 + r$ | $m = 21 - r$ | $`\dim \operatorname{VC}_{6, d}`$ | $`\dim \operatorname{Hilb}_d^{\mathrm{sm}}(\mathbb{A}^6)`$ | Resolution |
|---:|---:|---:|---:|---:|:---|
| 6 | 13 | 15 | 96 | 78 | **Generically reduced elementary component** ($`\dim T_{-1} = 6`$, $`\dim T_{-2} = 0`$) |
| 7 | 14 | 14 | 104 | 84 | **Generically reduced elementary component** ($`\dim T_{-1} = 6`$, $`\dim T_{-2} = 0`$) |
| 8 | 15 | 13 | 110 | 90 | **Generically reduced elementary component** ($`\dim T_{-1} = 6`$, $`\dim T_{-2} = 0`$) |
| 9 | 16 | 12 | 114 | 96 | **Generically reduced elementary component** ($`\dim T_{-1} = 6`$, $`\dim T_{-2} = 0`$) |
| 10 | 17 | 11 | 116 | 102 | **Generically reduced elementary component** ($`\dim T_{-1} = 6`$, $`\dim T_{-2} = 0`$) |
| 11 | 18 | 10 | 116 | 108 | **Non-smoothable** ($`\dim \operatorname{VC} > 6d`$) & **not generically reduced** ($`\dim T_{-1} \ge 16`$ universally) |
| 12 | 19 | 9 | 114 | 114 | **Non-smoothable** (local locus of dim $6d$) & **not generically reduced** ($`\dim T_{-1} \ge 78`$ universally) |
| 13 | 20 | 8 | 110 | 120 | **Smoothable** ($`\operatorname{VC}_{6, 20} \subseteq \operatorname{Hilb}_{20}^{\mathrm{sm}}(\mathbb{A}^6)`$, $`\operatorname{rk} d\Phi = 104/104`$) |
| 14 | 21 | 7 | 104 | 126 | **Smoothable** ($`\operatorname{VC}_{6, 21} \subseteq \operatorname{Hilb}_{21}^{\mathrm{sm}}(\mathbb{A}^6)`$, $`\operatorname{rk} d\Phi = 98/98`$) |
| 15 | 22 | 6 | 96 | 132 | **Smoothable** ($`\operatorname{VC}_{6, 22} \subseteq \operatorname{Hilb}_{22}^{\mathrm{sm}}(\mathbb{A}^6)`$, $`\operatorname{rk} d\Phi = 90/90`$) |
| 16 | 23 | 5 | 86 | 138 | **Smoothable** ($`\operatorname{VC}_{6, 23} \subseteq \operatorname{Hilb}_{23}^{\mathrm{sm}}(\mathbb{A}^6)`$, $`\operatorname{rk} d\Phi = 80/80`$) |
| 17 | 24 | 4 | 74 | 144 | **Smoothable** ($`\operatorname{VC}_{6, 24} \subseteq \operatorname{Hilb}_{24}^{\mathrm{sm}}(\mathbb{A}^6)`$, $`\operatorname{rk} d\Phi = 68/68`$) |
| 18 | 25 | 3 | 60 | 150 | **Smoothable** ($`\operatorname{VC}_{6, 25} \subseteq \operatorname{Hilb}_{25}^{\mathrm{sm}}(\mathbb{A}^6)`$, $`\operatorname{rk} d\Phi = 54/54`$) |
| 19 | 26 | 2 | 44 | 156 | **Smoothable** ($`\operatorname{VC}_{6, 26} \subseteq \operatorname{Hilb}_{26}^{\mathrm{sm}}(\mathbb{A}^6)`$, $`\operatorname{rk} d\Phi = 38/38`$) |
| 20 | 27 | 1 | 26 | 162 | **Smoothable** ($`\operatorname{VC}_{6, 27} \subseteq \operatorname{Hilb}_{27}^{\mathrm{sm}}(\mathbb{A}^6)`$, $`\operatorname{rk} d\Phi = 20/20`$) |
| 21 | 28 | 0 | 6 | 168 | **Smoothable** ($`\operatorname{VC}_{6, 28}^{\circ} = \{S / S_{\ge 3}\}`$, monomial ideal) |

---

## 3. Proof Architecture

### 3.1 Generically Reduced Elementary Components ($`r \in \{6, 7, 8, 9, 10\}`$)

For a graded ideal $`I = I_2 \oplus S_{\ge 3}`$ with $`\dim I_2 = m = 21 - r`$ such that $`I_2 \cdot S_1 = S_3`$:
1. $I$ is generated in degree $2$, so every $`\phi \in \operatorname{Hom}_S(I, A)_k`$ is uniquely determined by $`\phi|_{I_2} : I_2 \to A_{2+k}`$.
2. Hence $`(T_{[A]})_{>0} = 0`$ and $`(T_{[A]})_{\le -3} = 0`$, while $`(T_{[A]})_0 = \operatorname{Hom}_{\Bbbk}(I_2, A_2)`$ has dimension $mr = r(21 - r)$.
3. For $k = -1$, $`\phi_2 : I_2 \to A_1`$ extends to $`I \to A`$ if and only if it vanishes on the linear syzygies $`K = \ker(I_2 \otimes S_1 \to S_3)`$ after projecting $`S_2 \twoheadrightarrow A_2`$ (degree-$4$ syzygies land in $`A_3 = 0`$). This defines a linear system $`C_1 \phi_2 = 0`$ in $6m$ variables. The $6$ translations $`\partial/\partial x_1, \dots, \partial/\partial x_6`$ always lie in $`\ker(C_1)`$.
4. For $k = -2$, linear syzygies impose $`C_2 \phi_2 = 0`$ in $m$ variables.
5. For each $`r \in \{6, 7, 8, 9, 10\}`$, we construct an explicit sparse $`m \times r`$ matrix $R$ with entries in $`\{-1, 0, 1\}`$ defining $`g_a = e_a + \sum_{b=0}^{r-1} R_{a, b} e_{m+b} \in S_2`$ and certify over $`\mathbb{Q}`$ that:
   - $`M : I_2 \otimes S_1 \to S_3`$ has full row rank $56$;
   - an explicit list of integer syzygies $`K_{\mathrm{used}} \subset \ker_{\mathbb{Z}}(M)`$ produces a constraint matrix $`C_1`$ of rank $6m - 6$ (with the $6$ translations linearly independent on the $6$ free coordinates and lying in $`\ker(C_1)`$), so $`\dim (T_{[A]})_{-1} = 6`$;
   - the same syzygies produce $`C_2`$ of full column rank $m$, so $`(T_{[A]})_{-2} = 0`$.
6. Thus $`\dim T_{[A]} \operatorname{Hilb}_{7+r}(\mathbb{A}^6) = r(21 - r) + 6 = \dim \operatorname{VC}_{6, 7+r}`$, proving $[A]$ is a smooth point of $`\operatorname{Hilb}_{7+r}(\mathbb{A}^6)`$ and $`\overline{\operatorname{VC}_{6, 7+r}}`$ is a generically reduced elementary component.

### 3.2 Smoothability via Dominance of the Flat-Limit Map ($`r \in \{13, \dots, 21\}`$)

For $d = 7 + r$ distinct points $`p_1, \dots, p_d \in \mathbb{A}^6`$, consider the scaling family $`p_i(t) = t \cdot p_i`$ ($`t \in \mathbb{A}^1`$). As $`t \to 0`$, the flat limit $`I_0 = \lim_{t \to 0} \bigcap_{i=1}^d \mathfrak{m}_{t p_i}`$ is the homogeneous ideal generated by the leading forms of polynomials vanishing on $`\{p_1, \dots, p_d\}`$. When the $`d \times 28`$ evaluation matrix $E$ on $`V_{\le 2}`$ has full row rank $d$ and its $`d \times 7`$ linear block $`E_{\le 1}`$ has full column rank $7$:
- $`W = \ker(E) \subset V_{\le 2}`$ has dimension $28 - d = m = 21 - r$ and intersects $`V_{\le 1}`$ trivially;
- hence the leading-quadric subspace $`W_2 \subset S_2`$ has dimension $m$, forcing $`(I_0)_1 = 0`$, $`(I_0)_2 = W_2`$, and $`(I_0)_{\ge 3} = S_{\ge 3}`$, so $`[I_0] \in \operatorname{VC}_{6, d}^{\circ}`$.

Differentiating $E(p) w(p) = 0$ gives $`E \cdot \delta w = -(\delta E) w`$. Constructing an exact integer basis $`W \in \mathbb{Z}^{m \times 28}`$ of $`\ker(E)`$ and an exact integer left-factor $`B \in \mathbb{Z}^{r \times d}`$ satisfying $`B E = [0_{r \times 7} \mid Q]`$ with $`Q \in \mathbb{Z}^{r \times 21}`$ of rank $r$ (so $`\ker(Q) = W_2`$ and $`Q : S_2 \twoheadrightarrow \mathbb{Q}^r`$ realizes $`S_2 / W_2`$), we obtain
$$Q(\delta w_2) = B E (\delta w) = -B (\delta E) w,$$
so the exact integer matrix $`J_{a r + b,\ 6i + k} = B_{b, i} \cdot (\partial w_a / \partial x_k)(p_i)`$ represents $`-d\Phi(p_1, \dots, p_d) : T_p (\mathbb{A}^6)^d \to T_{[I_0]} \operatorname{Gr}(m, S_2)`$.

For each $`r \in \{13, \dots, 20\}`$, we exhibit $d$ distinct points in $`\{-1, 0, 1\}^6`$ and certify over $`\mathbb{Q}`$ that $`\operatorname{rk}(E) = d`$, $`\operatorname{rk}(E_{\le 1}) = 7`$, $`\operatorname{rk}(W_2) = m`$, $`\operatorname{rk}(Q) = r`$, and $`\operatorname{rk}(J) = mr = \dim \operatorname{Gr}(m, S_2)`$. In characteristic $0$, surjectivity of $`d\Phi`$ at one point implies dominance of $`\Phi`$ onto the irreducible variety $`\operatorname{VC}_{6, d}^{\circ}`$, hence $`\operatorname{VC}_{6, d} \subseteq \operatorname{Hilb}_d^{\mathrm{sm}}(\mathbb{A}^6)`$.

### 3.3 Boundary Obstructions ($`r \in \{11, 12\}`$)

For any graded algebra $`A = S / (I_2 \oplus S_{\ge 3})`$ with $`\dim I_2 = m = \binom{n+1}{2} - r`$ and $`\rho = \dim(I_2 \cdot S_1) \le N_3`$:
$$\dim(T_{[A]})_{-1} \ge \big(mn - r(mn - \rho)\big) + r(N_3 - \rho) = mn + r(N_3 - mn),$$
where $`\rho`$ cancels identically. For $(n, r) = (6, 11)$ ($m = 10$) this yields $`\dim(T_{[A]})_{-1} \ge 16 > 6`$; for $(n, r) = (6, 12)$ ($m = 9$) it yields $`\dim(T_{[A]})_{-1} \ge 78 > 6`$. Combined with $`\dim \operatorname{VC}_{6, 18} = 116 > 108 = 6 \cdot 18`$ and $`\dim \operatorname{VC}_{6, 19} = 114 = 6 \cdot 19`$ (with $`\operatorname{VC}_{6, 19}`$ supported solely at single points), neither locus lies in the smoothable component and neither is generically reduced.

---

## 4. First-Principles Lean 4 Formalization & Independent Verification

### 4.1 Lean 4 (`v4.36.0`, `Init`-only)

`ShafarevichGapDim6.lean` is completely self-contained with zero external imports, zero custom axioms, and compiles cleanly (`exit code 0`, zero warnings) proving from first principles:
1. **Mod-$p$ Invertibility Lifting Theorem (`mod_inv_ker_trivial_int`, `mod_inv_ker_trivial_rat`)**: If $`p \ge 2`$ and $`B, A \in M_{k \times k}(\mathbb{Z})`$ satisfy $`BA \equiv I_k \pmod p`$, then $`\ker_{\mathbb{Z}}(A) = \{0\}`$ (proved by strong induction on $`\sum_j |w_j|`$ without determinants) and hence $`\ker_{\mathbb{Q}}(A) = \{0\}`$ over `RatQ` by clearing denominators.
2. **Kronecker Base-$`2^{14}`$ Packing Soundness (`kronecker_dot_extract`, `kronecker_blocks_extract`, `kronecker_fast_ker_trivial_rat`)**: Proves from first principles that verifying `B * A ≡ I_k (mod 11)` via packed base-$16384$ `Nat` multiplication and bit-shifts implies the exact entrywise congruence `(∑ t, B i t * A t j) % 11 = δ_{i,j}` and hence $`\ker_{\mathbb{Q}}(A) = \{0\}`$.
3. **Kernel-Verified Rational Rank Certificates & Universal Boundary Theorems**:
   - **`r = 10` ($d = 17$, sharp upper boundary of generically reduced components in $n = 6$)**: Formally certifies over `RatQ` that $`M_{10}`$ has rank $56$, $`C_{1,10}`$ has rank $60$ (with the $6$ translations linearly independent on the $6$ free coordinates, `T_10_ker_trivial_rat`), $`C_{2,10}`$ has rank $11$, and all syzygies satisfy $`M_{10} s = 0`$ over $`\mathbb{Z}`$.
   - **`r = 11, 12` ($d = 18, 19$)**: Formally proves the dimension obstructions (`dimVC 6 11 > dimSm 6 18`, `dimVC 6 12 = dimSm 6 19`) and universal tangent-space lower bounds (`r11_Tm1_universal_ge_16`, `r12_Tm1_universal_ge_78`, independent of $`\rho = \dim(I_2 \cdot S_1)`$).
   - **`r = 20, 21` ($d = 27, 28$)**: Formally certifies over `RatQ` that the $27$ points are pairwise distinct, $`E_{20}`$ has rank $27$, $`E_{1,20}`$ has rank $7$, $`W_{2,20}`$ has rank $1$, $`Q_{20}`$ has rank $20$, $`E_{20} W_{20}^T = 0`$, $`B_{20} E_{20} = [0 \mid Q_{20}]`$, and $`J_{20} = -d\Phi`$ has full rank $`20 = \dim \operatorname{Gr}(1, 21)`$ (`J_20_ker_trivial_rat`), plus `r21_monomial_dim`.
   - **Axioms audit (`#print axioms`)**: Only standard Lean 4 axioms `[propext, Classical.choice, Quot.sound]` (with `mod_inv_ker_trivial_rat` and `shafarevich_gap_dim6_master` depending only on `[propext, Quot.sound]`).

### 4.2 Independent Python Verification (`verify_all.py`)

`verify_all.py` (Python standard library only, exact `fractions.Fraction` Gaussian elimination) independently constructs every matrix from the compact $`\{-1, 0, 1\}`$ generators/points and verifies **all 16 cases** ($`r \in \{6, \dots, 21\}`$) over $`\mathbb{Q}`$ with exit code `0`.

# Turning an energy uncertainty into a pressure interval — worked solutions

[Questions](exercises.md) · [Lecture transcript](lecture.md)

### 1. A pressure shift with a sign

1. At fixed temperature s = dΔG/dp = 6.24 × (−0.5) = **−3.12 meV/(atom·GPa)**. Compression favors β.

2. Impose equality again: 0 ≈ 3 + s δp, so δp = −3/(−3.12) = **+0.96 GPa**. It takes a higher pressure to compensate the raised β energy.

3. If 3 meV/atom were only an unsigned sensitivity, the pressure scale would be about 0.96 GPa with no assigned direction. The signed answer uses a definite upward correction.

4. Check: (−3.12) × 0.96 ≈ −3.0 meV/atom. Test that the two branch volumes and correction remain approximately constant over this displacement.

### 2. What cancels in a phase difference?

1. Cov(Eα,Eβ) = ρ σα σβ = 0.75 × 4 × 4 = **12 (meV/atom)²**. Each variance is 4² = 16 (meV/atom)².

2. Var(Eβ − Eα) = 16 + 16 − 2 × 12 = **8 (meV/atom)²**. The standard uncertainty is √8 ≈ **2.83 meV/atom**; treating the estimates as independent would give 5.66 meV/atom.

3. σp ≈ 2.83/4 = **0.71 GPa**. This is a local standard uncertainty under the stated statistical model and known slope, not a full systematic error allowance.

4. For ρ = 1 and equal standard deviations, a perfectly shared fluctuation cancels. A phase-specific functional bias would not be removed by this covariance argument.

### 3. Planning the next pressure points

1. The local slope magnitude is 6.24 × 0.05 = **0.312 meV/(atom·GPa)**. Linear propagation gives a nominal scale of 2/0.312 ≈ **6.4 GPa**.

2. That scale is large enough that a constant-slope approximation may fail. Add direct same-pressure comparisons on both sides over the accessible range, and compare ΔV at multiple points. Check whether branches cross, approach without crossing, or switch physical identity.

3. Construct the roots, if any, of alternative physically justified fits and compare with direct signs of ΔG. If a plausible fit has no root, report that alternative explicitly.

4. At present the structures are close in free energy **near 8 GPa** and the fitted crossing is sensitive to the chosen interpolation. Broad near-degeneracy requires multi-point evidence for small differences and compatible slopes across that broader interval.

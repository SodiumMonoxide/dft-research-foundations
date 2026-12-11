# Pressure as a Prediction You Can Lose — worked solutions

[Questions](exercises.md) · [Lecture transcript](lecture.md)

### 1. A pressure shift with changing volume contrast

1. Use dΔH/dp = ΔV for two relaxed static branches. From 0 to 2 GPa the average ΔV is (−1.0 − 0.6)/2 = −0.8 Å³/atom.
2. The enthalpy shift is 6.24 × (−0.8) × 2 ≈ −9.98 meV/atom. B therefore remains about 7.02 meV/atom higher at 2 GPa.
3. The subsequent slope is approximately 6.24 × (−0.6) = −3.74 meV/(atom·GPa). Closing the residual gap takes another 7.02/3.74 ≈ 1.88 GPa, placing the crossing near 3.9 GPa.
4. If one used only the ambient slope throughout, one would predict 17/6.24 ≈ 2.7 GPa. Compression weakened the volume advantage, explaining the upward shift.

### 2. An independent consistency check

1. Normalize the endpoints: +36/6 = +6 and −18/6 = −3 meV/atom.
2. Linear interpolation gives p* = 2 + 3 × 6/(6+3) = 4 GPa. The secant slope is (−3−6)/(5−2) = −3 meV/(atom·GPa).
3. Converting that slope to ΔV gives −3/6.24 ≈ −0.48 Å³/atom, consistent with the reported volumes.
4. The agreement checks normalization and sign. A strongly curved branch or competing spin transition can move the root away from the secant, so calculate near 4 GPa to narrow the bracket.

### 3. Design a counterfactual before computing

1. Compute E(V) or direct relaxed enthalpies for both phases over an overlapping pressure range. Use each phase's equilibrium volume at the same external pressure.
2. If B becomes larger before the proposed crossing, then dΔH/dp turns positive there. The original extrapolation cannot explain B becoming more competitive in that interval.
3. Compare magnetic branches under matched constraints. If the lower-energy magnetic state changes the relative volume or removes the predicted crossing, report a spin-dependent mechanism and track the separate branches.
4. If the thermodynamic crossing survives but the experimental transformation is delayed on compression and reverses at a different pressure on decompression, barriers or nucleation are plausible. Assess pressure cycling and temperature or time dependence before identifying the delay with an error in the equilibrium boundary.

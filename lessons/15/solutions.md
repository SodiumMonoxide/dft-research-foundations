# Finding a phase boundary at matched external pressure — worked solutions

[Questions](exercises.md) · [Lecture transcript](lecture.md)

### 1. Estimate a first crossing from zero-pressure data

1. Use ΔH(p)≈ΔE(0)+pΔV near the initial point. With B minus A, ΔE is positive and ΔV negative, so compression favors B.
2. The local slope is −1.4×6.24=−8.74 meV/(atom GPa). Setting the estimated enthalpy difference to zero gives p≈28/8.74=3.20 GPa.
3. Increasing the offset by 4 meV/atom shifts this estimate up by 4/8.74=0.46 GPa. This sensitivity assumes a nearly unchanged volume contrast and smooth branches. Actual relaxed enthalpies should bracket the intersection.

### 2. Interpolate a crossing and check the slope

1. The finite-difference slope is (−3−9)/(5−2)=−4 meV/(atom GPa). Divide by 6.24 to infer ΔV≈−0.641 Å³/atom, consistent with the reported −0.64.
2. Linearly interpolating from 2 GPa gives p*=2+9/4=4.25 GPa. At 2 GPa A is favored; at 5 GPa B is favored among the two candidates.
3. Calculate at least one pressure near 4.25 GPa to assess curvature and phase identity. If the volume response varies rapidly, pointwise ΔV or a local enthalpy fit improves the estimate.

### 3. Rescue a comparison made at one common volume

1. Equal energy at equal volume is a fixed-volume statement. The slopes correspond to different pressures, so this point does not establish coexistence under an imposed common external pressure.
2. At a trial p, minimize E(V)+pV independently for each branch, including the intended internal and cell-shape relaxations. At a smooth interior minimum −dE/dV=p.
3. Subtract the resulting minima at the same p and repeat until the sign of the difference is bracketed. Alternatively look for a line of slope −p tangent to both curves; equal intercept corresponds to equal enthalpy.
4. Verify both volumes lie inside the sampled range and report temperature and reference conventions. A pressure sweep can show hysteresis even if an equilibrium crossing exists.

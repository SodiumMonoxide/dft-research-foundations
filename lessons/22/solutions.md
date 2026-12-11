# What changes when the crystal warms up? — worked solutions

[Questions](exercises.md) · [Lecture transcript](lecture.md)

### 1. How far does an entropy difference move the crossing?

1. For β minus α, ΔS > 0 and ΔV < 0. At 300 K, kBT ≈ 25.85 meV. The integrated entropy contribution under the stated average is δΔG ≈ −0.3 × 25.85 = −7.76 meV/atom.

2. The pressure slope is −0.8 × 6.24 = −4.99 meV/(atom·GPa). At the old crossing, β is now favored. Lowering pressure is required to offset that stabilization.

3. Set 0 ≈ −7.76 − 4.99 δp, giving **δp ≈ −1.55 GPa**. Equivalently integrate dP/dT = ΔS/ΔV along the first-order coexistence line.

4. The number assumes an average entropy difference over the heating interval; using the endpoint entropy as a constant down to 0 K would generally be unjustified.

### 2. Counting a soft mode correctly

1. For one changed mode, ΔF ≈ kBT ln(ωβ/ωα) = 25.85 ln(1/2) ≈ −17.92 meV. Verify that both frequency quanta are small compared with kBT before using this approximation.

2. Sum branches and average over wave vectors: 2 × (1/20) × (−17.92) = **−1.79 meV/primitive cell**. The other branches contribute zero to the difference.

3. One atom per primitive cell gives **−1.79 meV/atom**. No extra factor of 1/3 belongs in the sum. For a larger primitive cell, divide the total per cell by the correct atom count.

4. One grid point carrying weight 1/20 may inaccurately represent a narrow soft region. Refine the integration around that region and use the quantum oscillator expression if either mode leaves the high-temperature limit.

### 3. Choosing the next calculation

1. Translate the mismatch into the required change in ΔG: 2 × 0.5 × 6.24 = **6.24 meV/atom**. Divide by kBT ≈ 25.85 meV to obtain an entropy scale near 0.24 kB/atom if entropy alone provides the change.

2. Inspect the unstable wave vector and eigenvector. Use a commensurate cell, apply positive and negative displacements, and evaluate E(Q) near zero. A reproducible downhill direction identifies a candidate distorted structure to relax.

3. A harmonic free energy for an imaginary frequency is undefined in the stable-oscillator construction. Follow the distorted minimum or use an appropriate anharmonic free energy method. Replacing ω with its magnitude would invent a positive force constant.

4. Check if the measurement gives an equilibrium pressure or a rate-dependent onset. A 6 meV/atom target for a thermal correction is informative only to the extent that the experimental comparison is thermodynamic.

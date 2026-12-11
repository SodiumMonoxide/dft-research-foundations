# Testing crystal stability with the right phonon mode — worked solutions

[Questions](exercises.md) · [Lecture transcript](lecture.md)

### 1. Check the curvature of a frozen distortion

1. The central curvature is [E(+Q)+E(−Q)−2E(0)]/Q². Here the numerator is −3.2 meV/cell=−0.0032 eV/cell, the denominator 0.0016 Å².
2. K≈−2.0 eV/(cell·Å²). The parent has a downhill direction within this coordinate if the sign persists at smaller amplitudes and tighter numerical precision.
3. At 0.02 Å the displacement is halved, so the quadratic energy change is one quarter: about −0.40 meV/cell. A frequency also requires the effective mass and consistent eigenvector normalization.

### 2. Identify what a phonon scan covers

1. With three atoms in three dimensions there are 3N=9 branches at each q. At Γ, three are acoustic translations in the ideal bulk crystal and six are optical.
2. The phase factor for translation by one first-axis lattice vector is exp(i 2π/3). Three translations return the original phase. A 3×1×1 supercell, containing nine atoms, is one compatible choice.
3. A Γ-only primitive-cell result leaves this instability untested. Use real frozen patterns from the q and −q pair, check the force-constant range and relax a commensurate distorted cell. A denser electronic k mesh alone does not add this nuclear periodicity to a primitive-cell relaxation.

### 3. Assess a reported high-temperature phase

1. Confirm a stationary reference at the intended volume, stress and spin state. Test displacement amplitude, electronic force precision, real-space interaction range and the relevant q. Inspect translation sum rules near Γ and follow the same mode by eigenvector.
2. Use a commensurate supercell and compute E at positive and negative small amplitudes along that mode. A robust negative quadratic curvature and lower-energy relaxed structure support a local static instability.
3. If the harmonic instability survives, compare the measured high-temperature volume and explore anharmonic stabilization or correlated fluctuations with an appropriate finite-temperature method. An unstable quadratic oscillator cannot be inserted directly into the standard harmonic free-energy formula.
4. Report what each calculation establishes: the tested static curvature, any lower-energy candidate structure, and the extra evidence needed for stability at 600 K. A phonon sign change by itself does not locate an equilibrium first-order phase boundary.

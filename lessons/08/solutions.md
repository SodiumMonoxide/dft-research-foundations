# Choosing a Pseudopotential and Plane-Wave Cutoff for Phase Energies and Pressures — worked solutions

[Questions](exercises.md) · [Lecture transcript](lecture.md)

### 1. What does a higher cutoff cost?

1. The radius of the allowed sphere in reciprocal space scales as the square root of cutoff. The number of points in three dimensions scales as volume times cutoff to the power 3/2.
2. The energy ratio is 625/400 = 1.5625; its square root is 1.25. The basis multiplier is 1.5625 × 1.25 ≈ 1.953. Estimate 58,600 plane waves.
3. Doubling real-space cell volume doubles the reciprocal-point density and gives roughly 117,200 plane waves per Bloch point.
4. Runtime also depends on the number of bands, sampled wave vectors, FFT cost, eigensolver, parallel efficiency and self-consistent iterations. Time a representative trial.

### 2. Read a cutoff table for the right quantity

1. From 500 to 600 eV the energy difference moves by −0.2 meV/atom. That particular change is smaller than the energy target. The earlier shift of −2.1 was not.
2. The reported pressure in B moves by −0.25 GPa in the same step, larger than the pressure target. The residual offset at 600 eV also exceeds 0.10 GPa.
3. Continue at a higher cutoff for both phases at fixed geometries and inspect the pressure changes. Once the basis is adequate, relax each structure at the target pressure.
4. A fixed geometry whose true pressure differs from the target can retain a pressure offset even with a converged basis. Separate changes with cutoff from this physical strain, then recompute the actual enthalpy difference at matched pressures.

### 3. Test a potential at high compression

1. For each potential separately converge basis and reciprocal sampling at both ordinary and highly compressed volumes. Keep composition, functional and electronic or magnetic branch comparable.
2. Within each family construct E(V) relative to its own reference and compute pressure and phase enthalpy differences. Do not use the absolute cross-family energy offset as a stability signal.
3. Compare high-pressure curvature, volume contrast and phase ordering. A growing discrepancy with compression that persists under numerical refinement signals model sensitivity.
4. Seek an independent all-electron comparison or a pressure-dependent experimental reference. If the high-pressure branches disagree without such evidence, report both outcomes and the compression interval where the choice matters.

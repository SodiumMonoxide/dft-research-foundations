# Choosing an Exchange-Correlation Approximation and a Benchmark That Tests Your Claim — worked solutions

[Questions](exercises.md) · [Lecture transcript](lecture.md)

### 1. What is the energy of a lattice mismatch?

1. Volume scales as the cube of the edge: (1.010)³ − 1 = 0.0303, about 3.03%.
2. For small hydrostatic strain, ΔE ≈ ½ B V (ΔV/V)². This uses a harmonic expansion around one minimum.
3. Insert ½ × 150 × 20 × (0.0303)² ≈ 1.38 GPa·Å³/atom. Multiplying by 6.24 gives approximately 8.6 meV/atom.
4. This measures the elastic strain scale of that phase. It is not by itself the error in the energy difference of two phases, which can have different curvatures and equilibrium volumes.

### 2. Separate geometry and electronic method

1. The two self-consistent relaxed-method results differ by −7 − (+8) = −15 meV/atom, reversing the ordering.
2. Along X geometries switch X to Y: −1 − 8 = −9. Under Y change geometries: −7 − (−1) = −6. The shifts sum to −15.
3. Alternatively change geometry under X: +5 − 8 = −3. Then change functional at Y geometries: −7 − 5 = −12. Again the shifts sum to −15.
4. The attribution depends on the path because method and geometry interact. Report the full four entries and units rather than claiming unique percentages for independent contributions.

### 3. Hold out a benchmark

1. Document the calibration set, including temperature, phase and definitions. A Kohn–Sham gap and an optical onset differ by excitation effects; reproducing the onset by tuning a parameter does not establish an accurate fundamental gap.
2. Before viewing an independent pressure boundary, specify candidate structures, structural and magnetic relaxations and the sign convention for the pressure prediction. Compute a parameter-sensitivity interval around the chosen calibration.
3. Compare to measurements that were held out, ideally a structural transition pressure plus an independent volume jump or magnetic signature at comparable temperature.
4. If the boundary misses while the volumes match, examine energy offsets, ordering and omitted entropy. If the compressibility and spacing also disagree, prioritize the pressure-dependent bonding model before further parameter fitting.

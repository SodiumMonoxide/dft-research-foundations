# Metallic occupations and the meaning of smearing — worked solutions

[Questions](exercises.md) · [Lecture transcript](lecture.md)

### 1. How hot is an electronic width?

1. The thermal energy is approximately 300 × 8.617×10⁻⁵ = 0.02585 eV.
2. The dimensionless exponent is (0.10)/(0.02585) ≈ 3.87. Then f = 1/[1+exp(3.87)] ≈ 1/(1+48) ≈ 0.020.
3. If k_BT = 0.10 eV, T ≈ 0.10/(8.617×10⁻⁵) ≈ 1,160 K. At an energy 0.10 eV above μ the occupation in this hotter electronic ensemble would be about 0.27.
4. A numerical Gaussian width has no identical temperature interpretation; even physical Fermi–Dirac electronic occupations do not specify a lattice temperature in a static calculation.

### 2. A crossed mesh-and-width test

1. Reducing the width on the coarse mesh shifts the result by +6.0 meV/atom. On the dense mesh it shifts by +3.3 meV/atom.
2. Refining the grid at the narrow width changes +2.0 to +0.8, a shift of −1.2 meV/atom. The narrowest and densest result has not demonstrated the requested 0.5 tolerance.
3. The changes are coupled. The difference of width effects, 3.3 − 6.0 = −2.7 meV/atom, shows why simultaneous changes alone can be misleading.
4. Compute a still denser mesh at 0.05 eV, then a smaller width at sufficient sampling, following the same electronic branch. Until both changes are small, retain the possibility of a different zero-width ordering.

### 3. Match a thermodynamic claim to an output

1. For B minus A, ΔF_el = −50.006 − (−50.000) = −0.006 eV/cell, favoring B by 6 meV/cell in this electronic contribution.
2. The entropy-term difference is TΔS_el = 0.050 − 0.030 = +0.020 eV/cell. Because U_el = F_el + TS_el, ΔU_el = −0.006 + 0.020 = +0.014 eV/cell.
3. The signs differ because B has the larger electronic entropy. Adding back TS returns internal energy at the same electronic temperature; it does not reconstruct the zero-temperature limit.
4. For fixed pressure combine consistent ionic/static and thermal terms, avoiding double counting the static electronic contribution. Include vibrational free energies and other relevant entropy, minimize F+pV for each phase, and normalize to the same material amount before comparing.

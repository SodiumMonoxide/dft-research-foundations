# Choosing an experiment that can identify a crystal structure — worked solutions

[Questions](exercises.md) · [Lecture transcript](lecture.md)

### 1. Estimating a peak separation

1. For the same reflection, Q = 2π/d. With dβ = 0.985 dα, Qβ = 2.00/0.985 = **2.0305 Å⁻¹**. Compression shifts the peak toward larger Q.

2. The shift is +0.0305 Å⁻¹, about **3.05 instrumental widths**. This looks promising for isolated strong peaks; the intrinsic width and any pressure-induced strain must also be checked.

3. A fitted center can have a smaller statistical uncertainty than the peak width, while systematic miscalibration can shift all peaks. Use another strong reflection to track that scale and a second symmetry-sensitive reflection to test phase identity.

4. If reporting 2θ, apply the actual wavelength and Bragg condition. The 1.5% spacing shift cannot be converted to a universal angular separation in degrees.

### 2. Can the experiment see a weak superlattice peak?

1. Intensity is the squared modulus of the scattering amplitude. Under the stated leading-order assumption I(Q)/I(Q₀) ≈ (Q/Q₀)², provided the parent normalization and other conditions are unchanged.

2. The predicted intensity ratio to the parent is 1.0%/9 = **0.11%**, below the 0.2% floor. Its absence therefore has little power to reject Q₀/3.

3. The minimum accessible amplitude is approximately Q₀√(0.2/1.0) ≈ **0.45Q₀**. Freeze several displacement amplitudes to check that the small-displacement calibration works over this range.

4. If overlapping peaks set the floor, more counting time alone may not help. Select a less contaminated reflection, change scattering geometry, or use another probe responsive to the displaced species.

### 3. Designing a comparison that could reject both candidates

1. Simulate both structures at matched pressures in a common indexing convention. Calculate relative intensities of the diagnostic and reference reflections at the experimental wavelength; flag overlaps with pressure-cell and impurity peaks.

2. For the candidate Raman feature, identify the eigenvector and symmetry, the allowed polarization, and its separation from nearby peaks. Check signal strength against background and total linewidth, not only nominal instrument resolution.

3. Specify both models' predictions before fitting the diagnostic data. Use parent peaks to calibrate lattice scale and an independently accessible polarization to test the vibrational assignment. A missing signal matters only if the predicted peak is detectable.

4. If neither model matches the reserved observables, revisit phase mixtures, stress, temperature and structural candidates. A fit to the lattice parameter alone would not resolve those alternatives.

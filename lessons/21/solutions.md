# What pays for a pressure-driven phase change? — worked solutions

[Questions](exercises.md) · [Lecture transcript](lecture.md)

### 1. Reconciling two energy columns

1. Write the differences in a common convention: ΔE = +12 meV/atom, ΔV = −0.7 Å³/atom. Both phases must have been relaxed at the same external pressure under equivalent constraints.

2. Using 1 GPa·Å³ = 6.24 meV gives pΔV = 4 × (−0.7) × 6.24 = −17.47 meV/atom. Compression favors the smaller cell, which checks the negative sign.

3. ΔH = 12 − 17.47 = **−5.47 meV/atom**. The mechanical advantage overcomes the internal-energy penalty at the calculated central values. A 6 meV/atom uncertainty reaches across zero, so the actual ordering remains unresolved at that precision.

4. At this pressure the local slope should be dΔH/dp = −0.7 × 6.24 ≈ −4.37 meV/(atom·GPa). A neighboring common-pressure point tests the sign and size independently.

### 2. Following curved enthalpy branches

1. Use dΔH/dp = ΔV and approximate each 1 GPa segment by its average volume difference. From 1 to 2 GPa the mean is (−1.0 − 0.8)/2 = −0.9 Å³/atom; from 2 to 3 GPa it is −0.7 Å³/atom.

2. ΔH(2) ≈ 9 − 0.9 × 6.24 = +3.38 meV/atom. ΔH(3) ≈ 3.38 − 0.7 × 6.24 = **−0.98 meV/atom**.

3. The sign changes between 2 and 3 GPa. Linear interpolation in that last enthalpy interval gives 2 + 3.38/(3.38 + 0.98) ≈ **2.78 GPa**. Place an additional point there; the last interval has a varying slope.

4. If a new point violates the bracket, check branch identity, volume normalization, residual stress and any discontinuity. A smooth integration requires the same physical branches throughout.

### 3. Testing a bonding explanation

1. Choose a common parent, one volume near coexistence, one spin pattern and one normalized distortion coordinate Q. Evaluate four amplitudes, for example 0, +q, −q and +2q, with identical constraints on other coordinates.

2. Form E(Q) − E(0) in meV/atom; plot it against Q and track both the affected orbital characters and their occupations. ±q also tests the expected even symmetry. Distortion-related changes at fixed volume cannot be attributed to an explicit pΔV term.

3. At 4 GPa, compare the fixed-volume lowering with the **17.5 meV/atom** mechanical scale from question 1 and with numerical uncertainty. Peak motion with a barely resolved 1 meV/atom lowering provides weak evidence for a dominant bonding energy. A robust large lowering and consistent occupancy changes motivate the proposed model.

4. Four constrained energies identify sensitivity to this mode. They do not uniquely assign the entire condensation energy to one bond. A second volume or another magnetic arrangement would test a competing explanation.

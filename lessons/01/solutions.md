# Comparing Enthalpies from Density Functional Calculations — worked solutions

[Questions](exercises.md) · [Lecture transcript](lecture.md)

### 1. A pressure budget for a denser polymorph

1. Set ΔX = X(B) − X(A). Then ΔE₀ = +27 meV/atom and ΔV₀ = −1.5 Å³/atom.
2. Along a relaxed branch dH/dp = V. A constant volume difference gives ΔH(p) ≈ ΔE₀ + pΔV₀. Each GPa changes the difference by 6.24 × (−1.5) = −9.36 meV/atom.
3. Solving 27 − 9.36p = 0 gives about 2.9 GPa. At 4 GPa ΔH ≈ −10.4 meV/atom, favoring B among these candidates.
4. Relax both cells at a second pressure and compare ΔV. If it varies appreciably, integrate ΔV(p) or evaluate optimized enthalpies directly.

### 2. What does a frozen displacement establish?

1. Subtract matched enthalpies. ΔH = −5.131 − (−5.127) = −0.004 eV/atom = −4 meV/atom, so B is favored by this static calculation.
2. Use E(Q) − E(0) ≈ KQ²/2. Here K ≈ 2 × 0.00090/(0.03)² = 2.0 eV/(cell·Å²) with the stated coordinate.
3. The pressure–volume term is constant at fixed cell, so the curvature describes a restoring force for this mode in A.
4. Local stability in other modes and strain directions needs separate checks. A switching time would additionally require a pathway and a rate model.

### 3. Match the calculation to the constraint

1. For bulk, specify temperature, hydrostatic pressure and composition. In the static limit relax each candidate under that pressure, comparing E + pV per atom.
2. For the film, prescribe the same in-plane lattice vectors and epitaxial orientation, relax permitted out-of-plane strain and atomic positions, and apply the actual normal traction.
3. At zero normal traction, compare minimized energies under that in-plane constraint. Treat interfaces and surfaces consistently if present in the model.
4. Equal volumes allow different strain tensors and elastic energies. Vary the in-plane misfit and examine the ordering. A change in ranking would identify a coupling missed by using volume alone.

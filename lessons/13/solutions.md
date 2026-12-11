# Extracting pressure from a volume scan — worked solutions

[Questions](exercises.md) · [Lecture transcript](lecture.md)

### 1. Obtain pressure from two neighboring energies

1. The central volume is (19.7+20.3)/2=20.0 Å³/atom. The energy difference is −12 meV/atom=−0.012 eV/atom across 0.6 Å³/atom.
2. The central slope is −0.012/0.6=−0.020 eV/Å³. Pressure is the negative energy slope, hence p≈+0.020×160.2=+3.20 GPa.
3. A positive internal pressure is consistent with a branch whose energy falls as it expands. Repeat with a smaller interval or local fit to see how much the finite-difference estimate depends on spacing.

### 2. Use stress to locate a zero-pressure volume

1. Between 18.3 and 18.6 the pressure drops by 1.8 GPa over 0.3 Å³/atom. The local slope is −6.0 GPa per (Å³/atom).
2. At 18.3 the pressure is 1.2 GPa above zero. Expand by 1.2/6.0=0.2 Å³/atom to estimate V≈18.5 Å³/atom. The zero lies inside the bracket.
3. In the tension-positive convention the mean of the three normal stresses is −p, here −1.2 GPa. If the state is hydrostatic, every normal component is −1.2 GPa. A specified volume can leave unequal normal stresses if cell shape is constrained. In that case the sign of an individual component cannot be inferred from pressure alone. Compare traces first, then examine the deviations from their mean.

### 3. Diagnose a kink in a volume scan

1. Label every point by relaxed symmetry, local coordination and magnetic moments. Use the final configurations on either side as independent starts at two or three overlapping volumes around the kink.
2. Hold the desired volume fixed at each point. Allow the same internal and shape freedoms for all starts. Identify separate branches and fit each smooth sequence over its supported interval.
3. Check −dE/dV against hydrostatic stress on each branch, with matched energy and volume normalization. Multiple endpoints at a common volume indicate a branch competition that a single polynomial can conceal.
4. Use additional points where the energy or pressure ordering changes. A high-order fit may reduce residuals without reproducing either branch's derivative or structural identity.

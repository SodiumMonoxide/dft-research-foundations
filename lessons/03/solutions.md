# Magnetic Order and Cell Choice in Density Functional Calculations — worked solutions

[Questions](exercises.md) · [Lecture transcript](lecture.md)

### 1. Choose a commensurate magnetic cell

1. The sign sequence along z is plus, minus, plus. One primitive z translation reverses the magnetization.
2. Two such translations restore it. A 1×1×2 cell is 7.6 Å long along z and contains two magnetic ions.
3. A 2×1×1 cell keeps a 3.8 Å repeat along z, forcing consecutive planes to be translationally equivalent. This prevents the proposed order.
4. This result is specific to the stated pattern. A modulation along x or an in-plane checkerboard requires different translations.

### 2. Distinct starting states and endpoints

1. The two listed site moments sum to +3.6, zero and zero μB/cell. The last two states retain substantial local moments. If the listed moments are atomic projections, also integrate the full-cell spin density to check the net moments, including spin outside the projectors.
2. Opposite-moment endpoints differ by 0.2 meV/cell, within tolerance. Compare atomic coordinates, consistently partitioned moments and symmetry-equivalent relabelings before counting them as one minimum.
3. The lowest opposite arrangement gains 12 meV/cell, or 6 meV per magnetic ion, against the parallel endpoint.
4. Count distinct endpoints. The lowest tested ordering might still lose to a longer-period or noncollinear arrangement.

### 3. Test symmetry trapping

1. Build a cell with two primitive translations along x. Check that the imposed displacement changes sign between them and fits the simulation period.
2. At matched lattice vectors and magnetic state, displace by small positive and negative amplitudes. Remove symmetry constraints that project the distortion out. Compute the unperturbed reference too.
3. Estimate K from [E(+Q)+E(−Q)−2E(0)]/Q². A reproducible negative value as the amplitude is reduced supports negative harmonic curvature.
4. Relax from both signs and compare symmetry-related domains. If only distant finite-amplitude states are lower, a barrier may separate them from a locally stable parent.

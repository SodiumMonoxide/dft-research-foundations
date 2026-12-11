# When an electronic calculation has finished and a structure has not — worked solutions

[Questions](exercises.md) · [Lecture transcript](lecture.md)

### 1. Estimate the remaining displacement

1. Let x denote displacement from the current geometry. In a local quadratic approximation, the energy change is −Fx + kx²/2. The force is downhill, so a positive force initially favors positive x.
2. At the minimum, −F+kx=0. The shift is x=F/k=+0.12/6.0=+0.020 Å. The estimated change in energy is −F²/(2k)=−0.0144/12 eV=−0.0012 eV, a lowering of 1.2 meV.
3. Check by substituting x: the linear term gives −2.4 meV and the quadratic term gives +1.2 meV. For several coupled free coordinates the inverse Hessian replaces the scalar 1/k. One force and curvature do not determine relaxation along all directions.

### 2. Read three stopping criteria

1. The electronic energy change is 2×10⁻⁶ eV/cell, below the stated electronic threshold of 10⁻⁵. This supports convergence of that electronic metric at the current geometry.
2. The free-atom force exceeds tolerance by 0.09/0.02=4.5. Check the ionic termination message, any maximum-step stop, and the optimizer history. Continue or repair the geometry search.
3. At prescribed volume, pressure is a physical output. Record its value and sign. If the target is zero external pressure and volume is free, the residual 1.5 GPa is also relevant. Specify a project pressure tolerance, check basis dependence of stress, and optimize or scan the cell volume.

### 3. Test whether electronic noise corrupts a force

1. For a displacement h the central estimate is −[E(+h)−E(−h)]/(2h). A force of +0.055 eV/Å predicts differences of about −1.10 meV at h=0.01 Å and −2.20 meV at 0.02 Å. The competing +0.040 eV/Å estimate instead predicts −0.80 and −1.60 meV. These predictions assume the central slope is insensitive to h over the tested range.
2. Use one reference geometry, the same cell and spin branch, and matched basis, occupation and k sampling. Tighten electronic convergence by an order of magnitude at both signs of each displacement. Use the energy definition conjugate to the reported forces.
3. Recompute the slopes. A large change on tightening the electronic loop implicates electronic noise. A reproducible drift with h suggests finite-step truncation or departure from the local regime.
4. For a target force precision of 0.005 eV/Å at h=0.01 Å, the energy *difference* must be reproducible to about 2h×0.005 eV/Å=0.10 meV or better. Compare this with the 0.30 meV separation between the predictions. Check signs, coordinate units, constrained components and symmetry projection if the discrepancy persists at adequate precision.

# When an electronic calculation has finished and a structure has not — exercises

[Lecture transcript](lecture.md) · [Worked solutions](solutions.md)

### 1. Estimate the remaining displacement

An electronic calculation has converged for one fixed geometry. The only free coordinate has residual force +0.12 eV/Å and positive local curvature 6.0 eV/Å². Estimate the direction and size of the next displacement to the minimum, the energy available on relaxation, and whether this result applies to a different free coordinate.

### 2. Read three stopping criteria

For a fixed-volume internal relaxation, the final electronic energy change is 0.000002 eV/cell, the largest residual force on a free atom is 0.09 eV/Å, and the internal hydrostatic pressure is +1.5 GPa. The planned electronic tolerance is 0.00001 eV/cell, and the free-coordinate force tolerance is 0.02 eV/Å. Which result needs attention? What would change in a zero-external-pressure calculation?

### 3. Test whether electronic noise corrupts a force

Two small-displacement calculations give a central-difference force of +0.040 eV/Å, whereas the force routine returns +0.055 eV/Å. Design a test with displacements of ±0.01 and ±0.02 Å. Specify the expected energy differences, the required controls, and a criterion for deciding which issue to investigate.

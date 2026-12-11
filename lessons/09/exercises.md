# Designing Comparable k-Point Sampling for Candidate Cells — exercises

[Lecture transcript](lecture.md) · [Worked solutions](solutions.md)

### 1. Convert target spacing to a mesh

An orthorhombic cell has side lengths 3, 4 and 10 Å. Choose integer counts giving reciprocal-vector spacing no larger than 0.25 Å⁻¹ along each axis. What happens to the x count in a cell doubled along x?

### 2. Distinguish a mesh-size effect from a phase effect

With common smearing and fixed geometries, the energy difference B minus A at successively denser matched meshes is −8.0, +1.2, +2.8 and +2.6 meV/atom. On another centering of the densest meshes it is +2.0. The target is 0.5 meV/atom. Can you endorse the magnitude? What about its sign?

### 3. Plan a defect-supercell control

A pristine cell has 8×8×8 sampling. A team compares it with a 2×2×2 defective supercell sampled only at Γ, claiming exact folding ensures equivalent sampling. Design two controls that separate integration and defect-image effects.

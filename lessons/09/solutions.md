# Designing Comparable k-Point Sampling for Candidate Cells — worked solutions

[Questions](exercises.md) · [Lecture transcript](lecture.md)

### 1. Convert target spacing to a mesh

1. For an orthogonal cell use reciprocal lengths 2π/aᵢ. They are approximately 2.094, 1.571 and 0.628 Å⁻¹.
2. Divide by the maximum spacing and round upward: ceil(8.38), ceil(6.28), ceil(2.51), giving 9×7×3.
3. For a doubled x length the reciprocal x length is about 1.047 Å⁻¹. The same maximum spacing requires ceil(4.19) = 5 points, giving a 5×7×3 starting mesh.
4. These rounded grids match a spacing target approximately. For exact folding equivalence of an unperturbed doubled crystal choose commensurate counts and compatible offsets, such as 10 primitive versus 5 doubled-cell points in x.

### 2. Distinguish a mesh-size effect from a phase effect

1. The coarse result favors B and the three denser results favor A. The coarse sign is not robust to sampling.
2. The last same-centering change is −0.2 meV/atom, within the target. Changing the centering at the highest density changes the result by −0.6, outside the target.
3. Both tested dense centerings give a positive sign. A is provisionally favored among those tests, but a precise value to 0.5 meV/atom is not yet supported.
4. Refine both centerings or at least the more sensitive phase, keeping the common comparison settings. Check smearing sensitivity particularly if either phase has a Fermi surface. Report actual full meshes, shifts, and differences on the most demanding cases.

### 3. Plan a defect-supercell control

1. First repeat the pristine structure in the 2×2×2 supercell. A commensurate 4×4×4 supercell mesh with a compatible offset matches the density of the primitive 8×8×8 mesh.
2. Compare the pristine supercell with both Γ and that mesh, normalizing consistently. Γ alone for this supercell folds only a subset of the primitive dense mesh; agreement requires testing.
3. For the actual defective cell, compare defect formation energy at Γ and several finite meshes with matching reference calculations. The defect breaks primitive periodicity.
4. Finally increase the real-space separation of defects at comparable reciprocal resolution. A persistent formation-energy shift with supercell size points to image or concentration effects, even after reciprocal integration appears adequate.

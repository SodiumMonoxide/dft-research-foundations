# Choosing a Pseudopotential and Plane-Wave Cutoff for Phase Energies and Pressures — exercises

[Lecture transcript](lecture.md) · [Worked solutions](solutions.md)

### 1. What does a higher cutoff cost?

At fixed cell volume a calculation contains about 30,000 plane waves at 400 eV. Estimate the count at 625 eV. With an additional doubling of cell volume, estimate the count per Bloch point. State why these ratios do not predict runtime alone.

### 2. Read a cutoff table for the right quantity

At cutoffs 400, 500 and 600 eV, ΔE(B−A) is +4.2, +2.1 and +1.9 meV/atom at fixed phase geometries. Residual hydrostatic pressure relative to a target in B is +0.80, +0.42 and +0.17 GPa. The goals are 0.5 meV/atom in energy difference and 0.10 GPa in pressure. Which observable appears more sensitive and what do you test?

### 3. Test a potential at high compression

A soft potential freezes a shallow shell in the core; another treats that shell as valence. Their absolute totals differ by hundreds of eV per atom. Describe a transferable comparison that can detect failure of the frozen-shell description at high pressure.

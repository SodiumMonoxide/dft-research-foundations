# Reading a band plot and a density of states together — worked solutions

[Questions](exercises.md) · [Lecture transcript](lecture.md)

### 1. Find the indirect band edge

1. The cross-point difference is +0.01−(−0.04)=0.05 eV, or 50 meV. The two extrema occur at different wave vectors, giving an indirect Kohn–Sham gap for the stated extrema.
2. The direct separations are 0.12−(−0.04)=0.16 eV at k₁ and 0.01−(−0.10)=0.11 eV at k₂. The smaller of these two is 110 meV. Other wave vectors must be checked before naming it the minimum direct gap of the crystal.
3. Optical absorption depends on transition matrix elements, direct or phonon-assisted processes, and electron–hole interactions. A computed one-electron gap does not by itself determine the optical onset.

### 2. A DOS curve seems to fill a gap

1. The candidate band-edge separation on the grid is −0.005−0.015=−0.020 eV. This indicates about 20 meV of overlap if the band identities and occupations are verified. A path can miss a pocket located off the line.
2. The DOS broadening is 100 meV, five times the overlap scale. Tails could obscure a real gap or make a shallow pocket difficult to characterize. A small plotted value at the Fermi level alone cannot resolve the issue.
3. Use a denser uniform or locally refined search around both extrema. Verify band connectivity, occupation and self-consistency with the intended spin and spin–orbit treatment. Compare both eigenvalues and the DOS as sampling and display broadening are varied.

### 3. Design a meaningful experiment comparison

1. Verify composition, crystal structure, strain, temperature and magnetic state. Check extrema throughout the Brillouin zone and make a matched calculation with the measured structure to test the structural contribution.
2. At the same geometry find the minimum direct separation and examine allowed optical transitions. Compare selection rules and consider phonon-assisted or excitonic effects when relevant.
3. Test a physically motivated alternative electronic treatment for the same geometry, with its own numerical checks. A band-resolved measurement or a charge-addition/removal gap provides different constraints than a single optical threshold.
4. Report the 0.4 eV numerical difference between two named observables. Assigning the entire difference to the functional requires independent evidence that structure and excitation effects do not explain it.

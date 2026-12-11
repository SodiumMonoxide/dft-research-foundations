# Reviewing numerical evidence before trusting a phase ranking — worked solutions

[Questions](exercises.md) · [Lecture transcript](lecture.md)

### 1. Translate pressure precision into an energy tolerance

1. Close to the crossing, d(ΔH)/dp=ΔV for relaxed hydrostatic branches. Convert using 1 GPa·Å³=6.24 meV.
2. The target change is 0.5×0.35×6.24=1.09 meV/atom. Aim for a demonstrably smaller numerical sensitivity if other error sources must share the budget.
3. The conversion uses the local volume difference. If it nearly vanishes, a small energy error produces a large pressure shift; determine the slope from multiple points and report the limits of the linear approximation.

### 2. Analyze an interacting convergence pair

1. At the original cutoff, the sampling change gives +7.5−3.0=+4.5 meV/atom. At the original grid, the cutoff change gives +3.8−3.0=+0.8 meV/atom. Sampling had the larger measured effect.
2. An additive forecast would be 3.0+4.5+0.8=8.3 meV/atom. The joint calculation gives 6.9, so the cross-difference is 6.9−8.3=−1.4 meV/atom. On the denser grid the cutoff change is 6.9−7.5=−0.6 meV/atom, reversing the +0.8 meV/atom shift measured on the baseline grid.
3. The final tested sampling change is 6.6−6.9=−0.3 meV/atom at the higher cutoff. This is a local sensitivity, not a confidence interval. A is lower for every listed setting. Test further if the intended resolution or pressure dependence requires it.

### 3. Choose the next four jobs

1. First inspect the existing output definitions. Choose one consistent electronic energy convention suitable for the project's temperature and a matched smearing protocol. Check that both reference structures represent the intended pressure and magnetic states.
2. One defensible four-job design calculates A and B on a reference mesh, then A and B on a denser mesh with all other settings fixed. Compute ΔH on each mesh and take their difference. The reference pair restores comparability if the archived pair used incompatible definitions.
3. Use consistent per-atom normalization, pseudopotentials, cutoff and cell geometries. For a comparison of relaxed phase boundaries, subsequently check whether re-relaxation affects the result; the four fixed-geometry jobs isolate the electronic sampling variable.
4. Compare the shift with a preselected tolerance. If still large, the next allocation should test finer sampling and its coupling to smearing. If small, identify which remaining approximation could plausibly change the scientific conclusion.

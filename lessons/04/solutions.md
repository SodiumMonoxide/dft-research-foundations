# Designing Accuracy Backward from the Scientific Claim — worked solutions

[Questions](exercises.md) · [Lecture transcript](lecture.md)

### 1. Translate a pressure resolution into energy

1. Linearize ΔH near the crossing. The magnitude of its slope is 6.24 × 0.65 = 4.06 meV/(atom·GPa).
2. A 0.40 GPa shift corresponds to 4.06 × 0.40 ≈ 1.62 meV/atom. Any budget that consumes the full scale leaves no room for other uncertainties.
3. The numerical change corresponds to 0.50/4.06 ≈ 0.12 GPa. This is a sensitivity to a tested change, not automatically a statistical confidence interval.
4. If the volume contrast halves, the energy slope halves. The same energy change then moves the boundary twice as far.

### 2. Inspect a two-setting refinement

1. The diagonal comparison gives 2.6 − 3.0 = −0.4 meV/atom. That diagonal is a change in two controls at once.
2. At sparse sampling the cutoff shift is +0.7; at dense sampling it is +0.9. At the fine cutoff the sampling shift is −1.1 meV/atom. Opposite signs create cancellation along the diagonal.
3. The interaction contrast is (2.6 − 1.7) − (3.7 − 3.0) = +0.2 meV/atom. The individual shifts already exceed the assumed tolerance.
4. Increase sampling beyond the dense mesh at fixed fine cutoff, then check a higher cutoff on that mesh. Compare the resulting difference, and check stress if the target is a phase boundary.

### 3. Decide which limitation to attack

1. The pressure target corresponds to 5 × 0.2 = 1 meV/atom. The tested numerical change represents about 0.06 GPa; the method spread represents roughly 1 GPa.
2. The +2 meV/atom thermal correction raises ΔG. With negative pressure slope, restoring ΔG = 0 needs about +0.4 GPa. This conversion assumes the slope remains similar locally.
3. Compare both functionals on the same candidate geometries and then on their independently relaxed structures. Compare the separate phases' vibrational free energies near the bracket at the experimental temperature.
4. State conditional boundaries for the tested methods and temperature models. Two functionals do not supply a statistical distribution; a 0.2 GPa absolute claim would outrun the evidence.

# Designing Accuracy Backward from the Scientific Claim — exercises

[Lecture transcript](lecture.md) · [Worked solutions](solutions.md)

### 1. Translate a pressure resolution into energy

The two phases differ in volume by 0.65 Å³ per atom at a proposed boundary. A scientific decision needs a pressure resolution of 0.40 GPa. How large is the corresponding enthalpy scale? If residual numerical changes account for 0.50 meV/atom, what pressure sensitivity does this represent?

### 2. Inspect a two-setting refinement

A signed energy difference in meV/atom is 3.0 at coarse cutoff and sparse mesh, 3.7 at fine cutoff and sparse mesh, 1.7 at coarse cutoff and dense mesh, and 2.6 at fine cutoff and dense mesh. Does comparing only the first and last establish a residual below 0.5 meV/atom? Which check comes next?

### 3. Decide which limitation to attack

Near a predicted crossing the slope is −5 meV/(atom·GPa). The last numerical refinement changed the gap by 0.3 meV/atom. A second plausible functional changes it by 5 meV/atom, and an estimated vibrational contribution at the experimental temperature is +2 meV/atom. You wish to quote a boundary to 0.2 GPa. Propose the next two comparisons and an honest interim claim.

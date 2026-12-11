# A Defensible First Pilot: Which Calculations Earn the Next Allocation — worked solutions

[Questions](exercises.md) · [Lecture transcript](lecture.md)

### 1. Calculate the allocation

1. Ten production jobs consume 10 × 1.5 × 16 = 240 core-hours. Two validation jobs add 2 × 2 × 32 = 128 core-hours, for 368 core-hours.
2. Four production jobs fit at once. Ten jobs therefore require three waves: 3 × 1.5 = 4.5 hours. Both validation jobs fit together and add 2 hours, giving 6.5 hours in the absence of queueing.
3. Storage is 12 × 8 = 96 GB. With 25% headroom request at least 120 GB under these assumptions.
4. Core-hours divided by 64 gives 5.75 hours, shorter than the staged estimate because the last production wave has idle cores. Check batch-system charging and measured job times before committing the full budget.

### 2. Triage the first results

1. The first endpoints differ by 0.0001 eV/atom = 0.1 meV/atom. Together with equivalent geometries and moments, this suggests duplication within the current resolution.
2. The modulated doubled-cell state is 3.7 meV/atom lower than the first, about seven times the illustrative sensitivity. Check normalization, equivalent reciprocal sampling, composition and pressure.
3. Represent the original phase in the same doubled cell as a control. Seed both signs of the modulation, relax permitted coordinates and record the final mode amplitude.
4. If the lower modulated state persists, bracket its enthalpy relative to the parent. If the doubled unmodulated reference accounts for the shift through sampling differences, fix the comparison before producing a pressure scan.

### 3. Write a stop-or-continue decision

1. One allocation is a coarser matched scan of both candidates for 112 core-hours, the 32-hour numerical check and the 40-hour alternative. Total 184 core-hours leaves 16 for a restart or short targeted point. Confirm the coarser scan actually fits this estimate.
2. Choose overlapping pressures around the hand estimate. Keep the magnetic alternative at a representative pressure and compare final moment patterns, enthalpy and volume on a common basis.
3. Before production, require that candidates remain distinct, that the sign or bracket is robust to the matched numerical test, and that the magnetic alternative does not change the scientific interpretation without being accounted for.
4. If magnetic ordering changes the ranking, spend the next allocation mapping that branch. If both structural seeds collapse to the same state after adequate symmetry checks, report the collapse and redirect the planned redundant scan.

# A Defensible First Pilot: Which Calculations Earn the Next Allocation — exercises

[Lecture transcript](lecture.md) · [Worked solutions](solutions.md)

### 1. Calculate the allocation

Two phases are each tested at five volumes. Each fixed-volume ion relaxation needs 1.5 hours on 16 cores. Two tighter checks each need 2 hours on 32 cores. Estimate total core-hours and wall time on 64 simultaneously available cores when production and validation run in separate stages. Each job writes 8 GB; allow 25% storage headroom.

### 2. Triage the first results

At one pressure two starting structures give final enthalpies −7.2101 and −7.2100 eV/atom. Both show the same positions after symmetry alignment within 0.002 Å, the same cell shape and equivalent local moments. An independent doubled-cell start ends at −7.2138 eV/atom with a new modulation. Numerical sensitivity is 0.5 meV/atom. Which runs earn more effort?

### 3. Write a stop-or-continue decision

You have a 200 core-hour pilot. Candidate scans would cost 160, a matched numerical check 32, and one magnetic alternative 40. The material is likely magnetic. Design a feasible first stage and decision rule; the full wish list does not fit.

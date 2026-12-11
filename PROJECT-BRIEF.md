# A one-page brief for a first DFT study

Use this worksheet at the reviews on days 7 and 14. Finish it on day 29 and use it as the basis for the day 30 defense. Keep the proposal to one page, with links to calculation inputs and raw outputs where needed.

| What to specify | Your entry |
|---|---|
| Scientific question | At which composition, temperature, pressure or imposed strain will you compare which candidate states? Which observable would distinguish your hypotheses? |
| Predicted scale | Give a sign, an interval with units and one back-of-the-envelope calculation. State its normalization, for example per formula unit. |
| Candidates and references | Record structural source, cell transformation, formula units, symmetry constraints, magnetic starts and any particle reservoirs. Explain one omitted candidate. |
| Minimal pilot | Identify the smallest set of calculations that can alter the decision. Name the physical output you will inspect first. |
| Settings and tests | Record software version, units, XC method, pseudopotential identifiers or checksums, basis cutoff, reciprocal-space spacing, occupations, relaxed degrees of freedom, and force/stress criteria. Test accuracy on the target difference or observable. |
| Uncertainty | Separate numerical drift, model sensitivity and omitted physics. Explain how each could affect the sign, size or location of the predicted effect. |
| Validation | Specify one independent observable and its experimental conditions. State the resolution needed and an outcome that would change your interpretation. |
| Resources and decision | Estimate jobs × time per job × cores per job. Add fallback branches, an intermediate review, a stopping rule and a location for raw outputs. |

## Worked example of three entries

Suppose candidate B costs 18 meV per formula unit at zero pressure and is smaller by 1.2 Å³ per formula unit. Define every difference as B minus A. Since 1 GPa·Å³ is about 6.24 meV, the low-pressure slope of the relative enthalpy is about −7.49 meV per formula unit per GPa. A roughly constant volume difference therefore places the static crossing near 2.4 GPa. This estimate calls for calculations on both sides of that pressure and additional pressure points if the volumes change substantially.

**Accuracy entry.** To distinguish two transition pressures separated by 0.5 GPa at that slope requires resolving about 3.7 meV per formula unit. Choose a tighter working target for observed numerical drift, such as 1 meV per formula unit, and report how the actual change in cutoff, sampling and relaxation affects the inferred pressure. A shift of 1 meV per formula unit translates locally to about 0.13 GPa. A separate exchange-correlation sensitivity of 5 meV per formula unit would move the estimate by about 0.67 GPa. Do not assign those two effects the same statistical interpretation.

**Pilot and decision entry.** Start with two phases, each at three appropriately bracketing volumes. Six constrained relaxations at a pilot estimate of 40 minutes on 24 cores each require 96 core-hours. With two simultaneous jobs, three waves take roughly two wall-clock hours before queuing and restart overhead. If one starting structure relaxes onto the other, inspect the structural identity and allowed symmetry breaking before fitting two curves. If separate branches survive and the estimated crossing is bracketed, refine the volume grid and compare both phases at matched pressure.

**Independent prediction entry.** A denser candidate stabilized by pressure should have a lower volume per formula unit at the predicted crossing. Convert the predicted relaxed structures to diffraction peak positions and identify a reflection that distinguishes the two candidates at the instrument's resolution. If the observed symmetry or the sign of the volume change disagrees at matched pressure and temperature, revisit the candidate set or the thermodynamic conditions. A peak shift alone may also be explained by elastic compression of one phase.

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

## First calculation in Quantum ESPRESSO

**Question for days 7–8.** How much does raising the plane-wave cutoff change the energy per atom of diamond silicon at a fixed geometry? This small job lets you test an installation, read an SCF output and decide whether another cutoff is worth running. It adapts the silicon cell and local-density pseudopotential from PW example 01. Here the k-point grid is specified automatically and the density cutoff is fixed explicitly. [Official silicon example, QE 7.4.1](https://github.com/QEF/q-e/blob/qe-7.4.1/PW/examples/example01/run_example#L71-L113) · [Official input reference](https://www.quantum-espresso.org/Doc/INPUT_PW.html)

**Prepare the directory.** Use a Linux or WSL Bash shell with Quantum ESPRESSO installed. Start in a fresh working directory where you can write files. The first command should print the path to the executable. On a cluster, load your site's Quantum ESPRESSO module first and run the calculations in an allocated job. The download is the norm-conserving Si potential with Perdew–Zunger LDA used in the example. [Official pseudopotential](https://pseudopotentials.quantum-espresso.org/upf_files/Si.pz-vbc.UPF)

```bash
command -v pw.x
mkdir -p pseudo scratch
curl -fL https://pseudopotentials.quantum-espresso.org/upf_files/Si.pz-vbc.UPF -o pseudo/Si.pz-vbc.UPF
sha256sum pseudo/Si.pz-vbc.UPF
```

Save the following text as `si.in`. The face-centered cubic lattice parameter is 10.20 bohr (about 5.40 Å). The positions are Cartesian components in units of this lattice parameter. The primitive cell contains two atoms and eight explicit valence electrons. Both cutoffs are in rydbergs (Ry). The final three ones request half-grid shifts on the 4 × 4 × 4 k mesh.

```text
&CONTROL
 calculation='scf', prefix='si', pseudo_dir='./pseudo', outdir='./scratch'
/
&SYSTEM
 ibrav=2, celldm(1)=10.20, nat=2, ntyp=1,
 ecutwfc=18, ecutrho=144, occupations='fixed'
/
&ELECTRONS
 conv_thr=1.0d-8, mixing_beta=0.7
/
ATOMIC_SPECIES
Si 28.086 Si.pz-vbc.UPF
ATOMIC_POSITIONS alat
Si 0.00 0.00 0.00
Si 0.25 0.25 0.25
K_POINTS automatic
4 4 4 1 1 1
```

**Run the cutoff test.** Paste this block into the same Bash shell. Each run writes its own input and output. The runs execute sequentially and start from scratch. Keep the geometry, pseudopotential, density cutoff, k mesh, occupations and electronic tolerance fixed throughout this comparison.

```bash
set -eu
export OMP_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1
for cut in 18 24 32; do
  sed "s/ecutwfc=18,/ecutwfc=$cut,/" si.in > "si-$cut.in"
  pw.x -in "si-$cut.in" > "si-$cut.out"
  grep -E 'convergence has been achieved|^!|JOB DONE' "si-$cut.out"
done
```

**Read your output.** In `si-18.out`, verify `number of atoms/cell` is 2 and `number of electrons` is 8. The line starting with `!` gives total energy in Ry **per cell**. Check both the electronic convergence message and `JOB DONE.` in each output. If the shell stops partway, inspect the last output before comparing energies. A missing UPF file usually means its name or relative directory differs from the input.

**Recorded run.** The following values were obtained for this guide with PWSCF 7.6, one process, and UPF SHA-256 `e8d933754cd51c6bb4b2a809151f89e0647e53d878bab88d26e1b5a5d68d5217`. Each job reached electronic convergence in six iterations. Save your own outputs and record their version, energies and hash separately.

| Wavefunction cutoff (Ry) | Total energy (Ry/cell) | Change from preceding cutoff (meV/atom) |
|---:|---:|---:|
| 18 | −15.84452679 | — |
| 24 | −15.85081782 | −42.80 |
| 32 | −15.85244517 | −11.07 |

For example, the last difference is −0.00162735 Ry/cell. Multiply by 13,605.69 meV/Ry and divide by two atoms to obtain −11.07 meV/atom. For an exercise target of 1 meV/atom, another cutoff check is needed. If extending beyond 36 Ry, raise the charge-density cutoff as needed for this norm-conserving potential and check its effect at an overlapping wavefunction cutoff. The table measures numerical sensitivity for one fixed silicon structure. A phase ranking requires a second candidate and a convergence test on their energy or enthalpy difference at matched conditions.

# DFT Research Foundations

A 30-day course for someone with university physics and mathematics who is preparing a first density functional theory research project. The main case follows two candidate crystal structures under pressure, from defining the thermodynamic question through predicting an experimental signature. Later lessons extend the design to finite temperature, kinetics and adsorption.

**Start here:** [Day 1 audio](https://raw.githubusercontent.com/SodiumMonoxide/dft-research-foundations/main/lessons/01/lecture.mp3) · [Transcript](lessons/01/lecture.md) · [Questions](lessons/01/exercises.md) · [Worked solutions](lessons/01/solutions.md)

**中文入口**　[30 天课程导航](COURSE.zh-CN.md) · [教材书目与逐课章节](READINGS.md) · [结课研究方案工作表](PROJECT-BRIEF.md)

[Run your first calculation](PROJECT-BRIEF.md#first-calculation-in-quantum-espresso) accompanies days 7–8. It includes a silicon input for Quantum ESPRESSO, three measured results and the steps to convert changes in cell energy to meV per atom.

Each day includes a full English lecture, a spoken-word transcript, three original problems and a separate answer key. Work through the estimate, data interpretation and project-design decision on paper before opening the solutions. Allow around 90 minutes for listening, reading, practice and work on your own material. The 30 MP3s total **7 h 33 min 16 s**. Lessons range from **14:36 to 15:35**.

[Download the full course ZIP](https://github.com/SodiumMonoxide/dft-research-foundations/archive/refs/heads/main.zip). Unzip it and open `course.m3u8` in a playlist-capable audio player for offline listening. The transcripts, questions, worked solutions and reading guide can be opened directly from the extracted folders.

**Units in the recordings.** “Millielectronvolt” is abbreviated meV. One meV is 0.001 eV, so 5 meV per atom is 0.005 eV per atom. For the pressure estimates, 1 GPa × 1 Å³ is about 6.24 meV. Keep the same per-atom or per-formula-unit normalization for both terms in an enthalpy comparison.


## Week 1 · Turn a materials question into a testable study

| Day | Lecture transcript | MP3 | Practice |
|---:|---|---|---|
| 01 | [Comparing Enthalpies from Density Functional Calculations](lessons/01/lecture.md) | [Listen · 15:18](https://raw.githubusercontent.com/SodiumMonoxide/dft-research-foundations/main/lessons/01/lecture.mp3) | [Questions](lessons/01/exercises.md) · [Worked solutions](lessons/01/solutions.md) |
| 02 | [Reference States, Formula Units, and Atom Counts](lessons/02/lecture.md) | [Listen · 15:26](https://raw.githubusercontent.com/SodiumMonoxide/dft-research-foundations/main/lessons/02/lecture.mp3) | [Questions](lessons/02/exercises.md) · [Worked solutions](lessons/02/solutions.md) |
| 03 | [Magnetic Order and Cell Choice in Density Functional Calculations](lessons/03/lecture.md) | [Listen · 15:19](https://raw.githubusercontent.com/SodiumMonoxide/dft-research-foundations/main/lessons/03/lecture.mp3) | [Questions](lessons/03/exercises.md) · [Worked solutions](lessons/03/solutions.md) |
| 04 | [Designing Accuracy Backward from the Scientific Claim](lessons/04/lecture.md) | [Listen · 15:35](https://raw.githubusercontent.com/SodiumMonoxide/dft-research-foundations/main/lessons/04/lecture.mp3) | [Questions](lessons/04/exercises.md) · [Worked solutions](lessons/04/solutions.md) |
| 05 | [Choosing an Exchange-Correlation Approximation and a Benchmark That Tests Your Claim](lessons/05/lecture.md) | [Listen · 15:30](https://raw.githubusercontent.com/SodiumMonoxide/dft-research-foundations/main/lessons/05/lecture.mp3) | [Questions](lessons/05/exercises.md) · [Worked solutions](lessons/05/solutions.md) |
| 06 | [Pressure as a Prediction You Can Lose](lessons/06/lecture.md) | [Listen · 15:14](https://raw.githubusercontent.com/SodiumMonoxide/dft-research-foundations/main/lessons/06/lecture.mp3) | [Questions](lessons/06/exercises.md) · [Worked solutions](lessons/06/solutions.md) |
| 07 | [A Defensible First Pilot: Which Calculations Earn the Next Allocation](lessons/07/lecture.md) | [Listen · 15:17](https://raw.githubusercontent.com/SodiumMonoxide/dft-research-foundations/main/lessons/07/lecture.mp3) | [Questions](lessons/07/exercises.md) · [Worked solutions](lessons/07/solutions.md) |

## Week 2 · Resolve the effect you intend to measure

| Day | Lecture transcript | MP3 | Practice |
|---:|---|---|---|
| 08 | [Choosing a Pseudopotential and Plane-Wave Cutoff for Phase Energies and Pressures](lessons/08/lecture.md) | [Listen · 15:29](https://raw.githubusercontent.com/SodiumMonoxide/dft-research-foundations/main/lessons/08/lecture.mp3) | [Questions](lessons/08/exercises.md) · [Worked solutions](lessons/08/solutions.md) |
| 09 | [Designing Comparable k-Point Sampling for Candidate Cells](lessons/09/lecture.md) | [Listen · 15:23](https://raw.githubusercontent.com/SodiumMonoxide/dft-research-foundations/main/lessons/09/lecture.mp3) | [Questions](lessons/09/exercises.md) · [Worked solutions](lessons/09/solutions.md) |
| 10 | [Metallic occupations and the meaning of smearing](lessons/10/lecture.md) | [Listen · 15:33](https://raw.githubusercontent.com/SodiumMonoxide/dft-research-foundations/main/lessons/10/lecture.mp3) | [Questions](lessons/10/exercises.md) · [Worked solutions](lessons/10/solutions.md) |
| 11 | [When an electronic calculation has finished and a structure has not](lessons/11/lecture.md) | [Listen · 15:12](https://raw.githubusercontent.com/SodiumMonoxide/dft-research-foundations/main/lessons/11/lecture.mp3) | [Questions](lessons/11/exercises.md) · [Worked solutions](lessons/11/solutions.md) |
| 12 | [Several converged structures from the same starting material](lessons/12/lecture.md) | [Listen · 15:17](https://raw.githubusercontent.com/SodiumMonoxide/dft-research-foundations/main/lessons/12/lecture.mp3) | [Questions](lessons/12/exercises.md) · [Worked solutions](lessons/12/solutions.md) |
| 13 | [Extracting pressure from a volume scan](lessons/13/lecture.md) | [Listen · 15:01](https://raw.githubusercontent.com/SodiumMonoxide/dft-research-foundations/main/lessons/13/lecture.mp3) | [Questions](lessons/13/exercises.md) · [Worked solutions](lessons/13/solutions.md) |
| 14 | [Reviewing numerical evidence before trusting a phase ranking](lessons/14/lecture.md) | [Listen · 15:17](https://raw.githubusercontent.com/SodiumMonoxide/dft-research-foundations/main/lessons/14/lecture.mp3) | [Questions](lessons/14/exercises.md) · [Worked solutions](lessons/14/solutions.md) |

## Week 3 · Connect numerical outputs to physical evidence

| Day | Lecture transcript | MP3 | Practice |
|---:|---|---|---|
| 15 | [Finding a phase boundary at matched external pressure](lessons/15/lecture.md) | [Listen · 15:11](https://raw.githubusercontent.com/SodiumMonoxide/dft-research-foundations/main/lessons/15/lecture.mp3) | [Questions](lessons/15/exercises.md) · [Worked solutions](lessons/15/solutions.md) |
| 16 | [What the bulk modulus measures](lessons/16/lecture.md) | [Listen · 15:25](https://raw.githubusercontent.com/SodiumMonoxide/dft-research-foundations/main/lessons/16/lecture.mp3) | [Questions](lessons/16/exercises.md) · [Worked solutions](lessons/16/solutions.md) |
| 17 | [Reading a band plot and a density of states together](lessons/17/lecture.md) | [Listen · 14:54](https://raw.githubusercontent.com/SodiumMonoxide/dft-research-foundations/main/lessons/17/lecture.mp3) | [Questions](lessons/17/exercises.md) · [Worked solutions](lessons/17/solutions.md) |
| 18 | [From projected states to a testable bonding argument](lessons/18/lecture.md) | [Listen · 15:16](https://raw.githubusercontent.com/SodiumMonoxide/dft-research-foundations/main/lessons/18/lecture.mp3) | [Questions](lessons/18/exercises.md) · [Worked solutions](lessons/18/solutions.md) |
| 19 | [Local magnetic moments and the cell magnetization](lessons/19/lecture.md) | [Listen · 15:07](https://raw.githubusercontent.com/SodiumMonoxide/dft-research-foundations/main/lessons/19/lecture.mp3) | [Questions](lessons/19/exercises.md) · [Worked solutions](lessons/19/solutions.md) |
| 20 | [Testing crystal stability with the right phonon mode](lessons/20/lecture.md) | [Listen · 15:35](https://raw.githubusercontent.com/SodiumMonoxide/dft-research-foundations/main/lessons/20/lecture.mp3) | [Questions](lessons/20/exercises.md) · [Worked solutions](lessons/20/solutions.md) |
| 21 | [What pays for a pressure-driven phase change?](lessons/21/lecture.md) | [Listen · 14:44](https://raw.githubusercontent.com/SodiumMonoxide/dft-research-foundations/main/lessons/21/lecture.mp3) | [Questions](lessons/21/exercises.md) · [Worked solutions](lessons/21/solutions.md) |

## Week 4 · Test the conclusion and transfer the method

| Day | Lecture transcript | MP3 | Practice |
|---:|---|---|---|
| 22 | [What changes when the crystal warms up?](lessons/22/lecture.md) | [Listen · 14:38](https://raw.githubusercontent.com/SodiumMonoxide/dft-research-foundations/main/lessons/22/lecture.mp3) | [Questions](lessons/22/exercises.md) · [Worked solutions](lessons/22/solutions.md) |
| 23 | [A stable product and a slow transformation](lessons/23/lecture.md) | [Listen · 14:36](https://raw.githubusercontent.com/SodiumMonoxide/dft-research-foundations/main/lessons/23/lecture.mp3) | [Questions](lessons/23/exercises.md) · [Worked solutions](lessons/23/solutions.md) |
| 24 | [Choosing an experiment that can identify a crystal structure](lessons/24/lecture.md) | [Listen · 14:43](https://raw.githubusercontent.com/SodiumMonoxide/dft-research-foundations/main/lessons/24/lecture.mp3) | [Questions](lessons/24/exercises.md) · [Worked solutions](lessons/24/solutions.md) |
| 25 | [Transferring a bulk comparison to adsorption](lessons/25/lecture.md) | [Listen · 14:43](https://raw.githubusercontent.com/SodiumMonoxide/dft-research-foundations/main/lessons/25/lecture.mp3) | [Questions](lessons/25/exercises.md) · [Worked solutions](lessons/25/solutions.md) |
| 26 | [When two functionals disagree](lessons/26/lecture.md) | [Listen · 14:42](https://raw.githubusercontent.com/SodiumMonoxide/dft-research-foundations/main/lessons/26/lecture.mp3) | [Questions](lessons/26/exercises.md) · [Worked solutions](lessons/26/solutions.md) |
| 27 | [Turning an energy uncertainty into a pressure interval](lessons/27/lecture.md) | [Listen · 14:43](https://raw.githubusercontent.com/SodiumMonoxide/dft-research-foundations/main/lessons/27/lecture.mp3) | [Questions](lessons/27/exercises.md) · [Worked solutions](lessons/27/solutions.md) |
| 28 | [How to spend the next allocation of computing time](lessons/28/lecture.md) | [Listen · 14:38](https://raw.githubusercontent.com/SodiumMonoxide/dft-research-foundations/main/lessons/28/lecture.mp3) | [Questions](lessons/28/exercises.md) · [Worked solutions](lessons/28/solutions.md) |

## Capstone · Propose and defend a first research project

| Day | Lecture transcript | MP3 | Practice |
|---:|---|---|---|
| 29 | [Writing a one-page DFT research proposal](lessons/29/lecture.md) | [Listen · 14:42](https://raw.githubusercontent.com/SodiumMonoxide/dft-research-foundations/main/lessons/29/lecture.mp3) | [Questions](lessons/29/exercises.md) · [Worked solutions](lessons/29/solutions.md) |
| 30 | [Defending the result and naming the test that could overturn it](lessons/30/lecture.md) | [Listen · 14:49](https://raw.githubusercontent.com/SodiumMonoxide/dft-research-foundations/main/lessons/30/lecture.mp3) | [Questions](lessons/30/exercises.md) · [Worked solutions](lessons/30/solutions.md) |

## Reading and production notes

[Reading guide](READINGS.md) lists the book editions and chapter references used in the syllabus. The lecture scripts, numerical case studies, problems and worked answers are original instructional material. Illustrative numbers describe teaching examples unless an exercise explicitly identifies a physical constant. Course A assumes basic university physics and builds toward an independent research proposal. [Course B](https://github.com/SodiumMonoxide/dft-physics-mechanisms) is intended for researchers already using DFT who want to distinguish physical mechanisms.

The materials were prepared with AI assistance, including DeepSeek Flash for selected draft passages, and reviewed for physical assumptions, numerical consistency and units. Narration was synthesized locally from the accompanying English scripts using [Piper's US English LJ Speech voice](https://huggingface.co/rhasspy/piper-voices/blob/main/en/en_US/ljspeech/medium/MODEL_CARD) with [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx).

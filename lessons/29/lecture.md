# Writing a one-page DFT research proposal

Set a blank sheet of paper beside your terminal. Someone else will use this page to decide whether to fund your project and, later, whether the calculation actually answered the question. The proposal has room for a precise claim, a minimal test, a resource estimate and one independent validation. Keeping it to a page forces you to expose missing choices. Today we will build one for a pressure driven structure competition, then check whether the design survives a change of material or uncertainty budget.

Start with a question whose answer can change an action. For example: between two specified polymorphs of a stoichiometric compound, does compression below five gigapascals reverse the low temperature enthalpy ordering? A positive result could justify searching for a distinct high pressure diffraction peak. The statement includes the candidate set, composition, pressure range, thermodynamic quantity and an experimental consequence. Replace the compound name and structures with your actual system before treating it as a research proposal. If an unexamined structure or decomposition reaction is plausible, specify how it enters the scope or the limitations.

Next give a pencil estimate. Suppose beta is higher than alpha by eighteen millielectronvolts per atom at ambient conditions and smaller by one cubic angstrom per atom. Convert the volume to a slope of about minus six and a quarter millielectronvolts per atom per gigapascal. Assuming this does not change rapidly, the crossing is near three gigapascals. This determines where the first pressure points should go. It also tells an evaluator why the proposed pressure range is useful. Replace a vague promise to explore high pressure with a range that brackets a prediction or tests the absence of a crossing.

State the minimum calculations in the order they will influence decisions. Begin with structural identification and an ambient relaxation from more than one plausible starting condition if symmetry or spin could matter. Check both candidates under equivalent physical constraints. Test the numerical settings against their relative energy and relevant stress. Then evaluate relaxed branches at pressures spanning the provisional crossing. Inspect structural and electronic continuity at every point. A list of jobs without branch conditions encourages continuing the same workflow after a key assumption has failed.

One useful control targets a competing explanation. If pressure work could favor beta because its equilibrium volume is smaller, compare the enthalpy difference with its internal energy and pressure volume terms. If someone additionally proposes that a specific orbital rearrangement drives the stability, add a geometry constrained comparison near a common volume or a frozen distortion at fixed spin. The two tests serve separate purposes. The first establishes the thermodynamic balance. The second interrogates a microscopic hypothesis. Choose one primary test and one control that you have the time and expertise to interpret.

Define accuracy in the units of the final decision. If an experiment can distinguish pressure differences of one gigapascal and the phase volumes differ by one cubic angstrom per atom, your energy signal for that pressure resolution is about six millielectronvolts per atom. Ask for numerical changes materially smaller than that scale on representative cases. Allocate room for structural, functional and temperature effects separately. A small iterative electronic energy threshold is useful, yet it cannot certify that the difference is accurate to the experiment's needs. Tie the tolerance to an observed result across an explicit refinement.

A reproducible proposal names which electronic structure code and version will be used, the exchange correlation approximation, pseudopotential names and versions or hashes, the valence configurations, basis cutoff, reciprocal sampling and mesh offsets, occupation treatment, spin and spin orbit choices when relevant, and the structural relaxation conditions. Record units, normalization and sign conventions in the analysis recipe. Include provenance for the initial structures and enough information to reconstruct them. Where a value depends on a pilot, specify how the pilot will set it. A proposal can be reproducible before every number is chosen if the decision procedure is unambiguous.

Distinguish two kinds of reproducibility. A colleague should be able to recover your numeric result from the archived inputs and processing workflow. A different code and plausible electronic model may then test the physical robustness of the inference. Exact byte agreement across hardware need not be expected. Preserving final geometry, forces, stresses, occupations and spin state lets someone decide whether a different energy came from a different physical branch or from ordinary numerical variation. A table of polished final numbers without source units and structure identifiers is hard to audit.

The resource section needs only the few numbers that matter. Quote a measured cost for a representative run, distinguish geometry relaxations from single points, count both members of a phase comparison, and add a justified reserve for failed or ambiguous branches. Identify a minimum subset that fits the allocation. An ambitious extension can be explicitly conditional on first resolving the baseline. This gives a reviewer a concrete reason to approve a small initial allocation even when a full finite temperature project would be much more expensive.

Finish with validation and stopping. Choose a feature predicted to differ between candidates within a known pressure and temperature range. Give the approximate resolution needed. Then specify a negative outcome that genuinely changes your planned conclusion. A missing reflection below the instrument's sensitivity is not such an outcome. A calculated candidate that loses its defining distortion on every unconstrained relaxation is informative. A persistent disagreement between credible functionals after numerical checks may justify reporting model dependence and redirecting funds toward an independent benchmark. These decisions belong on the page before the preferred answer is known.

Include a tiny data dictionary in the associated project folder. For example, distinguish final calculated pressure from requested pressure, volume per simulation cell from volume per atom, and static electronic energy from a reported smearing dependent free energy. Assign one short label to each structural branch and connect it to a specific saved geometry. This bookkeeping makes a scientific difference: interchanging requested and final pressure or mixing two volume normalizations can change the predicted crossing. A reproducibility check can be as simple as asking a colleague to rebuild one row of the final table from an archived output file without consulting your memory.

Matching precision to the proposed claim.

A project seeks to distinguish a half gigapascal shift in a static crossing. Near that crossing the two volumes differ by zero point six cubic angstrom per atom. Estimate the corresponding energy scale and choose a meaningful pilot criterion.

Multiply one half by zero point six and by six point two four. The result is about one point nine millielectronvolts per atom. A perturbation of that size in the relative energy can move the crossing by the whole desired half gigapascal. Check that the volume difference is a per atom value for both structures.

A practical numerical pilot could aim for changes around half a millielectronvolt per atom under separate refinements of the most important settings and an additional combined refinement. This tighter number is a proposed project budget rather than a universal recommended convergence tolerance.

Use two phase differences near the crossing and at a condition where the electronic structure is less favorable for integration. Confirm that refining the numerical settings does not switch the magnetic or structural branch. Otherwise you are comparing different states as well as different numerical accuracy.

Report separately a plausible functional or thermal shift. For example a four millielectronvolt model variation corresponds to just over one gigapascal at this slope, even if numerical refinement changes the result by only half a millielectronvolt. Qualify the scientific claim accordingly.

Checking the proposed work fits the budget.

A proposal requests two phases at five pressures. Each relaxation takes fifty core hours. Four matched single points for convergence cost twenty five core hours each. Two confirmation jobs each cost fifty. The allocation is eight hundred core hours. Does the baseline fit, and is a full two hundred core hour extension available?

The pressure grid has ten relaxations. At fifty core hours each, the base grid costs five hundred. Four convergence single points add one hundred, and two confirmation jobs add another hundred. The total scheduled work is seven hundred core hours.

Subtracting seven hundred from eight hundred leaves a hundred core hours. An additional two hundred would exceed the allocation by a hundred before any unplanned failure. State that it is a conditional extension requiring more allocation or a reduction in another explicitly identified component.

If the initial relaxations reveal the same structure for both starting models, pause the remaining paired grid. Spend a small fraction of the reserve checking whether symmetry constraints masked a distinct candidate. Updating the project after this result may save several uninformative grid points.

As a final check, verify that the twenty five core hour pilot cost applies to the difficult pressure and spin conditions. A slower metallic branch can change the resource estimate significantly. Quote a range for uncertain costs and record actual consumption after each stage.

Proposing an independent structural check.

The project's main figure predicts a two percent decrease in one plane spacing and a new weak reflection. Pressure cell backgrounds make relative integrated intensities below three tenths of one percent difficult to detect. The predicted new reflection is only one tenth of one percent of the strongest peak. Design a credible validation paragraph.

Translate the spacing change into a measurable reciprocal shift. A two percent reduction in spacing gives roughly a two percent increase in scattering vector. At two inverse angstroms this is about zero point zero four inverse angstroms. Ask whether measured width and calibration permit that comparison.

The predicted weak reflection lies below the stated background floor. Its absence alone would be uninformative. Search the calculated structure factors for another diagnostic peak or a vibrational selection rule with adequate intensity. State which measured regions are masked by the pressure cell.

Match temperatures, pressure uncertainties and sample conditions. Use strong parent reflections to constrain overall lattice scale. Reserve the diagnostic feature for validation rather than fitting all structural variables until it is reproduced.

Write an outcome that changes the project. For example, if pressure calibrated peak shifts and splitting disagree with both candidate structures well beyond their predicted and measured uncertainties, expand the structural candidate set. Preserve a copy of the original predictions and conditions so the test remains auditable.

Read your proposal aloud once. Every requested calculation should connect either to the primary prediction, to an alternative explanation, or to the accuracy of a decisive comparison. Delete detail that leaves those decisions unaffected, and move necessary implementation details into an accompanying reproducibility record. The page is ready when another researcher can say what will be calculated first, what signal is expected, and what evidence could send the project in a different direction.

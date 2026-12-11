# When two functionals disagree

You calculate a phase difference with one exchange correlation functional and find a small preference for alpha. A colleague uses a second functional and obtains a small preference for beta. Which result should go into the abstract? Before taking an average, ask exactly which ingredients changed. A functional affects the energy at a fixed set of nuclear coordinates. It also changes the forces and stresses that determine relaxed coordinates, local moments and equilibrium volume. A comparison of two independently optimized outcomes includes both routes. The aim today is to design a cross calculation that reveals where the difference enters.

A density functional approximation supplies a prescription for part of the energy of the interacting electrons. Different approximations respond differently to density gradients, localization, bonding and spin polarization. A selected approximation may favor a larger lattice volume, a different magnetic solution, or a different amount of electronic charge transfer. A switch of code, pseudopotential library or valence configuration can alter more than the approximation you meant to test. Record these choices before interpreting a difference as sensitivity to one theoretical assumption.

Begin with two clean candidate structures at one external condition. Let the names alpha and beta refer to their physical structures. Use names one and two for the functionals. Optimize alpha and beta with functional one, then optimize each with functional two. Verify that alpha remains alpha and beta remains beta. Two very different solutions falling into the same relaxed structure is a result about candidate identity, not a comparison of two distinct polymorphs. Also track local moments: a change from high spin to low spin changes the electronic state associated with a coordinate set.

Build a small table. Each entry should be a phase difference, beta minus alpha, calculated with a single functional at a pair of specified geometries. The columns can indicate which functional supplied the geometries. The rows indicate which functional supplies the energies. The diagonal entries reproduce the independently optimized results. Each off diagonal entry requires two single point calculations, one for each phase at the geometry supplied by the other functional. Self consistency of the electrons is normally retained so the method can find its electronic response at those fixed nuclear positions.

At nonzero pressure make the thermodynamic comparison explicit. For the geometry from one functional, evaluate the other functional's energy at the same geometry and add the common applied pressure times that geometry's volume. A fixed geometry evaluated with the other functional may carry residual stress. Such an off diagonal value is a diagnostic constrained enthalpy, rather than the fully relaxed equilibrium enthalpy of that method. The diagonal values at common pressure are the ones you use for equilibrium predictions within each model. At zero applied pressure the distinction simplifies to total energy at fixed coordinates versus relaxed energy.

How do you read the table? Moving vertically in a fixed column changes the functional at fixed geometry. Moving horizontally along a fixed row changes the geometry at a fixed functional. You can go from the first diagonal corner to the second by changing the functional first or the geometry first. Add the two steps along either route. Both sums must reproduce the diagonal difference. If the assigned shares depend on the route, that dependence measures interaction between the two changes on this grid. It is a warning against treating those shares as unique microscopic energies.

Suppose a single point with the second functional on the first pair of geometries already reverses the sign of the phase difference. That shows a change of functional can reverse the ordering at the tested fixed coordinates. It does not tell you which of its ingredients caused the change: the exchange approximation, correlation, localization treatment, density response, or a switched spin solution. Check charge and spin densities and use a physically motivated control to sharpen the hypothesis. Conversely, if the change at fixed geometry is small but the change upon relaxation is large, examine the distortion, lattice shape and volume to find the sensitive structural degree of freedom.

Individual energies offer a useful internal check in addition to the phase differences. At zero pressure, ideal unconstrained relaxation of a given candidate with a given functional should not leave it higher than an accessible frozen geometry in the same branch. At fixed external pressure the analogous statement applies to enthalpy. If a crossed geometry lies below the purported optimized one, use it as a new starting point. Check force and stress convergence and whether restrictions have changed. The phase difference itself need not decrease under relaxation, since both phase energies are allowed to decrease by different amounts.

Selecting between two models takes evidence independent of the desired phase order. For example, if their suggestions differ because one drastically overexpands a weakly bonded layer, compare predicted layer spacing and compression with a measurement at matched temperature and pressure. If they differ in spin state, compare local structural distortions and magnetic response, taking account of what the experiment measures. A calculation may fit a lattice parameter through cancellation and still miss a phase difference. Use a benchmark with a plausible connection to the model deficiency and reserve a separate observable for validation.

There is a common trap in choosing a correction parameter after looking at the answer. If you vary a local interaction parameter until the desired phase becomes stable and then cite agreement with that phase as validation, the test is circular. State how the parameter was obtained, identify the range considered physically plausible and show how the target observable varies over that range. Especially for small energy differences, reporting sensitivity can be more informative than choosing the one setting that agrees with expectation. Another group can then see which independent measurement would convert your conditional prediction into a stronger conclusion.

In a spreadsheet of results, store one value per phase, per geometry source, per energy evaluation method. Derive the phase difference by formula. Retaining the individual entries lets you locate which phase changed and whether its own relaxation gained energy. If you keep only the preferred phase label, every zero crossing looks equally decisive and the magnitude of the modeling discrepancy disappears from view.

Following one route through the table.

Energy differences in millielectronvolts per atom are as follows. With functional one, using geometries one and two gives minus eight and minus five. With functional two, the same geometries give plus four and plus seven. Estimate the functional and geometry contributions along both routes.

Keep the meaning of the sign fixed: a positive beta minus alpha difference favors alpha. The first diagonal value of minus eight favors beta and the second value of plus seven favors alpha. The full difference between the two predictions is positive fifteen millielectronvolts per atom.

Change functional at the first geometry. The difference goes from minus eight to plus four, a change of positive twelve. Then switch geometry at fixed functional two, moving from plus four to plus seven, a change of positive three. These steps sum to positive fifteen.

Reverse the route. Changing geometry with functional one shifts minus eight to minus five, or positive three. Changing functional on the second geometries shifts minus five to plus seven, or positive twelve. The equality of both geometry increments gives a zero interaction contrast for this particular table.

At both fixed geometries the functional change reverses the ordering. That makes the choice of energy model central in this controlled comparison. It does not establish that functional two is physically more accurate. To answer that question, examine a property that can independently constrain the electronic description.

Recognizing a coupled effect.

A second material gives phase differences of negative ten and negative four in the first functional row and negative six and positive five in the second, all in millielectronvolts per atom. Use the same order of geometry columns. Can either change alone at the original corner explain the reversal?

Starting at negative ten, switch the functional while holding geometry fixed. You reach negative six. Switching geometry alone while keeping the first functional takes you to negative four. Both individual moves reduce the original preference, and neither crosses zero at that starting corner.

Compute the functional effect at the second geometry: positive five minus negative four is positive nine. At the first geometry it was positive four. Their difference is positive five millielectronvolts per atom. Equivalently the geometry effect increases from six to eleven when you change functional.

The full diagonal shift is fifteen. One route assigns four to functional and eleven to geometry, while the other assigns six to geometry and nine to functional. The route dependence is the same five unit coupling. Quoting a unique percentage due to relaxation would hide this material sensitivity.

Inspect which particular coordinates differ. A further fixed volume relaxation with internal coordinates free, or a constrained distortion scan at common volume, can distinguish a volume mediated change from sensitivity to bond angles. Pick the calculation on which the two physical explanations make different predictions.

Choosing a benchmark and a stopping rule.

Two methods predict opposite orders with differences of six and eight millielectronvolts per atom. One gives a four percent larger layer spacing than the other and a much smaller bulk modulus. Measurements report ambient lattice parameters and a low pressure compression curve. Design an independent test.

Match the structures, composition, external stress and temperature as closely as possible. Compare the predicted spacing and the pressure derivative of volume with the data. Estimate how much thermal expansion or an uncertain sample composition could shift the benchmark before labeling the deviation significant.

Perform the crossed energy comparison. If the relative energies remain strongly model dependent at matched geometry, a better lattice parameter alone provides limited evidence about the phase ordering. If the difference is mainly mediated through the layer spacing, the measured compression curve directly tests the implicated structural response.

Specify a stopping rule. For instance, if both methods match the measured compression within uncertainty but retain opposite phase preferences, report a model dependent ordering and prioritize a different observable that is sensitive to the electronic mechanism. A denser numerical grid will not select the correct approximation under those circumstances.

Preserve both methods' raw inputs, structural labels and magnetic solutions. Independent replication should recover all four phase differences before using their pattern to decide which more expensive model, if any, is worth running.

Take away a concrete habit. Whenever you write that two functionals disagree, add the phrase at fixed geometry, after relaxation, or both. Then state whether they occupy the same spin and structural branch. With those qualifiers a broad discrepancy becomes a small set of testable claims. You have gained a route to the next calculation and a defensible account of uncertainty, even before deciding which method best describes the material.

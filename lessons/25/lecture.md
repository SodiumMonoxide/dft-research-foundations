# Transferring a bulk comparison to adsorption

Imagine a group that has become comfortable comparing two phases of a pure metal. The next proposal asks which surface site binds a molecule most strongly. At first the question seems familiar. Build the two structures, relax them, and subtract the energies. For an equal number of molecules on the same clean facet at the same coverage, that difference can indeed compare two arrangements. To give an absolute adsorption energy, compare different coverages, or predict the occupied site in contact with a gas, you need a more carefully defined thermodynamic cycle.

An adsorbate is an atom or molecule bound to a surface. The surface material is the substrate. In a periodic calculation a slab contains several layers of the substrate separated from repeated images by vacuum. The periodicity within the surface plane sets the area per repeat unit. Adding one molecule to this model adds a periodic lattice of molecules. Changing the lateral cell area while keeping one adsorbate therefore changes its surface concentration and its interaction with periodic images. Your energy can represent an isolated adsorption event only if these interactions are small on the scale you need.

Start with an explicit reaction. A clean slab plus a gas molecule becomes a slab with one adsorbed molecule. With a convention that negative means adsorption is energetically favorable, subtract the clean slab energy and the energy of the isolated molecule from the combined energy. For several molecules subtract their number times the chosen reference energy, then divide by the number only if you want an average per molecule. Write the equation with a pencil before submitting jobs. A dissociated molecule may produce two adsorbed atoms while consuming one gas molecule. Confusing the number of adsorbed particles with the number of reference molecules introduces a factor of two.

The gas reference deserves the same care as the slab. Use a physically appropriate molecular charge and spin, a box large enough to isolate it and electronic settings compatible with the slab calculation. An inappropriate spin state can shift the molecular reference by a chemically significant amount while both surface structures look fully converged. For an atom referenced to half a diatomic molecule, include the factor one half. If you use an isolated atom as a different chemical reservoir, report that choice. A laboratory measurement using molecular gas then needs an additional thermodynamic step involving dissociation.

Compare two sites on a fixed slab. If the facet, cell area, substrate atom count, number of adsorbates, magnetic treatments, and gas reference are the same, the gas and clean slab terms cancel in the difference. The difference can then be measured directly from the two combined total energies. Two independent site relaxations may end at the same position. Check the nearest neighbors, adsorption height, final molecular orientation and substrate reconstruction to see which site you actually calculated. Labeling a file as the hollow site does not guarantee the molecule stayed there.

An adsorption energy generally contains the cost of deforming the substrate and the molecule as well as their interaction. You can design a diagnostic cycle by taking the fragments out of the optimized complex while preserving their coordinates. Compute each distorted fragment in the same numerical settings, then compare it with its own relaxed reference. The interaction evaluated at the bound geometry plus the two deformation terms recovers the chosen total adsorption energy, assuming consistent energies and definitions. A more negative interaction alone does not guarantee a better site if it requires a much larger deformation. This is the surface analogue of separating terms in a phase enthalpy.

Coverage is a physical variable as well as a computational choice. Suppose one molecule is present per four equivalent surface sites. Calling this a quarter monolayer requires defining one monolayer as one molecule per such site. A different literature convention can use one atom per surface metal atom or the saturated experimental layer. For a two sided slab with one molecule on each side, calculate the coverage on each surface independently. If you divide by the total number of adsorption sites on both faces while only one face is occupied, the apparent coverage on the active face will be off by two. Record number, area, active faces, and reference site density to remove the ambiguity.

There is also a difference between an average adsorption energy and a differential one. The average at high coverage answers how favorable it was to bring all molecules from the reference reservoir to the surface. The cost of adding the last molecule is a difference between two coverages at consistent cell size and reference. If adsorbates repel, the first few molecules may bind strongly while the last one binds weakly. Possible ordering patterns at the same coverage can also differ substantially. A comparison based on one arbitrary arrangement is a statement about that arrangement, not a search over all surface phases.

At finite temperature the gas is a reservoir with a chemical potential that depends on pressure and temperature. For a surface in equilibrium with that reservoir, subtract the number of molecules times their chemical potential from the appropriate surface free energy and compare candidates per area. Vibrations, configurational entropy and competing surface stoichiometries can contribute. This extension explains why a simple zero temperature binding energy is a useful first observable without being a complete prediction of coverage. A separate diffusion barrier may control whether the sites are sampled on the timescale of a measurement.

A related design choice concerns slab symmetry. Adsorbing on one face can introduce a dipole across the repeated slab. Compare vacuum thickness and, when applicable, an appropriate dipole correction on the same physical arrangement. Adsorbing on both faces may remove the net dipole for a symmetric arrangement, but the two perturbed faces can interact through a thin slab. Record which construction was used when comparing to another person's surface energy.

Putting the molecule back into the energy balance.

A relaxed clean slab has energy minus one hundred electronvolts, an isolated molecule has energy minus ten, and the slab with two intact molecules has energy minus one hundred twenty one point four. Find the average adsorption energy. Another arrangement at the same coverage has combined energy minus one hundred twenty one point zero. Compare the arrangements.

Write the reaction for the actual cell. Two gas molecules plus one clean slab have reference energy minus one hundred twenty electronvolts. Subtract that reference from the combined energy of minus one hundred twenty one point four. The association releases one point four electronvolts per cell in the stated electronic energy convention.

Divide by two to obtain minus zero point seven electronvolts per molecule. The other arrangement gives minus one point zero electronvolt per cell, or minus zero point five per molecule. Both associations have negative energies, and the first arrangement is lower by zero point two electronvolts per molecule.

Check the direct subtraction of the two combined energies. It gives minus zero point four electronvolts per cell. The clean surface and molecular energies cancel exactly in this equal composition comparison. Dividing by two reproduces the site ranking without a separate molecular energy call.

If these are two different molecular orientations in the same nominal site, the result actually ranks orientations. Inspect the relaxed structures before writing a claim about site preference. A finite temperature experiment may populate both orientations with weights determined by free energy and degeneracy.

A second molecule on a crowded surface.

On one active face, a common cell contains four equivalent adsorption sites. Refer each molecule to the same gas state. The total adsorption energy for one molecule is minus zero point eight electronvolts. For two it is minus one point two electronvolts. Estimate both coverages, the average binding for the two molecule arrangement and the differential binding of the second molecule.

One molecule on four sites gives a quarter of the defined monolayer. Two molecules give a half monolayer on that face. The vacuum face on the other side does not enter that coverage. State the surface geometry and the convention when reporting these fractions.

Divide minus one point two by two. The average adsorption energy at the higher coverage is minus zero point six electronvolts per molecule. Relative to the low coverage average, binding has become less favorable by zero point two electronvolts per molecule.

The differential energy for adding the second molecule equals minus one point two minus negative zero point eight. It is minus zero point four electronvolts per added molecule. The sum of the first and second differential energies must recover minus one point two, which is a useful check on signs.

Weaker differential binding is compatible with repulsion, but it may instead result from a new site, a different orientation, or a reconstructed substrate. At fixed coverage change the separation of two adsorbates where possible, and compare relaxed structures and energies to distinguish these explanations.

Testing whether a site ranking transfers to dilute coverage.

At a quarter monolayer a hollow configuration is lower than a bridge configuration by eighty millielectronvolts per molecule. You have budget for six new slab calculations. Design a focused test of lateral interactions and surface relaxation before claiming the same preference at low coverage.

Use two enlarged lateral cells with one adsorbate each. For both hollow and bridge starting geometries, perform matched relaxations at each size. Four jobs then probe whether the site difference moves monotonically, changes sign, or approaches a limiting value as the molecular separation increases.

Reserve the other two jobs for a targeted issue exposed by the initial set. If the surface layers respond differently to the two sites, compare the two sites with a thicker slab or a deeper relaxed region at a representative coverage. If molecular ordering dominates, use the two jobs for competing orientations or arrangements.

Keep facet, termination, reference spin state, active face, slab construction and area dependent sampling consistent. Check the final positions. Compare site differences per molecule at each area, and consider differential adsorption if the experimental question concerns adding molecules to an already populated surface.

For a decision threshold, suppose the ranking shrinks from eighty to fifteen millielectronvolts and the change with the last cell size is twenty. The dilute preference is unresolved. If it instead stays near seventy with only a few millielectronvolts of change, report the tested area range and a provisional dilute ordering.

You can now take a procedure developed for comparing bulk structures and transfer it to an open surface system. The first line of the project proposal should be the adsorption reaction and the chosen thermodynamic conditions. The next line should define what a unit of coverage means. Only then choose an electronic structure setup. These two lines decide which energy terms cancel, which expensive references are necessary, and which experimental observation your result can reasonably explain.

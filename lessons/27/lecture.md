# Turning an energy uncertainty into a pressure interval

A calculated phase boundary is quoted as seven point four three gigapascals. The underlying phase energies are uncertain by several millielectronvolts per atom. How many of the pressure digits can you defend? The answer depends on how quickly the phase difference changes with pressure. If the curves intersect at a steep angle, a vertical energy shift causes a small horizontal movement. If they nearly touch, the same energy shift moves the inferred crossing a long way. We will quantify that geometry, test its limits, and decide what kind of interval to report.

Write a function equal to the free energy of beta minus the free energy of alpha at fixed temperature. Near a regular first order coexistence point, the function passes through zero. To first order it is a slope times the displacement in pressure from the crossing. The slope is the equilibrium volume of beta minus the volume of alpha, with both quantities expressed per the same atom or formula unit. The static approximation uses enthalpy in this argument. Including vibrations changes both the free energies and equilibrium volumes, but the derivative at fixed temperature still has the same thermodynamic meaning.

Suppose your computed difference is shifted upward by a small energy correction. The new crossing occurs where the original curve would have been negative by that same amount. The signed pressure shift is minus the energy correction divided by the slope. When all you want is an uncertainty scale, divide the magnitude of the energy uncertainty by the magnitude of the slope. Work through the units. One cubic angstrom per atom corresponds to a pressure slope of six point two four millielectronvolts per atom per gigapascal. A volume difference of only a tenth of a cubic angstrom makes the slope ten times smaller.

This calculation suggests a useful design criterion before expensive work. If your experimental question can resolve a pressure difference of half a gigapascal and the expected volume difference is zero point four cubic angstrom per atom, the corresponding vertical energy resolution is about one point two five millielectronvolts per atom. If different plausible electronic models shift the energy difference by twenty, a fine numerical calculation alone will have difficulty producing a decisive half gigapascal prediction. Conversely, a large volume collapse can make a pressure estimate robust even when the energy difference carries a few millielectronvolts of uncertainty.

What do you mean by an energy uncertainty? There are several possibilities. Repeating a calculation with denser sampling gives a sensitivity to one numerical choice. It supplies evidence about convergence, not a probability distribution for the exact result. Two functionals giving different phase energies produce a model spread. That spread can motivate a range of scenarios, but two deterministic predictions cannot establish a ninety five percent confidence interval by themselves. A measured pressure calibration with a stated standard uncertainty, or a statistical fit with independently characterized residuals, is a different kind of information. Carry the meaning of each input into the label on the output.

When a statistical error estimate is appropriate, correlations matter. For two stochastic phase energy estimates the variance of their difference equals the variance of beta plus the variance of alpha minus twice their covariance. A common additive shift cancels exactly. An error that moves the two phases in opposite directions amplifies the uncertainty. Simply attaching independent error bars to both large absolute energies can grossly exaggerate or conceal the uncertainty in a small difference. Direct paired convergence tests, or paired sampling at shared external conditions, often speak more directly to the decision.

There can be horizontal uncertainty as well. If your reported energies correspond to slightly different residual pressures in the two branches, you should first compare the branches at a common external pressure. Fitting separate energy versus volume curves can help, but the result depends on pressure coverage and the form of the fit. Include enough data on each side of the predicted crossing to see curvature. Try leaving out a point near either edge and checking the shift of the root. Such a sensitivity check interrogates extrapolation. It does not replace evidence about the electronic functional or missing vibrational entropy.

A good visualization draws two quantities together. Plot the free energy difference against pressure with a visible zero line. Add a shaded band that corresponds to a clearly stated source of uncertainty or a family of explicit model curves. The region where the band overlaps zero is a pressure range in which the phase preference remains unresolved within that model of uncertainty. A curve that touches zero briefly and turns back can give two crossings, or no crossing after a small correction. In that situation the local linear formula is an inadequate summary. Solve for the crossings of the individual plausible curves and report their shapes.

Look also for a discontinuity before interpreting a large apparent error. A self consistent solution may switch its spin state between two pressure points, or a structural branch may cease to exist. There is then no single smooth derivative connecting the endpoints. Follow the states from both directions, inspect volumes and moments and partition the curves into physically identified branches. If the original branch ends before coexistence, report a stability limit separately from the equilibrium comparison of the remaining candidates. A fit through mixed branches can look beautifully smooth and have no physical root.

Finally, pressure intervals are conditional on the candidate set. For a same composition solid there may be an unexamined phase with lower free energy throughout your bracket. For a compound, decomposition into other compositions can change the equilibrium question more radically. Numerical precision within a proposed two phase contest does not establish completeness of a global phase diagram. State the contest and its thermodynamic conditions in the caption. That makes the interval useful to someone who may later extend the candidate set.

When you combine multiple sources, put them on a common pressure scale once, then decide whether combination is warranted. An experimental calibration shift affects the comparison with a measured transition but not the root of your computed curve. A common pressure shift in a model comparison can cancel in ratios while remaining important in an absolute prediction. A compact table with an origin, a sign if known, a magnitude, and a correlation assumption is often more defensible than a single omnibus error bar.

A pressure shift with a sign.

At the nominal crossing beta is smaller than alpha by zero point five cubic angstrom per atom. A revised vibrational calculation raises beta's relative free energy by three millielectronvolts per atom locally. Estimate the new crossing relative to the old one.

Use beta minus alpha throughout. The slope is negative zero point five times six point two four, approximately negative three point one two millielectronvolts per atom per gigapascal. Increasing pressure favors beta in this neighborhood.

The revised energy at the old crossing is positive three. Set positive three plus negative three point one two times the pressure shift equal to zero. This gives a positive shift of just under one gigapascal. A higher pressure is required to compensate the extra energy cost of beta.

If three millielectronvolts were instead an unsigned uncertainty, report a local pressure uncertainty scale close to one gigapascal without assigning a direction. The branch volumes and correction must be approximately constant across that interval for the linear estimate to work.

Check the implied correction by multiplication. A shift near one gigapascal times the magnitude of the slope recovers roughly three millielectronvolts per atom. This reverse calculation catches common mistakes involving the atom count or a missing conversion from gigapascals to energy density.

What cancels in a phase difference?.

Assume repeated calculations under matched uncertain inputs give each phase energy a standard deviation of four millielectronvolts per atom, with correlation coefficient zero point seven five. Estimate the standard deviation of the difference and translate it to pressure for a slope of four millielectronvolts per atom per gigapascal.

Compute the covariance as the correlation times the product of standard deviations. Four times four times zero point seven five gives twelve in squared millielectronvolts per atom squared. The two individual variances are sixteen each.

The variance of the difference is sixteen plus sixteen minus twice twelve, which is eight. Taking the square root gives about two point eight millielectronvolts per atom. If you had treated the phases as independent you would instead obtain the square root of thirty two, close to five point seven.

Divide two point eight by the slope of four. The local standard uncertainty in pressure is about zero point seven gigapascal under the stated statistical assumptions. Avoid turning this into a high coverage interval without specifying a distribution and any additional systematic uncertainty.

A useful limit check sets the correlation to one while keeping equal standard deviations. Identically shared fluctuations then cancel in the phase difference. If differences in electronic localization create a phase specific bias, that bias must still be tested separately.

Planning the next pressure points.

Two candidate phases nearly coincide in volume. A fitted root is at eight gigapascals, the local volume difference is only zero point zero five cubic angstrom per atom, and alternative fits move relative energies by two millielectronvolts per atom. What should the next calculation and the present report look like?

Convert the small volume difference into a slope near zero point three one millielectronvolts per atom per gigapascal. The naive sensitivity is two divided by zero point three one, roughly six and a half gigapascals. A claim of a sharply resolved root at eight would need much stronger evidence.

Such a broad interval probably exceeds the region in which a single slope is reliable. Add pressure points to establish whether the volumes cross or a branch changes identity. Plot the alternative fits and compare both with direct common pressure enthalpy differences, especially where they predict opposite signs.

Consider what observation would distinguish a true crossing from a shallow approach with no sign change. An independently established sign at pressures on each side is valuable. If plausible models predict no crossing in the sampled range, give that possibility explicitly in the results.

Report the candidate set, temperature, tested pressure range, and the source of the two millielectronvolt variation. The data establish a close competition near eight gigapascals and a crossing sensitive to interpolation. Establishing near degeneracy over a broader interval requires direct energy differences and consistent branch slopes across that interval.

Your one line rule is to estimate the slope before quoting a crossing. A vertical error has no universal horizontal equivalent. The underlying volume difference tells you how much pressure can buy the uncertain energy. It also tells you when another decimal place in a pressure table costs far more physical information than another decimal place in the electronic energy output.

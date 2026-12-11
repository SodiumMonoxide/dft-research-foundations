# How to spend the next allocation of computing time

It is Monday morning. You have two candidate phases, a folder of converged jobs, and a fixed allocation of computing time. Several valuable tasks compete for the budget: double the sampling density, try a different electronic approximation, calculate phonons, search another structure, or compare with an experiment. Which comes first? The purpose of a budget is to reach a decision at a stated level of confidence. A larger calculation is worthwhile when it addresses an uncertainty that could change that decision.

Begin with the decision you want to take at the end of the week. A yes or no decision about which structure to investigate with a beamline has different accuracy needs from a prediction of a pressure boundary to within half a gigapascal. Write the actual observable and conditions. For a static phase comparison, list the leading energy terms in millielectronvolts per atom. For room temperature stability include an estimate of missing thermal terms. Convert each estimated variation into the same units. This prevents a long list of technical checks from obscuring a single omitted contribution large enough to dominate the conclusion.

Separate uncertainties by what you can do about them. A residual sampling error can be explored with a small matched pair of calculations. Missing structural candidates require searching or importing another physically plausible model. Unknown magnetic entropy may require a statistical model and information that your current computer time cannot supply. Some ambiguities come from experimental conditions and can be reduced more cheaply by clarifying sample composition or calibrating pressure. Place each uncertainty next to a proposed observation that could actually reduce it. Spending time on a computation that barely changes your knowledge of the dominant ambiguity is often a poor trade.

A paired design helps you learn early. To test a relative energy at one representative condition, run both phases at a tighter setting. The difference of differences is the quantity that matters. If one phase is metallic and the other is insulating, the convergence behavior can diverge with pressure, so choose a second condition near the difficult extreme. An initial screen at a single structure or pressure should be described as a screen. The subsequent production grid must still cover the target window. Keeping the screen small and informative leaves resources available for the condition on which the final conclusion actually depends.

Estimate costs in a unit the allocation uses. A job consuming thirty two cores for four wall clock hours uses one hundred twenty eight core hours. Running eight such jobs simultaneously shortens elapsed time if the resources and queue allow it, but still consumes eight times that many core hours. GPUs may be billed by device hours or node hours. Memory limits and minimum node allocations can dominate. Do a representative pilot, record wall time and memory, and scale from observations on the actual code and hardware. A textbook expression for the asymptotic scaling need not predict the cost of a particular modest cell.

For a phonon project, count the number of independent displaced structures, not simply the number of atoms multiplied by three. Space group symmetry can reduce the number of necessary displacements. Conversely, taking both displacement signs, exploring supercell size, or testing a lower symmetry magnetic arrangement can increase it. For each displaced structure you need a force evaluation with well converged forces. A primitive cell single point timing is an unreliable estimate for a large supercell with a different number of bands or sampling points. Pilot one representative displaced calculation before committing the entire set.

Now distinguish sunk costs from future costs. Suppose a grid for phase alpha is complete and a large grid for beta is only partly complete. That investment does not by itself justify finishing every remaining point if a newly identified structure makes the original contest irrelevant. It also does not justify discarding useful results. Reuse a completed calculation when its physical and numerical settings match the revised question. Label the rest as evidence about a narrower question. Check the actual cell, reference, spin state, and energy convention before combining historical numbers with new calculations.

A stopping rule should be written before the outcome is known. One form is adequate resolution: the last two targeted refinements change the quantity by less than a prespecified threshold across the difficult conditions tested. Another form is model dependence: rival credible descriptions still give opposite signs after numerical error has been reduced, so further numerical refinement will not settle the physical question. A third form is a change of scope: a candidate is unstable along an accessible mode or relaxes into another structure, so the two phase project needs a revised candidate list. State what you will do in each situation.

Reserve part of the allocation for confirmation. Unexpected failures are normal: a spin state switches halfway through a volume scan, a geometry minimization stalls, or a calculation writes incomplete forces. A small rerun with independent initialization or a second pressure point can determine whether your most important figure is reproducible. A budget that consumes its last node hour on the first apparent positive result can leave you unable to check it. A contingency allowance should connect to identifiable risks, rather than becoming a general excuse to order expensive jobs without a decision plan.

The economics of attention matters as much as the machine allocation. Prepare the comparison you will make before the queue finishes. Write down the expected files, the units, the normalization and the observable you will plot. If several cases return similar energies, the structure labels and local diagnostics will tell you whether they represent separate branches. A carefully chosen model comparison that a colleague can interpret tomorrow may advance the project more than a larger collection of energies that nobody can connect to a specific physical question.

Can the allocation cover a matched convergence test?.

You have nine hundred core hours. A standard single point for either phase uses twenty four cores for two hours. A finer setting costs twice as much. You want to test both phases at two pressures using the fine setting, and the standard results already exist. What is the incremental budget and what remains?

Compute the standard cost per job: twenty four times two equals forty eight core hours. Twice that cost gives ninety six core hours per fine job. Record that this is an empirical cost assumption. If the larger mesh runs poorly in parallel, update it with a pilot timing.

Count distinct new evaluations. Two phases at each of two pressures requires four fine jobs, for three hundred eighty four core hours. The standard calculations are already available, so their cost has no place in the incremental total unless their settings or structures are incompatible.

Subtract three hundred eighty four from nine hundred. Five hundred sixteen core hours remain. If you reserve one additional fine job for an independent rerun, the flexible balance falls to four hundred twenty. Parallel submission affects wall time but leaves these allocation arithmetic results unchanged.

For each pressure, compare the phase difference at the fine and standard settings. If the changes are small near the boundary but large at the second pressure, inspect the electronic states there before extending the fine settings across the full grid.

Ranking three possible improvements.

The room temperature phase difference of interest is roughly eight millielectronvolts per atom. A tighter numerical check changes it by one, a second functional by three, and a provisional vibrational estimate by fifteen. Choose a next action and explain how a different scientific question changes the priority.

The ratio of each sensitivity to the target signal is approximately one eighth, three eighths, and almost two. The vibrational estimate is the only one already larger in magnitude than the nominal eight millielectronvolt difference. For a room temperature ranking it deserves a targeted investigation.

Check that the provisional fifteen represents a properly normalized whole spectrum contribution or a plausible bound. A single soft mode at one wave vector is an unreliable proxy for a per atom free energy. Start by validating the stability and representative weighting of the modes driving the estimate.

If those checks support a large thermal term, spend on the data needed to calculate it for both candidates at relevant volumes. If the dominant experiment is instead a low temperature static structure measurement, thermal occupation has less weight. Zero point energy, model choice, and a better structural check may then rise in priority.

The comparison does not combine the three numbers into a statistical error bar. They came from different sources and may be correlated. Use them to choose a discriminating next calculation and then revise the ranking using its result.

Making a pilot determine the next branch.

You can afford six hundred core hours. A phonon displacement pilot costs thirty core hours and the estimated production set contains twenty four independent jobs for both phases combined. Design a staged decision rather than launching the full set.

At the measured pilot cost the full set consumes seven hundred twenty core hours, before failures or confirmation. It exceeds the available budget by one hundred twenty. Confirm that the counting includes required displacements for both phases and that the pilot is representative of the more demanding one.

Decide what information could change the plan. Verify the actual symmetry of the magnetic structures and check whether a complete smaller supercell calculation could answer a provisional stability question at a stated resolution. Reducing the number of required displacements by a legitimate symmetry argument saves cost; omitting necessary modes changes the physical observable.

One feasible first stage is a targeted frozen mode and convergence check for the modes suspected of dominating the thermal correction. For example four pilot sized jobs cost about one hundred twenty core hours, leaving four hundred eighty. Use that stage to assess stability and decide whether a full spectrum is justified in a later allocation.

Set the reporting boundary in advance. Mode targeted data may support a local instability or sensitivity claim. A quantitative full free energy requires a suitable complete integration. If that cannot be afforded, report what was resolved and the specific resources or external data needed to extend the conclusion.

By the end of today, your project should have a short decision tree with costs in real allocation units. For each branch state what result continues the calculation, what result changes the model, and what result ends the current claim. A collaborator should be able to pick up that tree after a queue failure and know which work is essential. That is the practical difference between running jobs and directing a research project.

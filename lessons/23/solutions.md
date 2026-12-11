# A stable product and a slow transformation — worked solutions

[Questions](exercises.md) · [Lecture transcript](lecture.md)

### 1. Timing an elementary hop

1. Use k = ν exp[−Ea/(kBT)] with kBT ≈ 0.02585 eV. The original exponent is −0.60/0.02585 ≈ −23.2 and the exponential factor is about 8.3 × 10⁻¹¹.

2. k ≈ 83 s⁻¹ gives **τ = 1/k ≈ 0.012 s** at one available site. The mental estimate uses 0.060 eV per decade at 300 K: 0.60 eV is about ten decades of suppression.

3. knew/kold = exp(0.12/0.02585) ≈ **104**. The sign makes sense because lowering the barrier accelerates the event. The new waiting time is about 0.12 ms.

4. Check which event is counted. Rates at independent sites scale with site count, while complete conversion of a bulk sample may require nucleus formation and growth.

### 2. Reading a pair of energy paths

1. Forward sampled barriers are 0.40 − 0 = **0.40 eV** and 0.32 − 0 = **0.32 eV**. The lower final endpoint is at −0.10 eV.

2. Reverse sampled barriers are 0.40 − (−0.10) = **0.50 eV** and 0.32 − (−0.10) = **0.42 eV**. Each reverse barrier exceeds its forward counterpart by 0.10 eV, consistent with the endpoint difference.

3. For comparable prefactors at 300 K, the second path would be faster by exp[(0.40 − 0.32)/0.02585] ≈ **22** if the sampled maxima approximate the actual transition states.

4. Refine images around the maxima, inspect the proposed unstable direction and follow it toward both endpoints. A coarse path maximum is provisional; image interpolation may also create an unphysical route or omit a lower alternative.

### 3. Designing a kinetic test of a delayed phase change

1. Check local stability of both identified candidates across the hysteresis interval. If one already has a robust unstable direction, find the daughter structure before imposing an activated mechanism.

2. Estimate a representative barrier versus pressure on a physically motivated path, with compatible cell and stress constraints. Identify whether it represents a local elementary event or a coherent periodic rearrangement. Only the former directly supports a per-event rate estimate.

3. Use **measurement 1** for a fixed-pressure hold within the interval and monitor phase fraction versus time. Use **measurement 2** for a compression scan at a different ramp rate, matched in temperature, sample preparation and pressure calibration to the existing baseline. These two runs test time dependence and rate dependence respectively.

4. A changing phase fraction at fixed pressure or a systematic loading-rate dependence supports kinetic involvement. A microscopic time prediction would additionally need, for example, nucleation-site density, interface energy or a measured attempt rate. Report detection limits and observation time for a null result.

# What the bulk modulus measures — worked solutions

[Questions](exercises.md) · [Lecture transcript](lecture.md)

### 1. From pressure change to elastic response

1. The local fractional volume change is (24.7−25.0)/25.0=−0.012. Use the small-strain relation B≈−Δp/(ΔV/V).
2. B≈−1.8/(−0.012)=150 GPa. The compressibility is 1/B≈0.0067 GPa⁻¹, so 1 GPa causes about a 0.67% volume change in this range.
3. For isotropic cubic strain, V∝a³. Thus Δa/a≈(ΔV/V)/3≈−0.004 or −0.40%. Anisotropic strain requires separate axial changes.

### 2. Extract curvature without confusing it with the modulus

1. Treat E as a function of volume per atom and use energies per atom throughout. The symmetric second difference is (0.002+0.002)/(0.32²)=0.0391 eV/Å⁶ in this per-atom convention.
2. Multiply by equilibrium volume: B≈16.0×0.0391=0.625 eV/Å³. Convert using 160.2 GPa per eV/Å³ to obtain approximately 100 GPa.
3. A self-check is to predict the pressure change for 2% compression: Δp≈100×0.02=2 GPa. Refit over smaller and larger volume intervals to test sensitivity to numerical noise and anharmonic curvature.

### 3. Separate a volume response from a shape constraint

1. At each of several nearby volumes, run one scan with the original cell shape fixed and a second allowing shape and internal coordinates to relax at that fixed volume. Match magnetic state, electron treatment and pressure range.
2. Fit each energy branch around its own equilibrium volume. A restricted deformation can store extra elastic energy and produce a larger apparent stiffness. Compare axial stresses on the fixed-shape branch to see whether it carries shear or unequal normal stresses.
3. Derive the fully relaxed pressure–volume response and compare it to the direct hydrostatic relaxation. Report axial strains separately for a directional measurement; hydrostatic compressibility alone does not give Young's modulus or indentation hardness.
4. Align temperature and experimental protocol before attributing any remaining difference to the functional. An isothermal bulk modulus and an adiabatic sound-velocity modulus can differ.

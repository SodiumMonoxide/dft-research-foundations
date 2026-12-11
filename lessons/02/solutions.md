# Reference States, Formula Units, and Atom Counts — worked solutions

[Questions](exercises.md) · [Lecture transcript](lecture.md)

### 1. Two differently sized cells

1. Count three atoms per formula unit. The simulations contain twelve and nine atoms.
2. E(A)/formula = −84.120/4 = −21.030 eV. E(B)/formula = −63.036/3 = −21.012 eV.
3. The difference is −0.018 eV/formula = −18 meV/formula. Dividing by three gives −6 meV/atom. A is lower on this common reference.
4. As a check, multiply B's energy per formula by four before forming the difference. Dividing the resulting cell difference by four again yields −18 meV/formula.

### 2. A vacancy and its oxygen reservoir

1. Creating one vacancy transfers one oxygen atom to the reservoir. The formation energy is E(defective) − E(perfect) + μ_O.
2. The molecular reference is μ_O = −10.10/2 = −5.05 eV/atom. Thus E_f = 6.55 − 5.05 = 1.50 eV per vacancy.
3. Lowering μ_O by 0.60 eV lowers E_f to 0.90 eV per vacancy. Oxygen-poor conditions favor oxygen removal in this model.
4. The specified defect is neutral. Charged defects require an electron reservoir and appropriate finite-size treatment. A gas at finite temperature and pressure needs its actual chemical potential.

### 3. Build a balanced decomposition test

1. Balance the reaction per initial formula: AB₂ → AB + B. Both sides contain one A and two B atoms.
2. Convert to reaction amounts. E(AB₂) = −8.410 eV/formula, E(AB) = −6.500 eV/formula, E(B) = −1.850 eV/atom.
3. Products sum to −8.350 eV. Products minus reactant is +0.060 eV per initial formula, so this split costs 60 meV/formula or 20 meV/atom.
4. Other mixtures could be lower. Enumerate additional composition-balanced combinations or construct a convex hull. At finite pressure or temperature, put all competitors at the same conditions and use the appropriate potential.

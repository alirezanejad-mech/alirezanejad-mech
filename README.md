# Ali Rezanejad

**Mechanical Engineering | Nonlinear FEA | Composite & Architected Structures | Scientific Machine Learning**

Post-Graduate Research Assistant working at the intersection of nonlinear finite-element mechanics (Abaqus/Standard & Explicit), experimental crashworthiness of 3D-printed and composite sandwich structures, and surrogate-assisted multi-objective optimization.

## Portfolio

[Explore my interactive portfolio](https://alirezanejad-mech.github.io/alirezanejad-mech/) · [Website source](https://github.com/alirezanejad-mech/alirezanejad-mech/blob/main/docs/index.html)

## Research experience

- **Post-Graduate Research Assistant — Collaborative Composite & Architected Structures Research Group** (`Oct 2025 – Present`): Lead FFF/FDM 3D printing fabrication and quasi-static compression testing of 14+ parametric pinned lattice-core and foam-filled composite sandwich topologies; develop nonlinear Abaqus/Explicit & Abaqus/Standard models with progressive damage, core crushing, GCI mesh-convergence verification, and Python/Kriging optimization workflows.
- **Undergraduate Research Assistant — Lorestan University, Dept. of Mechanical Engineering** (`Sep 2023 – Sep 2025`): Executed quasi-static/dynamic perforation, indentation, edgewise compression-after-indentation (CAI), and ballistic impact testing on hierarchical AAC-core GFRP and nano-STF-infused honeycomb sandwich panels, co-authoring two Q1 Elsevier publications.

## Focus areas

- Nonlinear finite-element modeling and instability mechanics (`Abaqus/Standard`, `Abaqus/Explicit`, `HyperMesh`)
- Experimental mechanics of 3D-printed polymers, composites, and architected sandwich cores
- Gaussian Process (Kriging) surrogates, global sensitivity (`Sobol`, `KernelSHAP`), and constrained `NSGA-II` optimization
- Constitutive softening, progressive damage, contact/debonding, and Grid Convergence Index (`GCI`) verification
- Reproducible pure-Python headless FEA meshing, automated ODB extraction, and publication-grade data pipelines

## Selected projects

| Project | What it does | Methods |
| --- | --- | --- |
| [PIN-ML-Surrogate](https://github.com/alirezanejad-mech/PIN-ML-Surrogate) | Headless FEA, constitutive softening analysis, and robust multi-objective optimization of 3D-printed hollow tapered polymer/composite pins across 287 runs (97.2% converged) | Pure-Python hexahedral (`C3D8` & 2D self-contact `CAX4`) mesher, Direct Matérn-5/2 Kriging (`GPR`), `Sobol`/`KernelSHAP`, true `P_peak`-constrained equal-mass `NSGA-II`, Abaqus/Explicit QS checks |
| [3d-printed-architected-pins-fea](https://github.com/alirezanejad-mech/3d-printed-architected-pins-fea) | Experimental and nonlinear FEA validation of 14+ 3D-printed pinned lattice-core and foam-filled composite sandwich topologies | FFF/FDM specimen fabrication, quasi-static UTM compression, `Abaqus/Explicit` & `Standard` core-crushing and debonding modeling, automated Python ODB–experiment correlation |
| Hierarchical AAC-Core GFRP Sandwich Panels (`B.Sc. Thesis`, 19.5/20) | Evaluates edgewise compression and post-penetration residual strength (CAI) under quasi-static and dynamic impact | Perforation, indentation, and edgewise CAI experimentation, damage-localization characterization, Q1 Elsevier co-authored investigation |
| Tubular Composite Crash Absorbers (`2024`) | Parametric study of multi-cell tubular composite structures to raise SEA while suppressing initial peak load | `SolidWorks` parametric CAD modeling, `Abaqus/Explicit` axial-crushing simulation |

Each repository archives modular Python meshing/post-processing scripts, reproducible input specifications, and extracted CSV/JSON datasets directly linked to experimental and numerical benchmarks.

## Technical stack

- **CAE & Simulation:** Abaqus/Standard & Abaqus/Explicit (nonlinear static/dynamic, contact, progressive damage, GCI, user subroutines), Altair HyperMesh
- **ML & Optimization:** Python (`scikit-learn`, `XGBoost`, `SHAP`, `SALib`, `pymoo`, `NumPy`, `SciPy`, `pandas`), Gaussian Process Regression, Sobol sensitivity, NSGA-II
- **CAD & Manufacturing:** SolidWorks, CATIA, FFF/FDM 3D printing, composite fabrication, CNC milling training
- **Experimental & Plotting:** UTM quasi-static compression, indentation, CAI & impact testing, MATLAB, Origin, Matplotlib

## Selected publications

- A. Yari, H. Ahmadi, E. Pedram, G. Liaghat, **A. Rezanejad**, and N. Fellows (2025). Experimental and numerical analysis of quasi-static and dynamic perforation of hierarchical AAC core composite sandwich panels. *Engineering Structures* (Q1, Elsevier). [DOI: 10.1016/j.engstruct.2025.120121](https://doi.org/10.1016/j.engstruct.2025.120121)
- E. Pedram, G. Liaghat, H. Ahmadi, S. M. Foroughi, and **A. Rezanejad** (2026). Theoretical and experimental study of the impact behavior of honeycomb core sandwich panels infused with nano shear thickening fluid. *International Journal of Impact Engineering* (Q1, Elsevier). [DOI: 10.1016/j.ijimpeng.2026.105834](https://doi.org/10.1016/j.ijimpeng.2026.105834)
- **A. Rezanejad** et al. (2026). Compressive response and energy absorption of 3D-printed pinned lattice-core composite sandwich panels (*Accepted / In Press*); two manuscripts on constitutive softening and surrogate-assisted hollow-taper pin optimization (*Prepared for Q1 submission*).

## Connect

[LinkedIn](https://www.linkedin.com/in/ali-rezanejad-565b72240) · [GitHub](https://github.com/alirezanejad-mech) · [Email](mailto:alirezanejad1234567@gmail.com)

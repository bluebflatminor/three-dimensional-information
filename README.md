Three-Dimensional Information: Olfaction as a Test Case for Compositional Representation
Updated: December 2, 2026
License: CC BY 4.0 (or CC0 1.0 Public Domain Dedication — confirm repository ⁠LICENSE⁠ file)
Status: Work in progress (pre-registered protocol draft; no experiments run yet)
Overview
This repository defines a falsifiable, pre-registered computational benchmark asking which molecular representations support out-of-distribution generalization on odor mixtures—specifically testing whether 3D molecular conformer geometry outperforms tabular descriptors, flattened symbolic encodings (SMILES), 2D molecular graphs, and computed spectra when the mixture pooling mechanism, pair-comparison head, concentration weighting, and compute budget are held identical.
While single-molecule odor prediction has largely reached parity between 2D graphs and 3D equivariant networks, multi-component mixtures force a model to compose unseen combinations of ligands. This project isolates whether spatial 3D geometry provides a genuine compositional advantage or whether its apparent gains disappear under strict mixture-level splits, torsion-scrambled controls, and perceptual compression limits.
Repository Structure
Research Program Summary
The broader investigation spans three sequential stages, each gated by a pre-committed kill condition:
1. Phase 1 — Information: Establishes baseline parity on single-molecule descriptors and stereoisomers across matched representations (descriptors/fingerprints, isomeric SMILES, 2D GNN, 3D equivariant GNN, and computed/measured spectra).
2. Phase 2 — Composition (⁠index.html⁠): The primary experimental focus. Evaluates whether 3D conformer models (single lowest-energy conformer and Boltzmann-weighted low-energy ensembles) outperform 2D graphs and bulk 3D steric scalars on strictly held-out mixtures across three out-of-distribution splits:
￼ Split A (Unseen Compositions): Held-out mixtures of seen molecules, capped at a maximum Jaccard component-overlap threshold (⁠≤ 0.5⁠) against training mixtures to prevent near-duplicate leakage.
￼ Split B (Unseen Molecules): Group-split by dominant molecular scaffold.
￼ Split C (Extrapolated Complexity): Trained on low-order mixtures (2–3 components) and evaluated on higher-order mixtures (≥ 5 components).
3. Phase 3 — Readout: Tests whether downstream perceptual judgments—specifically human aversiveness indexed by rated pleasantness—are recovered more reliably from geometric representations than from matched 2D baselines.
Controlled Representation Ladder (⁠index.html⁠)
Every rung uses the exact same permutation-invariant pooling layer (with standardized component concentration/dilution weighting), identical symmetric pair-comparison features (elementwise sum, product, and absolute difference), and matched hyperparameter/compute budgets:
Rung
Molecular Representation
Role in Ablation
Rung 0
2D/3D physicochemical & steric descriptors (Mordred/RDKit) + Morgan fingerprints
Tabular baseline; tests whether bulk steric scalars suffice
Rung 1
Canonical/isomeric SMILES (sequence encoder)
Flat 1D sequence baseline
Rung 2
2D molecular graph (MPNN / GINE)
Current topological baseline (POMMix / AROMMA paradigm)
Rung 3
3D conformer-aware E(3)-equivariant GNN (e.g., EGNN / PaiNN)
Primary test: isolates 3D atomic conformer geometry
Side Arm
Computed vibrational (IR) & electronic absorption spectra
Tests whether physical spectroscopic signatures add orthogonal signal beyond 2D graphs

Controls, Effect-Size Bands & Kill Conditions
￼ Geometric Negative Control: Rung 3 evaluated on torsion-scrambled/randomized 3D coordinates with intact atom types and bond graphs. Comparing intact 3D against torsion-scrambled 3D separates spatial geometry gains from equivariant architectural or regularization effects.
￼ Pre-Registered Effect-Size Bands (⁠Δr⁠): ⁠Δr < 0.02⁠ (practically equivalent), ⁠0.02–0.05⁠ (small / within typical CV spread), ⁠0.05–0.10⁠ (moderate), ⁠> 0.10⁠ (large), evaluated alongside Minimum Detectable Effect (MDE) at 80% power from Rung 2 variance.
￼ Methodological & Perceptual Boundaries: Free-space conformers (ETKDG/MMFF94 or low-energy ensembles) are approximations rather than guaranteed receptor-bound poses, and the target is human perceptual mixture similarity rather than receptor occupancy; downstream neural coding and psychophysical scaling can compress geometric signal.
￼ K1 (Composition Advantage): On Split A, if the lower bound of the paired-bootstrap 95% CI for ⁠(Rung 3 − best of Rungs 0–2)⁠ fails to exceed ⁠[ δ ]⁠ (set above Rung 2's cross-validation spread, ~0.03–0.04 Pearson r), the 3D-advantage claim on Split A is withdrawn and the bounded null result is reported alongside Splits B and C.
￼ K2 (Geometry Attribution): If the torsion-scrambled control retains ⁠≥ [ % ]⁠ of Rung 3's gain over Rung 2, the gain is attributed to architectural/regularization effects rather than 3D conformer geometry.
￼ K3 (Spectroscopic Signal): If the spectra side arm improves held-out mixture correlation by less than ⁠[ δ_spec ]⁠ over Rung 2, physical-encoding extensions are closed.
Available Public Datasets
Layer
Dataset
Contents
Scale
Key Limitation
Mixtures
POMMix / DREAM Olfactory Mixtures
Curated human mixture similarity ratings & mono-molecule references
865 labeled pairs (POMMix); 507 pairs across 168 molecules (DREAM merged)
Small sample size (~0.03–0.04 fold-to-fold r spread); concentration/dilution standardization required
Single Molecule → Percept
Keller & Vosshall (DREAM 2017)
Intensity, pleasantness, and 19 semantic descriptors
476 molecules, 49 raters
No explicit "danger" label; pleasantness serves as aversiveness proxy
Single Molecule → Percept
Pyrfume Archive
Standardized olfactory datasets across psychophysics & chemistry
> 40 datasets
Dataset-specific licensing
Molecule → Receptor
M2OR
Experimentally tested odorant–receptor pairs (including verified non-responses)
51,395 pairs; 768 molecules; 1,246 receptor sequences
Sparse positive rate (~6% responsive pairs); assay-condition dependence
Receptor Structures
RCSB PDB (8F76, 8UY0, 9LDZ, etc.)
Cryo-EM structures of native OR51E2/OR6A2 and engineered consensus ORs
1 native class II structure + consensus subfamily templates
Most ~400 native human OR genes still lack experimental structures

(Note: Industrial fire-detection gas-sensor arrays—such as the 2024 Magdeburg dataset and Solórzano et al., 2021—are tracked as an out-of-scope methodological comparison for run-level danger vs. nuisance separation, not as an olfactory validation target.)
Prior-Art & Positioning Ledger
Recent literature establishes single-molecule parity between 2D graphs and 3D models while leaving controlled, out-of-distribution mixture composition open:
￼ POMMix (Tom et al., Mach. Learn.: Sci. Technol., 2025) & AROMMA (Kang et al., ICASSP, 2026): Strong 2D graph mixture baselines; AROMMA explicitly identifies 3D-aware molecular representations as an open future direction.
￼ Dong, Wang, & Tewari (arXiv:2611.19650, 2026): Demonstrated that classical learners (XGBoost) on frozen 2D embeddings with symmetric pair features match deep end-to-end mixture heads (r = 0.786 vs. 0.779) on random splits, motivating our identical comparison head and strict mixture-level splits.
￼ DeepNose (Shuvaev et al., arXiv:2412.08747, 2024): Showed 3D rotation-equivariant CNN parity with 2D graphs on single molecules (AUROC 0.911 vs. 0.913) and stereoisomer sensitivity, without benchmarking held-out mixture similarity against matched 2D baselines.
￼ PhysSim (J. Chem. Inf. Model., 2026) & ScentGen (arXiv:2609.32291, 2026): Explored latent 3D particle dynamics and multimodal 1D+2D+3D routing respectively, without isolating true atomic conformer geometry under a parameter-matched mixture ablation.
￼ 3D-MoLM (Li et al., ICLR, 2024) & Mol-PECO (Zhang et al., npj Syst. Biol. Appl., 2024): Demonstrated 3D geometric encoding advantages in general molecular property and position-encoding tasks.
Pre-Deployment Checklist & Open Steps
￼ [ ] Lock pre-registration thresholds (⁠Jaccard cap⁠, ⁠δ⁠, ⁠K2 %⁠, ⁠δ_spec⁠) with host laboratory on OSF/GitHub before accessing test splits.
￼ [ ] Verify dataset licenses and access terms across Pyrfume, DREAM mixture sets, and M2OR.
￼ [ ] Complete DOI-gate verification for all secondary references (confirming full bibliographic metadata for 2025–2026 preprints and journal publications).
￼ [ ] Finalize conformer generation pipeline (⁠ETKDGv3 + MMFF94⁠, ⁠ΔE ≤ 3 kcal/mol⁠, ⁠k = 5⁠) and torsion-scrambling negative control script.
￼ [ ] Establish Minimum Detectable Effect (MDE) at 80% power from Rung 2 seed/fold variance prior to running Rung 3.
Revision History (Tombstoned Claims)
Original Claim
Current Status
Rationale
Study models biological "danger" signals ("From Molecule to Alarm")
Withdrawn
No public human olfactory dataset provides danger labels; Phase 3 targets rated pleasantness (aversiveness).
3D models outperform 2D graphs on single-molecule odor descriptors
Withdrawn
Prior art (DeepNose vs. GNNs) demonstrates statistical parity (~0.91 AUROC) on general single-molecule descriptors.
Flat text tokens cannot represent chirality/stereoisomers
Withdrawn
Isomeric SMILES explicitly encodes stereochemistry; retained in Rung 1 as a strong flat baseline.
Geometry as a fundamental "unit of meaning" is directly tested
Demoted to motivation
Experiments test out-of-distribution composition and readout, not semantic meaning broadly.
Disordered optical cavity reservoir as a core deliverable
Decoupled
Moved to an optional, K3-gated outlook for optics-equipped host labs so core computational scope remains self-contained.

References
1. Tom, G., Ser, C. T., Rajaonson, E. M., Lo, S., Park, H. S., Lee, B. K., & Sanchez-Lengeling, B. (2025). Does this smell the same? Learning representations of olfactory mixtures using inductive biases (POMMix). Machine Learning: Science and Technology, 6(3), 035063. (⁠arXiv:2501.16271⁠)
2. Kang, D., et al. (2026). AROMMA: Unifying olfactory embeddings for single molecules and mixtures. ICASSP 2026 / ⁠arXiv:2601.19561⁠.
3. Dong, Z., Wang, Y., & Tewari, A. (2026). With the right representation, classical machine learning rivals deep models for olfactory mixture similarity. ⁠arXiv:2611.19650⁠.
4. Shuvaev, S., et al. (2024). DeepNose: An equivariant convolutional neural network predictive of human olfactory percepts. ⁠arXiv:2412.08747⁠.
5. PhysSim: Physics-inspired latent dynamics for predicting olfactory mixture similarity. (2026). Journal of Chemical Information and Modeling.
6. ScentGen: Hierarchical multimodal olfactory semantic modeling. (2026). ⁠arXiv:2609.32291⁠.
7. Satarifard, V., et al. (2025/2026). High-fidelity tuning of olfactory mixture distances in the perceptual space of smell through a community effort. bioRxiv ⁠2025.12.13.694160⁠.
8. Lee, B. K., et al. (2023). A principal odor map unifies diverse tasks in olfactory perception. Science, 381(6661), 999–1006. ⁠doi:10.1126/science.ade4401⁠
9. Billesbølle, C. B., et al. (2023). Structural basis of odorant recognition by a human odorant receptor. Nature, 615, 742–749. ⁠doi:10.1038/s41586-023-05798-y⁠
10. de March, C. A., et al. (2024). Engineered odorant receptors illuminate the basis of odour discrimination. Nature, 635, 499–508.
11. Wang, T., et al. (2026). Structural decoding of reversible covalent linkage of odorants in human olfactory receptor OR6A2. Cell, 189, 1451.
12. Lalis, M., et al. (2024). M2OR: a database of olfactory receptor–odorant pairs. Nucleic Acids Research, 52(D1), D1370–D1379.
13. Keller, A., et al. (2017). Predicting human olfactory perception from chemical features of odor molecules. Science, 355, 820–826. ⁠doi:10.1126/science.aal2014⁠
14. Hamel, E. A., et al. (2024). Pyrfume: a window to the world's olfactory data. Scientific Data, 11, 1220. ⁠doi:10.1038/s41597-024-04051-z⁠
15. Zhang, M., Hiki, Y., Funahashi, A., & Kobayashi, T. J. (2024). A deep position-encoding model for predicting olfactory perception from molecular structures and electrostatics. npj Systems Biology and Applications, 10, 76. ⁠doi:10.1038/s41540-024-00401-0⁠
16. Li, S., Liu, Z., Luo, Y., Wang, X., He, X., Kawaguchi, K., Chua, T.-S., & Tian, Q. (2024). Towards 3D molecule-text interpretation in language models. ICLR 2024 / ⁠arXiv:2401.13923⁠.

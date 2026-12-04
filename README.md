# Three-Dimensional Information: Olfaction as a Test Case for Compositional Representation

October 14, 2026 · revised December 3, 2026 (literature re-check and DOI gate)

> **Status: work in progress.** This is a curiosity-driven research proposal, not a report of results. No experiments have been run. The background, prior-art and data sections come from a literature check and are meant to show the question is open and testable, not that it has been answered. Kill conditions are pre-committed so the idea can fail cleanly. Revised December 3, 2026 after a literature re-check and a DOI-gate pass; see the [Revision log](#revision-log) for what changed.

## Summary

This proposal asks when explicitly geometric information supports compositional representation better than flattened symbolic encodings such as text tokens. Bits and bytes measure quantity, and tokens are the flat units current language models read in sequence; this study tests whether 3D geometry adds something those flat units lose, in one contained domain. Smell is the test case because nature already maps 3D molecular shape to patterns across hundreds of receptors, real odors are mixtures, and published 3D odor models exist to serve as templates. The broader motivation is whether geometry could act as a unit of meaning; the study does not test that directly, only whether and where geometry composes better. The ask is a small, staged computational study on public data with pre-committed kill conditions at each stage; mapping where geometry helps is a useful result even if most phases fail.

## Problem

Current AI mostly takes in meaning through flat input units. A language model reads tokens in sequence; its internal representations are high-dimensional and geometric, and molecular graph networks already preserve connectivity. What stays flat is the input unit itself, which for physical things with shape leaves the model to learn structure such as the fact that a rotated molecule is the same molecule. Whether a geometric input unit adds anything once strong 2D baselines are accounted for is an open question, and it needs a domain with real data and a biological reference to test against.

Smell supplies that domain. It is a combinatorial code: humans have roughly 400 odorant receptor genes, one molecule activates a pattern across many receptors, and real odors are mixtures. Meaning lives in the pattern, not in any single signal.

Current gaps (citations checked against sources; see [Sources](#sources)):

- **Molecule to percept** is partly solved. A 2023 graph-neural-network "principal odor map" (Lee et al., *Science*) matched a trained panel's mean odor profile more closely than the median panelist did, on 400 out-of-sample odorants, but it skips the receptor step.
- **Receptor structure** is thin. The first active-state structure of a human odorant receptor bound to an odorant appeared in 2023: OR51E2 bound to propionate, by cryo-EM at 3.1 Å (Billesbølle et al., *Nature*). Since then, most structural progress (2023–2026) has come from engineered consensus receptors that stand in for whole subfamilies, so the large majority of the roughly 400 native receptors still lack their own experimental structure.
- **Receptor to response** is modeled mainly in animal neuroscience, with little machine-readable linkage to molecular features.
- **Flat encodings persist.** Many pipelines feed molecules in as SMILES text strings, which encode connectivity and, in isomeric form, stereochemistry, but not 3D conformation.

### Three routes to dimensional information

Vision, echolocation and smell reach dimensional information by different routes, and this study tests only one of them.

- **Vision reconstructs geometry.** The retina is a curved sheet, and the brain infers depth from cues such as the difference between the two eyes' views, motion and shading. The retina also compresses early: an average of about 92 million rods and 4.6 million cones per retina (Curcio et al., 1990, from eight retinas) converge onto about 0.7 to 1.5 million ganglion cells per retina (Curcio & Allen, 1990, six retinas).
- **Echolocation reconstructs geometry from time.** Bats and toothed whales send out sound and read the returning echoes. In many bat species, auditory-cortex neurons tuned to specific echo delays are arranged as a map of target distance, though these maps can be blurry and some species lack them. Whether dolphins form shape representations shared across senses is debated: a dolphin matched complex objects across echolocation and vision with near-errorless immediate recognition (Pack & Herman, 1995), while a 2013 conference presentation reported that a dolphin did poorly at telling apart objects that differed only in shape by echolocation (Harley, Fellner & Losch, 2013).
- **Smell encodes geometry in the stimulus.** The molecule's shape is three-dimensional, and the olfactory bulb maps receptor inputs spatially, but the brain does not reconstruct the molecule's geometry; meaning sits in which combination of receptors responds.

This proposal tests encoded geometry. Vision and echolocation, which reconstruct geometry, are candidate later test cases and are out of scope here.

## Approach

The study takes a published 3D odor model as its template and tests where its geometric representation composes and reads out better than flattened encodings. Smell runs through three layers, and each passes a pattern rather than a word to the next.

```mermaid
flowchart TB
    L1["1 · Molecule geometry<br/>Atoms and bonds as a graph with 3D coordinates"]
    L2["2 · Receptor activation<br/>Predicted response across roughly 400 receptor types"]
    L3["3 · Readout<br/>Aversive versus benign, from human pleasantness ratings"]
    L1 -->|3D molecular graph| L2
    L2 -->|multi-receptor activation pattern| L3
    L1 -. baseline shortcut .-> L3
```

The template is the kind of model that already exists for layer 1. DeepNose, for example, turns each molecule's 3D shape into 96 learned features that its authors compare to receptor responses. A learned embedding is not automatically compositional; the tests below decide that. The study does not try to beat these models; it asks three questions of their representation, each against the matched comparison set described below:

1. **Information:** beyond what full-strength 2D baselines already encode, including stereochemistry in isomeric SMILES, does explicit geometry add measurable predictive information?
2. **Composition:** can the meaning of a mixture be predicted from its parts, (a) with no mixture training at all, and (b) with a trained comparison head on mixtures whose component combinations were never seen?
3. **Readout:** can a simple downstream judgment, such as aversive versus benign, be recovered reliably from the representation?

**Scope of the claim.** The tested property is composition: representations built from parts must predict untrained wholes, here held-out mixtures, better than matched baselines. Better prediction of single molecules alone does not meet that bar. Whether geometry can serve as a unit of meaning is the motivating question, not something these experiments can establish; a positive result would show a compositional advantage in one domain. One further limit: a 3D conformation is usually computed from the molecular graph, so it need not hold more information than the 2D description; if geometry helps, it is by making structure easier for a model to use. Spectra differ, because they are measured rather than derived.

**Comparison set.** Every phase compares the same five representations, trained and evaluated on the same splits, supervision and budget, with results reported across repeated splits and seeds:

| Representation | What it encodes |
| --- | --- |
| Molecular fingerprints and standard descriptors | Hand-built chemical features |
| Isomeric SMILES, read by a competent sequence model | Connectivity and stereochemistry as text |
| 2D graph network without coordinates | Connectivity as a graph |
| 3D geometry-aware model (DeepNose, Uni-Mol2 or equivalent) | Conformation and shape |
| Vibrational or mass spectra | Measured physical response of the molecule |

**Matched comparison head (mixture phases).** For Phases 2 and 3, every representation feeds the same permutation-invariant set pooling and the same symmetric pair-comparison features (sum, product and absolute difference of the pooled mixture vectors), and the same classical learner is run alongside any deep head. Recent work shows that a classical model given explicit comparison features can match a specialized deep mixture model on random splits, so how two mixtures are compared matters as much as how each molecule is encoded. Without this control, a 3D win could be a win for the comparison head. Pretraining is a second confound: a 3D model pretrained on large molecular corpora (such as Uni-Mol2) should be compared with a 2D model of comparable pretraining, or every rung should be trained from scratch at matched budget.

The spectra arm is cheap to add and tests a different idea of a non-token unit: one measured by an instrument rather than drawn from a known structure. Evidence on spectra for odor is mixed; one study (Ameta et al., *Scientific Reports* 2024, 3,018 molecules) reported deep models on vibrational spectra beating earlier fingerprint results (comparison not re-verified), while a direct comparison on 2,606 molecules (Ameta et al., *PLOS ONE* 2025) found fingerprints performed significantly better than mass and vibrational spectra on micro-averaged F1. Using spectra as data does not depend on the contested vibrational theory of olfaction, and this proposal does not endorse it.

The dashed path in the diagram is the direct molecule-to-readout shortcut, one more baseline. Layer 2 stays the weakest link because receptor data is sparse; consensus-receptor structures give it modeling templates, and class I and class II receptors should be modeled separately.

## Available data

Public data exists for layers 1 and 2, and for mixture similarity, but none labels odors as dangerous for humans; the closest measured proxy is rated pleasantness.

| Layer | Dataset | What it links | Size | Main limit |
| --- | --- | --- | --- | --- |
| 1 → percept | Keller & Vosshall ratings (DREAM challenge) | Molecule → intensity, pleasantness, 19 descriptors | 476 molecules, 49 raters | No danger label; 19 fixed descriptors |
| 1 → percept | Pyrfume archive | Many odor datasets in one format | More than 40 datasets | Licenses differ per dataset |
| Mixture → percept | DREAM Olfactory Mixtures Challenge merged set ([Synapse challenge page](https://challenges.synapse.org/Challenges/DetailsPage/Overview?id=syn53470621)) | Mixture pairs → perceptual distance | 168 mono-molecules, 731 mixtures, 507 pairs; hidden test of 46 pairs | Small; merged from earlier studies; data license to check |
| Mixture → percept | POMMix released data (Tom et al.) | Mixture pairs → perceptual dissimilarity | 865 labeled pairs: 360 Snitz, 260 Bushdid, 245 Ravia; five random CV splits | Random splits share mixture identities across partitions |
| 2 | M2OR | Molecule → receptor response, including non-responses | 51,395 pairs; 768 molecules; 1,246 receptor sequences | Only 3,100 responsive pairs (about 6%) |
| 2 | Receptor structures (see Sources) | 3D receptor templates | 1 native human structure plus engineered consensus receptors | Few native structures |

The two mixture sets were curated differently, so their pair counts differ; do not pool them without re-deriving duplicates. Counts also differ between reports of the DREAM distance data: the DeepNose paper describes 500 training pairs over 703 mixtures (1 to 43 components per mixture), while the community-challenge preprint describes 507 pairs over 731 mixtures. Reconcile before use.

The M2OR team's status report (Lalis et al., *Chemical Senses* 2024) states that 88% of documented human receptor sequences still need to be deorphanized, that is, have no known first agonist.

### Labeled danger data from fire detection

Fire-detection research supplies what the olfaction data lacks: recordings labeled as real danger versus look-alikes. These sensor arrays, like receptor arrays, must separate a threat from harmless signals that resemble it.

| Dataset | Channels | Labels | Size | License |
| --- | --- | --- | --- | --- |
| [Indoor Fire, Industrial Hall](https://data.mendeley.com/datasets/yghykzm4km/1) (Magdeburg, 2024) | CO2, CO, H2, humidity, particulates by size, temperature, VOC, UV | 4 fire and 8 nuisance scenarios (fog-machine smoke, welding, exhaust, deodorant and others), each repeated 3 times; fire versus non-fire | 248,502 rows | CC BY 4.0 |
| [Smoldering Fires](https://zenodo.org/records/5643075) (Solórzano et al., 2021) | Gas sensor array in a 240 m³ standard fire room | EN-54 smoldering fires, plastic and cable fires, nuisances such as cleaners and air fresheners | 115.7 MB, three campaigns over 15 months | CC BY 4.0 |

The limit is a mismatch of level. These sensors read bulk gases and particles, not individual molecules or receptor responses, so they cannot validate layers 1 and 2. They can test the method: whether richer, time-resolved representations separate danger from nuisance better than flat ones on the same channels. The Magdeburg rows are repeated readings from about 36 runs (12 scenarios, 3 repetitions each), not independent trials, so any split must be by run or campaign, never by row. Fire detection is a separate application; it does not validate olfactory meaning. It stays here as context for a possible separate study, not as a Phase 3 target.

## Phased plan

Three phases run in order, each ending at a go/no-go gate tied to a kill condition below. Phase 2 has two tiers: 2b (a trained comparison head on held-out mixtures) is the primary test because that is where public data exists; 2a (no mixture training) is a stricter secondary check.

```mermaid
flowchart LR
    P1["Phase 1 · Information<br/>3D vs matched baselines:<br/>2D graph, SMILES, spectra"] -->|"Gate: adds what 2D lacks"| P2["Phase 2 · Composition<br/>2b: held-out mixtures, matched head<br/>2a: no mixture training"]
    P2 -->|"Gate: beats best baseline"| P3["Phase 3 · Readout<br/>Recover aversive vs benign<br/>from pleasantness ratings"]
    P3 -->|"Gate: beats best readout"| END(( ))
```

Deliverables per phase: a held-out benchmark result, the code and data splits, and a one-page note recording pass or fail. No timeline is set yet; durations depend on dataset access.

## Prior-art check (Claim Block)

The earlier framing, whether 3D beats 2D, is largely answered already: 3D representations match 2D graph models on general odor-descriptor prediction but do not clearly beat them; their measured gains are on stereoisomers and mixtures.

| Study | Representation | Result against 2D graph baselines | How far it was checked |
| --- | --- | --- | --- |
| [DeepNose](https://arxiv.org/abs/2412.08747) (Shuvaev et al., preprint) | 3D voxel grid, rotation-equivariant CNN | Leffingwell AUROC 0.911 vs 0.913 for the best graph model, statistically indistinguishable; distinguishes stereoisomers; mixtures zero-shot R = 0.40 | Full text read |
| [Uni-Mol2 fine-tune](https://arxiv.org/pdf/2608.25893) (Han, Wang, Mankodi, Yang & Tewari, arXiv 2608.25893) | Pretrained 3D-aware molecular foundation model, fine-tuned on GS-LF | Matches or exceeds OpenPOM (2D) on descriptors; better on an enantiomer set, yet picks the right enantiomer for only 19 of 34 differential labels (chance 17). On mixture discriminability, fine-tuned embeddings with classical regressors are reported best overall across four mixture datasets, with OpenPOM slightly ahead on one; training pairs were pooled across datasets, and the split design was not established. Pretraining scale confounds any geometry effect | Abstract and excerpts read via search; per-dataset mixture details from a secondary summary |
| [Mol-PECO](https://www.nature.com/articles/s41540-024-00401-0) (Zhang et al., 2024) | Coulomb-matrix graph with positional encoding | Reports beating adjacency-matrix graph networks and fingerprints | Abstract and results read |
| 3D-MoLM (Li et al., ICLR 2024) | 3D molecular encoder feeding a language model | Outperforms 1D and 2D molecule-text models on retrieval, captioning and question answering, especially for 3D-dependent properties; not tested on odor | Abstract read |
| [Dong, Wang & Tewari](https://arxiv.org/abs/2611.19650) (arXiv 2611.19650) | Frozen POM embeddings (2D graph) with explicit symmetric comparison features (sum, product, absolute difference) into XGBoost or kernel ridge | Pearson 0.7861 vs 0.7790 for POMMix on five random CV splits of 865 mixture pairs, with overlapping fold variation; POMMix keeps the higher Kendall score. The authors note that mixture identities recur across partitions, so this does not show generalization to unseen mixtures | Full text read |
| Satarifard et al., DREAM Olfactory Mixtures Challenge (bioRxiv 2025.12.13.694160; PNAS 123(32), e2611057123, 2026) | Community benchmark of mixture similarity | Four-way tie among the top teams in the preprint; post-challenge ensemble reported at Pearson 0.57 on the 46-pair hidden set, and a semantic-only ensemble at 0.61 on the hidden set and 0.54 on a 50-pair prospective validation set (not like-for-like with the 0.78 random-CV figure above). The paper reports that mixture distances are well captured by a compact semantic space built from single-molecule representations. Whether any top entry used 3D input was not found | Abstract and excerpts only; some figures from secondary pages |
| AROMMA (Kang et al., arXiv 2601.19561) | Pretrained chemical foundation model with an attention-based mixture aggregator; single molecules and two-molecule mixtures | Non-stereo SMILES input; its conclusion lists 3D-aware representations as future work; no 3D comparison | Full text read (arXiv HTML) |
| PhysSim (Kim, *J. Chem. Inf. Model.* 2026, DOI 10.1021/acs.jcim.6c01297) | Descriptor-initialized latent dynamics network for mixture similarity | Not a geometry test; reports near-zero correlation (r = −0.018) on single-molecule odor character | Abstract read |
| olBlend (Jin et al., arXiv 2610.13188) | MixPOM mixture odor prediction for molecular pairs, with language-guided blend retrieval | Not a geometry test | Abstract read on arXiv |
| ScentGen (Wu, Hu, Fan & Lin, arXiv 2609.32291) | An odor semantic planner integrating 1D SMILES, 2D graph and 3D conformation information, feeding a language model, for single-molecule odor description generation | Includes 3D conformations as one input; whether it isolates 3D's marginal contribution, and anything about mixtures, was not checked | Abstract read on arXiv |
| ODIEU benchmark (bioRxiv 2026.03.04.709650) | Odor-language benchmark using DeepNose and POM embeddings | Reports that the POM space can be predicted from DeepNose latent embeddings at R = 0.85, which suggests heavily overlapping information in the 2D and 3D embeddings | Snippets only |

This is why the proposal uses these models as templates rather than competitors. Their measured advantages, stereoisomers and mixtures, are what Phases 1 and 2 test against matched baselines; giving a language model a geometric input channel has itself been done (3D-MoLM). What this check did not find is a test of whether those advantages hold up as compositional advantages under matched controls; the search was not exhaustive, and it missed 3D-MoLM at first.

The December 2026 re-check changes what Phase 2 has to beat. The best classical model with explicit comparison features matches the leading deep mixture model on random splits, so the comparison head must be matched across representations. A 3D-aware foundation model has also been compared with a 2D baseline on mixture discriminability (Uni-Mol2 against OpenPOM), so the open gap is narrower than first stated: a pretraining-matched, mixture-disjoint isolation of geometry. No such isolation was found; the search was not exhaustive.

Receptor counts differ by source: about 400 receptor genes (Billesbølle; M2OR), about 350 functional receptors (DeepNose), within roughly 1,000 OR genes of which about 60% are pseudogenes (M2OR). This proposal uses "roughly 400 receptor genes" unless stated otherwise.

## Related branches (not in scope)

Some instruments read molecular geometry directly from a physical signal, in the way the James Webb Space Telescope identifies molecules in planetary atmospheres from absorbed starlight. They could supply a later, instrument-grounded test of the same question; they are not part of this study. The last two entries are a theoretical parallel from optics and a possible physical substrate, not instruments.

| Branch | What it measures | Why it matters here |
| --- | --- | --- |
| Rotational (microwave) spectroscopy, including three-wave mixing | Rotational constants set by the molecule's 3D mass distribution; three-wave mixing tells mirror-image molecules apart in gas-phase mixtures (Patterson & Doyle, 2013) | A measured signal carrying both shape and handedness; the same physics radio astronomy uses to identify molecules in space |
| Ion mobility spectrometry | Collision cross-section, a rotation-averaged measure of a molecule's shape | The standard trace detector for explosives at airport checkpoints: a deployed, shape-based danger sensor |
| Mass-spectra odor models (SCENT, 2026 preprint) | Mass spectra aligned to structure embeddings, needing only spectra at prediction time | Odor prediction from a measured signal when the molecule is unknown |
| Phase-space description of laser pulses (Figueira, 2026) | Shows that separately named pulse distortions are projections of one four-dimensional ellipsoid; each optical element is a matrix, so chained elements compose by multiplication, and phase-space volume is conserved | A worked example of an exact geometric composition rule with conservation laws; it is linear and Gaussian only, so it sets a benchmark rather than evidence, since odor mixtures can mask or create new percepts |
| Optical reservoir computing on spectra | Absorption spectra projected through a disordered cavity or scattering medium, with a trained linear readout | A possible physical substrate for the spectra arm. Photonic reservoir computing has been demonstrated for chemical discrimination (Anufriev et al., 2024), optical reservoirs built on light scattering in disordered media exist (Wang, Hu et al., arXiv 2404.07857), and on-chip optical in-sensor computing for molecular-absorption mixture analysis has been reported (Xiao et al., 2026). A hypothesis only: worth starting only if the spectra arm adds mixture information beyond 2D structure, and passive linear media offer limited nonlinearity, which composition may need |

## Risks, limits and kill conditions

The main risk is that geometry adds complexity without adding predictive power. Each phase therefore ends with a pre-committed test; failing it stops that line rather than prompting a rescue. A failure still records where geometry does not help, which is part of the intended result.

| Phase | Kill condition (pre-committed) | Why it matters |
| --- | --- | --- |
| 1 | On a predefined benchmark, the 3D representation's held-out score does not exceed the best matched 2D baseline (isomeric SMILES or graph) by a preset margin, with the confidence interval across splits and seeds excluding zero. Benchmark, metric and margin are fixed before training; any stereoisomer pairs used must have verified perceptual differences | If geometry adds nothing beyond full-strength 2D inputs, the premise fails at its cheapest test |
| 2 | **2b (primary):** with the same comparison head and the same classical learner for every representation, predictions on held-out mixtures (splits disjoint by mixture, with component combinations never seen in training) do not beat the best matched baseline by a preset margin above the fold-to-fold spread. **2a (secondary):** mixture predictions composed from component representations with no mixture training do not beat the best matched baseline | Composition is the property the study is built to test |
| 3 | Readout of human aversiveness (rated pleasantness) from the geometric representation does not beat the same readout from the best matched baseline | If meaning cannot be read back out better, the unit has no practical advantage |

Known limits:

- Public receptor-activation data is thin: the largest curated set has about 6% responsive pairs across 768 molecules, so coverage bias is likely. Its non-responses are experimentally tested, not missing data, but results depend on assay conditions, which the database itself records.
- "Danger" labels exist in no public human dataset found; the closest measured proxy is rated pleasantness, so Phase 3 tests aversiveness, not danger.
- Binding energetics are quantum-chemical; this study uses classical approximations and does not claim to resolve them.
- Published mixture benchmarks use random cross-validation in which mixture identities and repeated pairs recur across partitions, so Phase 2 splits must be disjoint by mixture, and scores will not be comparable to published figures such as 0.78.
- Mixture data is small and noisy: the curated sets hold on the order of 500 to 900 pairs, and the fold-to-fold standard deviation of Pearson in the Dong et al. benchmark is about 0.03 to 0.04 with 173 test pairs per fold. Effects smaller than that are unlikely to be detectable, so the Phase 1 and 2 margins must be set above it, or the number of splits raised.

## Open questions and next steps

The first decision is scope: a computational feasibility study only, or one that seeks a wet-lab collaborator later.

- [x] Phase 3 target decided: human aversiveness, from rated pleasantness in the Keller & Vosshall data
- [ ] Check license and access terms for each dataset in Available data
- [ ] Run a full Protein Data Bank count of native versus consensus odorant receptor structures
- [ ] Check whether DeepNose or another 3D odor model releases code and trained weights
- [ ] Specify each model in the comparison set, matched in data, splits and budget
- [ ] Add the matched comparison head (same pooling and symmetric features for every representation) to the mixture-phase specification
- [ ] Obtain the DREAM merged mixture data and the POMMix released splits, and check their licenses; rebuild splits that are disjoint by mixture
- [ ] Check whether any DREAM top-four entry used 3D or conformer input
- [ ] Check whether the Uni-Mol2 mixture evaluation used mixture-disjoint splits, and whether a 2D model of comparable pretraining reproduces its gain
- [ ] Fix the Phase 1 benchmark, metric and margin before training, and set Phase 1 and 2 margins from observed fold standard deviation only after seeing Rung 2 (2D graph) variance
- [ ] Assemble stereoisomer pairs with documented perceptual differences, if Phase 1 uses them
- [ ] Decide whether to add a structural-alphabet arm: flat tokens whose letters stand for local 3D shapes, such as the 3Di alphabet used for protein structure search (van Kempen et al., 2024)
- [ ] Define held-out splits for molecules, mixtures and receptors before training anything
- [ ] Decide whether physical wave-based substrates (optical or quantum reservoirs) belong in a later phase or a separate proposal

## Revision log

Claims are tombstoned here rather than silently corrected, so readers can see what changed and why. Entries are in session order.

### Withdrawn or corrected claims

| Original claim | Status | Reason |
| --- | --- | --- |
| The study models olfactory danger signals (first title: "From Molecule to Alarm") | Withdrawn | No public human dataset labels odors as dangerous; Phase 3 now reads out rated pleasantness |
| Phase 1: 3D beats 2D on held-out odor descriptors | Withdrawn | Prior art shows parity (DeepNose AUROC 0.911 vs 0.913 for the best graph model) |
| Phase 1: geometry keeps distinctions flat units lose, such as mirror-image molecules | Withdrawn | Isomeric SMILES already encodes stereochemistry; raised in external review |
| Geometry as a unit of meaning is the tested claim | Demoted to motivation | The experiments test composition, not meaning |
| Fire-versus-nuisance data as a Phase 3 target | Demoted to context | Sensor channels are bulk gases, not molecules; a separate application |
| The brain keeps no spatial map of the odor | Corrected | The olfactory bulb maps receptor inputs spatially; what is absent is reconstruction of the molecule's geometry |
| OR51E2 described as "activated by an odorant" | Reworded | Now "active-state structure bound to an odorant," matching the paper |
| Retina: 90–120 million rods and 4.6–7 million cones, from tertiary sources | Corrected | Replaced with Curcio et al. (1990) averages; ganglion-cell count still unverified |
| Most native odorant receptors lack structures (unqualified) | Narrowed | Recent progress comes mainly from engineered consensus receptors |
| Current AI reads meaning through flat units | Corrected | Internal representations are high-dimensional and geometric; only input and output units are flat. Corrected in an earlier revision without being logged |
| No prior work gives a language model geometric molecular input (implied by early drafts) | Withdrawn | 3D-MoLM (2024) already does this; novelty now rests on the composition test |
| Classical baselines are weak, so beating them is easy (implied by comparing only against deep mixture models) | Corrected (Dec 3, 2026) | XGBoost with explicit symmetric comparison features matches POMMix on random CV (Pearson 0.7861 vs 0.7790; Dong et al., full text read). Mixture phases now use a matched comparison head |
| Published random-split mixture results show compositional generalization | Withdrawn (Dec 3, 2026) | The same paper notes mixture identities and repeated pairs occur across partitions; Phase 2 uses mixture-disjoint splits |
| No one has compared 2D and 3D inputs for mixtures (implied gap) | Corrected (Dec 3, 2026) | Uni-Mol2 (3D-aware) was compared with OpenPOM (2D) on mixture discriminability, with mixed per-dataset results. The remaining gap is a pretraining-matched, mixture-disjoint isolation of geometry; comparison head and pretraining are now stated controls |
| Phase 2: composition means prediction with no mixture training | Redefined (Dec 3, 2026) | Public mixture data supports trained comparison heads, and DeepNose's zero-shot mixture result (R = 0.40) is a weak reference. Phase 2 now has 2b (trained head, held-out mixtures, primary) and 2a (no mixture training, secondary) |
| Minimum detectable effect to be estimated later | Anchored (Dec 3, 2026) | Observed fold-to-fold Pearson spread of about 0.03 to 0.04 on 173 test pairs sets a floor for any margin |
| POMMix cited by its arXiv title only | Corrected (Dec 3, 2026) | Dong et al. cite the published version as "Does this smell the same? Learning representations of olfactory mixtures using inductive biases," *Machine Learning: Science and Technology* 6(3):035063 (2025); resolve before deployment |
| Revision dates read "December 2, 2026" | Corrected | The re-check and gate pass are dated December 3, 2026 |
| DREAM data repository link given as a GitHub URL | Replaced | The link could not be opened; the Synapse challenge page is cited instead and the data license remains unchecked |
| Retina ganglion-cell figure "roughly a million" from secondary sources | Resolved | Curcio & Allen (1990) report about 0.7 to 1.5 million per retina across six retinas |
| Patterson et al. (2013) | Corrected | The record lists two authors, Patterson & Doyle |
| Harley et al. (2013) cited as a journal article | Corrected | Located only as a conference presentation (ICA 2013, paper 3aAB7); a 2003 *Nature* paper by Harley, Putman & Roitblat reaches a more positive conclusion about features perceived through echolocation |
| Uni-Mol2 entry: "PDF had no readable text", secondary summary only | Updated | Excerpts of the paper were read; the mixture result changes the novelty claim (see above) |
| Journal version of the community mixture paper "under a different title; confirm" | Resolved | "A semantic-based community model for high-fidelity tuning of olfactory mixture distances," PNAS 123(32), e2611057123 (2026) |
| ScentGen described as using expert-style fusion | Corrected | The abstract describes an odor semantic planner integrating 1D, 2D and 3D information; fusion details were not seen |
| M2OR 88% figure attributed to a conference abstract and marked unconfirmed | Resolved | Stated in Lalis et al., *Chemical Senses* 49, bjae037 (2024), about documented human receptor sequences |
| Magdeburg dataset license "to check" | Resolved | CC BY 4.0 on the Mendeley Data record for the Industrial Hall dataset |

### External reviews

All reviews so far are by language models and are treated as one correlated signal; no human expert has reviewed the proposal.

| Reviewer | Version reviewed | Adopted | Errors found in the review |
| --- | --- | --- | --- |
| ChatGPT | Before the comparison set and statistical kill conditions | Matched baselines, isomeric-SMILES point, statistical kill conditions, single Phase 3 target, run-level splits for fire data | Called OR51E2's active state unsupported; called M2OR non-responses untested |
| Copilot | Revised version | Reframed question: when geometry supports composition better than flat encodings | Inflated praise and unanchored scores |
| Kimi | Revised version | Pending decision | Reversed the 88% figure ("deorphanized"); stated mixture receptor responses as governed by competitive agonism more firmly than the literature supports |

Pending from the Kimi review: demote Phase 1 to a parity gate; pre-commit how a Phase 2 null is interpreted (non-compositional representation versus configural perception); component-disjoint splits with error reported by mixture size; rename Phase 3 as a pleasantness readout tested across structurally different molecules; move out-of-scope material to a notes file; decide whether the receptor layer becomes the centerpiece. Two factual checks come first: whether the spectra datasets are measured or computed, and whether receptor responses to mixtures exist in usable quantity.

### Literature re-check and DOI gate, December 3, 2026

A web-search re-check, by a language model, looked for new results on 3D versus 2D molecular input, mixture prediction and physical reservoirs for chemical sensing, then ran the reference gate on the items that were still unverified. It is not an independent review. Depth of checking: Dong, Wang & Tewari and AROMMA were read in full; Uni-Mol2, PhysSim, the PNAS community paper, ScentGen and olBlend were read in abstracts or excerpts; the rest were matched on bibliographic records. Items that could not be closed are listed in the DOI gate table. A circulated verification list that declared every remaining item closed was spot-checked: five entries matched primary pages, and two small errors were found (a different dataset's DOI cited for the Magdeburg license, and an olBlend posting date of October 9 where arXiv shows October 12). Entries from that list that were not independently checked were not adopted.

### Errors found in a circulated draft of the postdoc page, December 3, 2026

A circulated revision of the postdoc page, written with language-model assistance, was audited against sources. These errors are recorded so they do not propagate:

| Statement in the circulated draft | Finding |
| --- | --- |
| AROMMA notes in its Section 1 that 3D-aware representations are an open direction | The remark is in the conclusion, as future work |
| A fold-to-fold Pearson spread of about 0.03 to 0.04 belongs to the 507-pair DREAM merged set | It comes from the Dong et al. benchmark (865 pairs, 173 test pairs per fold) |
| Title and tag line call the protocol a "pre-registered benchmark" | Nothing is registered; it is a draft protocol |
| "No study has run a controlled, parameter-matched ablation" stated without a search caveat | Uni-Mol2 against OpenPOM on mixtures and DeepNose's zero-shot mixture test exist; the claim needs the hedge and a narrower wording |
| DeepNose noted mixture extension in principle without benchmarking mixtures | DeepNose reported a zero-shot result on 500 DREAM mixture distances (R = 0.40) |
| POMMix cited as volume 6, issue 3 | Sources disagree (issue 3 in one citing paper; issue 2 in dblp and researchr); the article number 035063 is consistent |
| Community mixture paper cited as bioRxiv only | A PNAS version exists under a different title |
| PhysSim described as projecting descriptors into an abstract latent 3D particle simulation with marginal gains over attention-pooled 2D graphs | The abstract describes descriptor-initialized latent dynamics; the gain claim and the "3D particle" wording were not found |
| Effect-size bands and a Jaccard cap of 0.5 written into pre-registration blanks | Unanchored values chosen by the drafter; thresholds are committed by the author, not inferred |
| Concentration weighting and a Split C of 2 to 3 versus 5 or more components presented as ready | Availability of concentration data is unchecked; mixtures of up to 43 components exist in the DeepNose DREAM subset, and the challenge task data has sizes 2, 3, 5 and 10, but usable counts are unchecked |

Adopted from that draft after checking: two heads per rung, a mixture-overlap cap on split A (value to be committed), a torsion-scrambled negative control, two conformer protocols, a zero-shot probe, and a lower-bound form of K1.

## Sources

- Lee, B. K. et al. (2023). [A principal odor map unifies diverse tasks in olfactory perception](https://reading-9.eprints-hosting.org/113304). *Science* 381(6661), 999–1006. DOI 10.1126/science.ade4401.
- Billesbølle, C. B. et al. (2023). [Structural basis of odorant recognition by a human odorant receptor](https://www.rcsb.org/structure/8F76). *Nature* 615, 742–749. DOI 10.1038/s41586-023-05798-y. Also the source for the figure of approximately 400 human odorant receptors.
- Choi, C. et al. (2023). [Understanding the molecular mechanisms of odorant binding and activation of the human OR52 family](https://pmc.ncbi.nlm.nih.gov/articles/PMC10703812). *Nature Communications* 14, 8105.
- de March, C. A. et al. (2024). [Engineered odorant receptors illuminate the basis of odour discrimination](https://pdbj.org/mine/summary/8uy0). *Nature* 635, 499–508.
- Wang, T. et al. (2026). [Structural decoding of reversible covalent linkage of odorants in human olfactory receptor OR6A2](https://www.rcsb.org/structure/9LDZ). *Cell* 189, 1451.
- Lalis, M. et al. (2024). [M2OR: a database of olfactory receptor–odorant pairs](https://academic.oup.com/nar/article/52/D1/D1370/7327067). *Nucleic Acids Research* 52(D1), D1370–D1379.
- Lalis, M., Hladiš, M., Abi Khalil, S., Deroo, C., Marin, C., Bensafi, M., Baldovini, N., Briand, L., Fiorucci, S. & Topin, J. (2024). A status report on human odorant receptors and their allocated agonists. *Chemical Senses* 49, bjae037. DOI 10.1093/chemse/bjae037.
- Keller, A. et al. (2017). [Predicting human olfactory perception from chemical features of odor molecules](https://pmc.ncbi.nlm.nih.gov/articles/PMC5455768). *Science* 355, 820–826. DOI 10.1126/science.aal2014.
- Shuvaev, S. et al. [DeepNose: an equivariant convolutional neural network predictive of human olfactory percepts](https://arxiv.org/abs/2412.08747). arXiv 2412.08747 (preprint).
- Zhang, M., Hiki, Y., Funahashi, A. & Kobayashi, T. J. (2024). [A deep position-encoding model for predicting olfactory perception from molecular structures and electrostatics](https://www.nature.com/articles/s41540-024-00401-0). *npj Systems Biology and Applications* 10, 76. DOI 10.1038/s41540-024-00401-0.
- Hamel, E. A. et al. (2024). [Pyrfume: a window to the world's olfactory data](https://www.nature.com/articles/s41597-024-04051-z). *Scientific Data* 11, 1220. DOI 10.1038/s41597-024-04051-z. Data: [Pyrfume archive on Zenodo](https://zenodo.org/records/13820408).
- Ameta, D., Behera, L., Chakraborty, A. & Sandhan, T. (2024). [Predicting odor from vibrational spectra: a data-driven approach](https://pmc.ncbi.nlm.nih.gov/articles/PMC11369114/). *Scientific Reports* 14. DOI 10.1038/s41598-024-70696-w.
- Ameta, D., Kumar, S., Mishra, R., Behera, L., Chakraborty, A. & Sandhan, T. (2025). [Odor classification: exploring feature performance and imbalanced data learning techniques](https://ideas.repec.org/a/plo/pone00/0322514.html). *PLOS ONE* 20(5), e0322514. DOI 10.1371/journal.pone.0322514.
- Zhang, Z., Jin, E., Vasco, M., Taleb, F., Rajabi, N., Gutmann, A., Williams, J., Ribeiro, A. H. & Kragic, D. (2026). [SCENT: aligning mass spectra with molecular structure for olfactory perception](https://arxiv.org/abs/2605.27009). arXiv 2605.27009.
- Patterson, D. & Doyle, J. M. (2013). [Sensitive chiral analysis via microwave three-wave mixing](https://arxiv.org/abs/1305.5223v1). *Physical Review Letters* 111, 023008.
- Curcio, C. A., Sloan, K. R., Kalina, R. E. & Hendrickson, A. E. (1990). [Human photoreceptor topography](https://pubmed.ncbi.nlm.nih.gov/2324310/). *Journal of Comparative Neurology* 292(4), 497–523. DOI 10.1002/cne.902920402.
- Curcio, C. A. & Allen, K. A. (1990). Topography of ganglion cells in human retina. *Journal of Comparative Neurology* 300(1), 5–25. DOI 10.1002/cne.903000103.
- Solórzano, A. et al. (2021). Early fire detection based on gas sensor arrays: multivariate calibration and validation. *Sensors and Actuators B: Chemical* 130961. DOI 10.1016/j.snb.2021.130961. Data: [Smoldering Fires on Zenodo](https://zenodo.org/records/5643075).
- Figueira, G. (2026). [First-order spatiotemporal couplings in ultrafast pulses: a unified phase-space description](https://doi.org/10.1364/OE.603702). *Optics Express* 34(18), 33391–33407. DOI 10.1364/OE.603702.
- Li, S., Liu, Z., Luo, Y., Wang, X., He, X., Kawaguchi, K., Chua, T.-S. & Tian, Q. (2024). [Towards 3D molecule-text interpretation in language models](https://arxiv.org/abs/2401.13923v2). *International Conference on Learning Representations (ICLR 2024)*. arXiv 2401.13923.
- Pack, A. A. & Herman, L. M. (1995). Sensory integration in the bottlenosed dolphin: immediate recognition of complex shapes across the senses of echolocation and vision. *Journal of the Acoustical Society of America* 98(2), 722–733. DOI 10.1121/1.413566.
- Harley, H. E., Fellner, W. & Losch, B. (2013). Dolphin echolocation is not seeing with sound. Presentation 3aAB7, 165th Meeting of the Acoustical Society of America / ICA 2013, Montréal (popular version on the ASA site); no journal article located. Counterpoint: Harley, H. E., Putman, E. A. & Roitblat, H. L. (2003). Bottlenose dolphins perceive object features through echolocation. *Nature* 424, 667–669. DOI 10.1038/nature01846.
- Hechavarría, J. C., Macías, S., Vater, M., Voss, C., Mora, E. C. & Kössl, M. (2013). [Blurry topography for precise target-distance computations in the auditory cortex of echolocating bats](https://www.nature.com/articles/ncomms3587). *Nature Communications* 4, 2587. DOI 10.1038/ncomms3587.
- Dong, Z., Wang, Y. & Tewari, A. [With the right representation, classical machine learning rivals deep models for olfactory mixture similarity](https://arxiv.org/abs/2611.19650). arXiv 2611.19650 (preprint).
- Tom, G., Ser, C. T., Rajaonson, E. M., Lo, S., Park, H. S., Lee, B. K. & Sanchez-Lengeling, B. (2025). Does this smell the same? Learning representations of olfactory mixtures using inductive biases (POMMix). *Machine Learning: Science and Technology* 6, 035063 (issue given as 3 in one citing paper and 2 in dblp and researchr; article number consistent). Preprint under a different title, "From Molecules to Mixtures: Learning Representations of Olfactory Mixture Similarity using Inductive Biases," [arXiv 2501.16271](https://arxiv.org/abs/2501.16271).
- Satarifard, V. et al. (2026). A semantic-based community model for high-fidelity tuning of olfactory mixture distances. *PNAS* 123(32), e2611057123. DOI 10.1073/pnas.2611057123. Preprint: High-fidelity tuning of olfactory mixture distances in the perceptual space of smell through a community effort, bioRxiv 2025.12.13.694160. Challenge: [DREAM Olfactory Mixtures Prediction Challenge](https://challenges.synapse.org/Challenges/DetailsPage/Overview?id=syn53470621).
- Kang, D., Kim, J., Park, J., Lee, K., Choi, J.-W. & So, J. (2026). [AROMMA: unifying olfactory embeddings for single molecules and mixtures](https://arxiv.org/html/2601.19561). arXiv 2601.19561 (a conference venue is not shown on the arXiv page).
- Anufriev, G. et al. (2024). An experimental demonstration of neuromorphic sensing of chemical species using electro-optical reservoir computing. *Scientific Reports* 14. DOI 10.1038/s41598-024-79395-y.
- Wang, H., Hu, J., et al. (Gigan). Optical next generation reservoir computing. arXiv 2404.07857.
- Xiao et al. (2026). End-to-end all-optical in-sensor computing system using photonic integrated circuits. *Science Advances* 12, eaef8657.
- Han, Y., Wang, Y., Mankodi, N., Yang, S. & Tewari, A. [A general-purpose molecular foundation model transfers across diverse olfactory tasks](https://arxiv.org/pdf/2608.25893). arXiv 2608.25893 (preprint).
- Kim, J. (2026). Physics-inspired latent dynamics for predicting olfactory mixture similarity. *Journal of Chemical Information and Modeling*. DOI 10.1021/acs.jcim.6c01297. PMID 42469179.
- van Kempen, M., Kim, S. S., Tumescheit, C., Mirdita, M., Lee, J., Gilchrist, C. L. M., Söding, J. & Steinegger, M. (2024). Fast and accurate protein structure search with Foldseek. *Nature Biotechnology* 42(2), 243–246. DOI 10.1038/s41587-023-01773-0.
- Wu, Z., Hu, Z., Fan, H. & Lin, W. (2026). [ScentGen: hierarchical multimodal olfactory semantic modeling for molecular odor description generation](https://arxiv.org/abs/2609.32291). arXiv 2609.32291.
- Jin, D., Chen, Z., Liang, Q., Luo, Y., Fu, Z., Sun, D., Yuan, Y. & Tao, X. (2026). [olBlend: language-guided molecular blend retrieval with mixture odor prediction](https://arxiv.org/abs/2610.13188). arXiv 2610.13188.

### DOI gate status

Every reference must resolve to its claimed title and authors before this page is deployed. "Matched" below means a search-result record, publisher or archive page, or an opened paper; the earlier-matched group was not re-opened in the December 3 pass.

| Reference | Status | Remaining action |
| --- | --- | --- |
| Lee 2023; Billesbølle 2023; Choi 2023; de March 2024; Wang 2026; Lalis (M2OR) 2024; Keller 2017; Zhang (Mol-PECO) 2024; Hamel (Pyrfume) 2024; Figueira 2026; Li (3D-MoLM) 2024; Solórzano 2021 | Matched in earlier passes | Click through each DOI link once before publishing |
| Curcio 1990; Curcio & Allen 1990 | Matched (records) | None beyond the click-through |
| Dong, Wang & Tewari; AROMMA; DeepNose (arXiv 2412.08747) | Matched; full text read | DeepNose: check for a published version and whether Dong et al.'s 2019 ICML "DeepNose" reference is the same lineage |
| Han et al. (Uni-Mol2 olfaction) | Title and authors matched (arXiv excerpt plus aggregator pages) | Read the mixture section in full, including the split design |
| Kim (PhysSim) | Matched (PubMed and publisher record) | None |
| Satarifard et al. (PNAS; bioRxiv) | Matched (institutional repository and lab pages) | Open the PNAS page once |
| Tom et al. (POMMix) | Authors and article number matched | Issue number conflicts (3 vs 2); open the journal page |
| Ameta et al. 2024 and 2025 | Matched (records) | Re-verify the 2024 claim about deep models on vibrational spectra beating fingerprints |
| Patterson & Doyle 2013; Hechavarría et al. 2013; Pack & Herman 1995; van Kempen et al. 2024 | Matched (records) | None |
| Harley, Fellner & Losch 2013 | Located as a conference presentation | Find a proceedings or abstract citation, or keep as a presentation |
| Magdeburg fire dataset (Industrial Hall, DOI 10.17632/yghykzm4km.1) | Matched on the Mendeley Data record; license CC BY 4.0 | None |
| DREAM mixture data terms | Challenge page located | **Not closed:** data license or terms not seen |
| M2OR 88% figure | Matched: Lalis et al., *Chemical Senses* 49, bjae037 (2024), abstract seen via a HAL record | Cite bjae037, not the database paper |
| olBlend; ScentGen; SCENT (arXiv 2605.27009) | Titles and author lists matched on arXiv abstract pages | None |
| ODIEU benchmark (bioRxiv 2026.03.04.709650) | Title from snippets | **Not closed:** authors and wording of the R = 0.85 result unchecked |
| Anufriev et al. 2024; Wang, Hu et al. (arXiv 2404.07857); Xiao et al. 2026 | Identifiers seen in search results | **Not closed:** full author lists and Xiao et al.'s page |
| AROMMA venue | Not shown on the arXiv page | Confirm the conference or drop it |

## License

cc

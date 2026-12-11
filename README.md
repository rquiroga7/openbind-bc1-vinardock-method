# openbind-bc1-vinardock-method

**Zika virus NS2B–NS3 protease OpenBind Challenge · Vinardock docking-based structure-prediction track**

**Contact:** mvillarreal@unc.edu.ar, rquiroga@unc.edu.ar

---

## OpenBind Blind Challenge 1 — Method Report
*Zika virus NS2B–NS3 protease · structure-prediction track*

This report covers our Vinardock-based submissions. All submissions are pure docking: no protein structure prediction, no co-folding, and no template transplantation. Vinardock is a new docking software based on AutoDock Vina and the Vinardo scoring function, but with major improvements to both the scoring function (we use a beta version of a scoring function we call 2Vinardo) and search algorithm (we use a PSO-MC hybrid method), resulting in improved docking and scoring capabilities as well as a 100–400x speedup compared to Vina or GNINA.

Since Vinardock has flexible protein sidechain capabilities that are not exhaustively tested yet, we proceeded to use Vinardock in a rigid-protein, flexible-ligand manner. We started by gathering public Zika virus NS2B–NS3 protease structures with ligand presence from the PDB.

---

## 1. Target, Inputs, and Public Data

* **Target:** Zika virus NS2B–NS3 protease, NS2B cofactor (chain A) and NS3 protease domain (chain B), with one `LIG` residue.
* **Reference frame:** Apo structure `29HN`.
* **Challenge ligands:** 400 blinded SMILES, 9–36 heavy atoms (median 23).
* **Public structures:** 294 RCSB entries from a Zika NS2B–NS3 full-text search.
* **Filtered structures:** 131 RCSB entries after filtering for non-covalent, protease-orthosteric compounds, and removing peptidomimetics, covalent adducts, macrocycles, and receptors with missing residues inside the docking box.

### 1.1. Public 131-Complex Benchmark

| Experiment | $n$ | Median BiSyRMSD | Median lDDT-PLI | Both |
| :--- | :---: | :---: | :---: | :---: |
| **Public redock baseline** | 131 | 2.48 Å | 0.735 | 49/131 (37.4%) |
| **MCS leave-one-out** | 131 | 2.75 Å | 0.660 | 41/131 (31.3%) |

The redock baseline uses each query’s own crystal receptor and box. The MCS leave-one-out uses a different template receptor and one seed. Success is low for the backtest redocking; the scoring function seems to produce some false-positive minima that differ from the experimental ligand structures.

---

## 2. Submissions

### 2.1. Submission 1 — Single-Receptor Docking with Energy Selection

* **Receptor and box:** One receptor only (`29HN`, chains A/B). The box is the `7HS` dipeptide from `5H6V` superposed onto `29HN` with autobox 8 Å: $\text{centre} = (13.0785, 17.0475, 14.138)$, $\text{size} = (22.607, 21.249, 28.640)\text{ Å}$.
* **Docking:** `vinardock` static build, standard PSO-MC recipe, `--conformations 20`, 20 independent seeds. Each run contributes its pose 1, which is the lowest-energy conformer of that run.
* **Pose rule:** Strict energy selection—take the lowest-energy pose across the 20 per-seed minima.
* **Validation:** PoseBusters 398/400.
* **Leaderboard result:** 36.5% successes.

### 2.2. Submission 2 — MCS-Selected Receptor and Pocket

Since we are using rigid docking, template selection seems to be key. For this second submission, we select the receptor protein for each ligand based on its similarity with the ligands from the 131 public complexes.

* **Template selection:** For every challenge ligand, each of the 131 public templates is compared by maximum common substructure (MCS):
  * Atom comparison: element
  * Bond comparison: bond order
  * Ring matches ring only, complete rings only
  * Ranked by largest atom-count MCS, then bond count, then Morgan Tanimoto.

  The selected template supplies its experimental receptor and a docking box. This is not template transplantation: no template ligand coordinate is copied into the challenge ligand.
* **Box:** A fixed $25 \times 25 \times 25\text{ Å}$ cube centred on the centroid of the template’s MCS-matched ligand atoms. This centre depends only on the template and the MCS mapping, not on the challenge ligand’s input conformer. All template MCS atoms lie inside the cube.
* **Ligand preparation:** Challenge SMILES $\rightarrow$ RDKit ETKDGv3/MMFF 3D SDF $\rightarrow$ Custom Open Babel (which includes a new PDBT format) at pH 7.4.
* **Docking:** Strict `vinardock`: one seed (`42`), 20 conformations, `--exhaustiveness dock`, `2vinardo` scoring, top-energy model only. No multiseed ensemble, no co-folding, no receptor prediction, and no ligand transplantation.
* **Coverage:** Median largest-MCS coverage is 0.825; 369/400 challenge ligands share at least half of their heavy atoms with the selected template. The 131-template leave-one-out selection has median coverage 0.708 ($100/131 \ge 0.5$).
* **SuCOS:** We used SuCOS to predict how similar the docking poses for the compounds included in the blind challenge are to the public complexes. For this second submission, 174/400 poses have $\text{SuCOS} > 0.55$ (median 0.514; $215/400 \ge 0.50$; $131/400 \ge 0.60$).

### 2.3. Submission 3 — Energy-Window SuCOS-Based Pose Selection

Next, we attempted to use SuCOS-based pose selection within the poses that resulted in a predicted binding energy window within a $0.5\text{ kcal/mol}$ threshold of the global minimum found. We observed that many complexes in the public 131 dataset had multiple degenerate local minima, and using SuCOS to select the pose within that window—instead of simply the most negative energy—allowed redocking to improve from 49 successes to 69 successes.

### 2.4. Submission 4 — SuCOS-Based Pose Selection ($E - 5 \cdot \text{SuCOS}$)

Next, we attempted to use SuCOS combined with the binding energy predicted by `vinardock` (`2vinardo` scoring function) using the formula:

$$E = E_{\text{vinardock}} - 5 \cdot \text{SuCOS}$$

where $\text{SuCOS} \in [0, 1]$.

### 2.5. Submission 5 — 2Vinardo scoring function refinement

Next, we used the 131 public Zika NS2B–NS3 complexes for which experimental crystal poses were available. For each complex, we compared the experimental ligand pose with the top-1-energy vinardock pose, mapped every ligand and protein atom onto the 24 2vinardo atom types, and accumulated ligand–protein atom-pair distance distributions in short-range, long-range and H-bond-capable bins. This identified which type pairs were over- or under-represented in docked poses relative to experiment—most clearly, several N–O/N–N H-bond pairs were too frequent in docking, while some O–O and O–S pairs were under-represented. We then mapped every unique atom-type pair to the three TxT terms (short-range, long-range and H-bond), giving a 900-parameter vector (300 pairs × 3 terms) that controls the pair-specific scoring corrections.

Because the 2vinardo energy is linear in those TxT terms, we computed analytic per-pose derivatives directly from the pair-distance kernel, rather than using finite differences. Each pose therefore became a feature vector describing how its energy would change under every TxT parameter. We first formulated a differentiable ListNet ranking loss within each complex: native-like poses (direct-frame ligand RMSD < 1.5 Å to the crystal) should receive lower energy than decoy poses, with an L2 penalty and ±20% bounds around the original parameters. This first-stage loss was optimized with bounded BFGS using five-fold complex-level cross-validation; the best settings were temperature 0.5 kcal/mol and regularization λ = 1. The resulting table reached 72/131 official redocking, both by re-ranking existing docked poses and by re-docking the 131 complexes with five seeds and minimum-energy selection.

A failure analysis of that first stage showed that 20 of the remaining failures already had a native-like pose in the default 20-pose pool but ranked it below a decoy, while 29 had no native pose at all. We therefore mined all five default seeds for those 30 complexes, adding 2,449 candidates and native poses for 9 of them, and retrained the same 900 parameters with a hard-negative pairwise loss: each native-like pose must outrank the best decoy in its complex, rather than all decoys receiving equal weight. The merged second-stage table reached 81/131 official redocking, with five-fold cross-validation at 56/113 and 70/131 native-like poses on the full set. Because this is a moderate refinement of the same scoring function, the second-stage result was merged into submission 5 rather than kept as a separate submission.

The two stages were evaluated with the same protocol: select the minimum-energy pose from the available candidates, re-dock each public complex with five seeds and retain the minimum-energy pose, then score the selected pose with OpenStructure (success = BiSyRMSD < 1.5 Å and lDDT-PLI > 0.8). SuCOS is not used for pose selection for this submission. Pose selection is done entirely by energy predicted by the fine-tuned scoring function.

| Evaluation | Stage 1 (ListNet) | Stage 2 (pairwise, merged) |
| :--- | :---: | :---: |
| Five-fold CV native-like | 55/131 | 56/113 |
| Full native-like (direct RMSD < 1.5 Å) | 63/131 | 70/131 |
| **Official redocking (BiSyRMSD < 1.5 Å, lDDT-PLI > 0.8)** | **72/131 (55.0%)** | **81/131 (61.8%)** |
| Median BiSyRMSD | 1.28 Å | 1.13 Å |
| Median lDDT-PLI | 0.866 | 0.895 |
| Blind SuCOS > 0.55 | 200/400 | 198/400 |
| Blind median SuCOS | 0.550 | 0.547 |

The stage-2 cross-validation is reported over 113 complexes because 18 fragmented public complexes lack a direct-frame RMSD label; the official evaluation always uses all 131 complexes.

Finally, the merged TxT table was applied to the blind MCS poses, selecting the lowest PoseBusters-valid energy pose for submission 5 without any explicit SuCOS term. This gave 198/400 poses with $\text{SuCOS} > 0.55$ (median 0.547) and 400/400 PoseBusters.

---

## 3. Programs

| Component | Use |
| :--- | :--- |
| **vinardock** | Docking. Still unpublished; binary available at [github.com/arloa/vinardock-skill](https://github.com/arloa/vinardock-skill) |
| **Open Babel** | Custom version, also available at [github.com/arloa/vinardock-skill](https://github.com/arloa/vinardock-skill) |
| **RDKit** | MCS, Morgan fingerprints, 3D SDF generation, graph validation |
| **PoseBusters** | 0.6.5 |
| **OpenStructure** | Official BiSyRMSD and lDDT-PLI scoring |
| **PLIP** | 3.0.1, contact analysis |

---

## 4. Data Use and Caveats

Only public PDB entries, the challenge inputs, and public tools were used. No test-set structure, label, or per-compound score entered any step. The scoring function was refined only against the 131 public complexes and public data; no blind structure, label, or per-compound score was used in training or selection. As an external control, the merged table gave 378/513 redocking successes at 2.0 Å on the PoseBusters/Astex set versus 382/513 for stock 2vinardo, so the improvement is specific to the Zika NS2B–NS3 series.

---

## 5. Results

| Submission | Receptor/Pocket | Pose Rule | Pub Redock | SuCOS > 0.55 | Median SuCOS | Leaderboard Success % |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| **S1** | single 29HN | lowest energy across 20 seeds | 37% | 133/400 | 0.460 | 36.5% |
| **S2** | per-ligand MCS template | top-energy model | 37% | 174/400 | 0.514 | 40.5% |
| **S3** | per-ligand MCS template | SuCOS-based pose selection (0.5 kcal window) | 53% | 203/400 | 0.553 | 51.0% |
| **S4** | per-ligand MCS template | SuCOS-based pose selection with $E - 5 \cdot \text{SuCOS}$ | 65% | 216/400 | 0.566 | 51.0% |
| **S5** | per-ligand MCS template | Energy-based pose, scoring function finetuning | 62% | 198/400 | 0.547 | 51.0% |

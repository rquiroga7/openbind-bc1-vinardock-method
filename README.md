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
* **Filtered structures:** 123 RCSB entries after filtering for non-covalent, protease-orthosteric compounds, removing peptidomimetics, covalent adducts, macrocycles, and receptors with missing residues inside the docking box, and keeping one orthosteric ligand copy per PDB.

### 1.1. Public 123-Complex Benchmark

| Experiment | $n$ | Median BiSyRMSD | Median lDDT-PLI | Both |
| :--- | :---: | :---: | :---: | :---: |
| **Public redock baseline** | 123 | 2.38 Å | 0.777 | 48/123 (39.0%) |
| **MCS leave-one-out** | 123 | 2.56 Å | 0.698 | 41/123 (33.3%) |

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

Since we are using rigid docking, template selection seems to be key. For this second submission, we select the receptor protein for each ligand based on its similarity with the ligands from the 123 public complexes.

* **Template selection:** For every challenge ligand, each of the 123 public templates is compared by maximum common substructure (MCS):
  * Atom comparison: element
  * Bond comparison: bond order
  * Ring matches ring only, complete rings only
  * Ranked by largest atom-count MCS, then bond count, then Morgan Tanimoto.

  The selected template supplies its experimental receptor and a docking box. This is not template transplantation: no template ligand coordinate is copied into the challenge ligand.
* **Box:** A fixed $25 \times 25 \times 25\text{ Å}$ cube centred on the centroid of the template’s MCS-matched ligand atoms. This centre depends only on the template and the MCS mapping, not on the challenge ligand’s input conformer. All template MCS atoms lie inside the cube.
* **Ligand preparation:** Challenge SMILES $\rightarrow$ RDKit ETKDGv3/MMFF 3D SDF $\rightarrow$ Custom Open Babel (which includes a new PDBT format) at pH 7.4.
* **Docking:** Strict `vinardock`: one seed (`42`), 20 conformations, `--exhaustiveness dock`, `2vinardo` scoring, top-energy model only. No multiseed ensemble, no co-folding, no receptor prediction, and no ligand transplantation.
* **Coverage:** Median largest-MCS coverage is 0.825; 369/400 challenge ligands share at least half of their heavy atoms with the selected template. The 123-template leave-one-out selection has median coverage 0.708 ($93/123 \ge 0.5$).
* **SuCOS:** We used SuCOS to predict how similar the docking poses for the compounds included in the blind challenge are to the public complexes. For this second submission, 174/400 poses have $\text{SuCOS} > 0.55$ (median 0.514; 53.8% $\ge 0.50$; 32.8% $\ge 0.60$).

### 2.3. Submission 3 — Energy-Window SuCOS-Based Pose Selection

Next, we attempted to use SuCOS-based pose selection within the poses that resulted in a predicted binding energy window within a $0.5\text{ kcal/mol}$ threshold of the global minimum found. We observed that many complexes in the public 123 dataset had multiple degenerate local minima, and using SuCOS to select the pose within that window—instead of simply the most negative energy—allowed redocking to improve from 48 successes to 68 successes.

### 2.4. Submission 4 — SuCOS-Based Pose Selection ($E - 5 \cdot \text{SuCOS}$)

Next, we attempted to use SuCOS combined with the binding energy predicted by `vinardock` (`2vinardo` scoring function) using the formula:

$$E = E_{\text{vinardock}} - 5 \cdot \text{SuCOS}$$

where $\text{SuCOS} \in [0, 1]$.

### 2.5. Submission 5 — 2Vinardo scoring function refinement

Next, we used the 123 public Zika NS2B–NS3 complexes for which experimental crystal poses were available. For each complex, we compared the experimental ligand pose with the top-1-energy vinardock pose, mapped every ligand and protein atom onto the 24 2vinardo atom types, and accumulated ligand–protein atom-pair distance distributions in short-range, long-range and H-bond-capable bins. This identified which type pairs were over- or under-represented in docked poses relative to experiment—most clearly, several N–O/N–N H-bond pairs were too frequent in docking, while some O–O and O–S pairs were under-represented. We then mapped every unique atom-type pair to the three TxT terms (short-range, long-range and H-bond), giving a 900-parameter vector (300 pairs × 3 terms) that controls the pair-specific scoring corrections.

Because the 2vinardo energy is linear in those TxT terms, we computed analytic per-pose derivatives directly from the pair-distance kernel, rather than using finite differences. Each pose therefore became a feature vector describing how its energy would change under every TxT parameter. We first formulated a differentiable ListNet ranking loss within each complex: native-like poses (direct-frame ligand RMSD < 1.5 Å to the crystal) should receive lower energy than decoy poses, with an L2 penalty and ±20% bounds around the original parameters. This first-stage loss was optimized with bounded BFGS using five-fold complex-level cross-validation; the best settings were temperature 0.5 kcal/mol and regularization λ = 1. The resulting table reached 71/123 official redocking.

A failure analysis of that first stage showed that many remaining failures already had a native-like pose in the default 20-pose pool but ranked it below a decoy. We therefore mined additional seeds, added the new candidates, and retrained the same 900 parameters with a hard-negative pairwise loss: each native-like pose must outrank the best decoy in its complex, rather than all decoys receiving equal weight. The merged table was then evaluated by fresh re-docking of the 123 complexes with five seeds and minimum-energy selection, giving **72/123 official** (median BiSyRMSD 1.18 Å, median lDDT-PLI 0.886). SuCOS is not used for pose selection for this submission. Pose selection is done entirely by energy predicted by the fine-tuned scoring function. Finally, the merged TxT table was applied to the blind MCS poses, selecting the lowest PoseBusters-valid energy pose for submission 5 without any explicit SuCOS term. This gave 198/400 poses with $\text{SuCOS} > 0.55$ (median 0.547) and 400/400 PoseBusters.

| Model | Official /123 | Median BiSyRMSD | Median lDDT-PLI | Blind SuCOS > 0.55 | Blind median SuCOS |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Submission 5** | **72/123 (58.5%)** | **1.18 Å** | **0.886** | **198/400** | **0.547** |
| **Submission 6** | **78/123 (63.4%)** | **1.11 Å** | **0.906** | **201/400** | **0.551** |

### 2.6. Submission 6 — cumulative-pool BFGS refinement

Submission 6 continues from the submission-5 table and repeats BFGS training and fresh docking with a cumulative pose pool. At each iteration:

1. the current scoring function is fitted on the accumulated pose pool;
2. the 123 complexes are re-docked with the fitted table (five seeds, `screen`);
3. the new poses are added to the old pool;
4. the fitted table is evaluated on the old + new pool with OpenStructure.

The sawtooth trajectory increases from the submission-5 fresh-dock baseline of **72/123** to **78/123** and then stagnates: the before/after re-docking counts are 79/78, 78/76, 77/77, 78/78, 78/78 over five iterations. The final table was frozen at **78/123 official**, a +6 success improvement over submission 5 under the same fresh-dock protocol.

For the blind submission, the MCS template/box selection is restricted to the 123 single-copy orthosteric complexes. Two blind compounds that previously matched non-orthosteric templates (`blind_challenge_020`, `blind_challenge_034`) were re-docked into their orthosteric replacements (`7IAN_A1B_B202`, `9RM7_A1J_B202`). The final submission selects the lowest PoseBusters-valid energy pose for each ligand and contains no explicit SuCOS term. It passes 400/400 PoseBusters, 400/400 challenge validation, and 400/400 atom/graph audit, with **201/400 SuCOS > 0.55** (median 0.551).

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

Only public PDB entries, the challenge inputs, and public tools were used. No test-set structure, label, or per-compound score entered any step. The scoring function was refined only against the 123 public complexes and public data; no blind structure, label, or per-compound score was used in training or selection. As an external control, the merged table gave 378/513 redocking successes at 2.0 Å on the PoseBusters/Astex set versus 382/513 for stock 2vinardo, so the improvement is specific to the Zika NS2B–NS3 series.

---

## 5. Results

| Submission | Receptor/Pocket | Pose Rule | Pub Redock | Blind SuCOS > 0.55 | Median Blind SuCOS | Leaderboard Success % |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| **S1** | single 29HN | lowest energy across 20 seeds | 41/123 (33.3%) | 133/400 | 0.460 | 36.5% |
| **S2** | per-ligand MCS template | top-energy model | 41/123 (33.3%) | 174/400 | 0.514 | 40.5% |
| **S3** | per-ligand MCS template | SuCOS-based pose selection (0.5 kcal window) | 68/123 (55.3%) | 203/400 | 0.553 | 51.0% |
| **S4** | per-ligand MCS template | SuCOS-based pose selection with $E - 5 \cdot \text{SuCOS}$ | 68/123 (55.3%) | 216/400 | 0.566 | 51.0% |
| **S5** | per-ligand MCS template | merged two-stage atom-pair scoring refinement | 72/123 (58.5%) | 198/400 | 0.547 | 51.0% |
| **S6** | per-ligand MCS template | cumulative-pool atom-pair BFGS refinement | **78/123 (63.4%)** | **201/400** | **0.551** | ? |

S5 results:
Rank Username Success Rate (%) Submitted  Model Report Link LDDT-PLI (mean) BiSyRMSD (mean) LDDT-LP (mean) Successes PoseBusters Successes LDDT-PLI Successes BiSyRMSD Successes Proprietary Data Open Code
68 Vinardock_team 51 2026-12-11 14:10 UTC link 0.7341  2.9285 0.9626 102 198 118 102 No Yes

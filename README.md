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

### 2.7. Submission 7 — LOO-regime scoring refinement

Submission 7 changes the training regime rather than the docking box. The blind
protocol uses an analogue receptor and a template-centred box, so the scoring
function was fitted on a **5-seed leave-one-out pool** built in exactly that
regime: 123 queries, each docked into its LOO template receptor and 25 Å
MCS-centred box with the S6 table.

The 900 TxT parameters were refitted with a harmonic quadratic restraint around
the original table, in relative units, without a hard 20% cap. The selected fit
has 21 parameters above 10% change and only 1 above 20% (maximum 21.7%).

Fresh LOO re-docking with the fitted table gives **55/123 official** (BiSyRMSD
< 1.5 Å and lDDT-PLI > 0.8), compared with **41/123** for the S6 table on the
same LOO benchmark. The blind set was then re-docked with the same table into
the 123-template boxes. Submission 7 reaches **214/400 SuCOS > 0.55**
(median 0.564) with **400/400 PoseBusters**, 400/400 validator and 400/400
atom/graph audit.

The LOO benchmark is the public proxy that matches the blind deployment regime;
the native-centred 123 redocking result is not used to select submission 7.

### 2.8. Submission 8 — compliant LOO-regime refinement

Submission 7’s harmonic restraint was centred on the S6 table rather than the
original 2vinardo table. Measured against the original table, 71 S7 parameters
exceeded the intended 20% limit even though the S7 fitting report showed only
one. Submission 8 corrects this.

The first S8 candidate projects every S7 parameter into the ±20% box around the
original table. This is fully compliant for the 20% limit (0 parameters above
20%) and gives **56/123 fresh LOO official**, close to S7’s 55/123. The current
S8 work targets ≥55/123 while keeping almost no parameter above 20%; the blind
package was then built from a sparse variant that removes projected changes
below 0.01 in absolute TxT units. The sparse table keeps 222 parameters, has 0
parameters above 20% (214 above 10%), and reaches **56/123 fresh LOO official**.
The blind 400 were re-docked with this table: submission 8 reaches **217/400
SuCOS > 0.55** (median 0.567) with 400/400 PoseBusters, 400/400 validator and
400/400 atom/graph audit.


### 2.9. Submission 9 — top-5 MCS receptors with centred selection

Submission 9 docks each blind ligand into its five best MCS template receptors
and selects one pose by **median-centred vinardock energy**: for each ligand and
template, the median pose energy is subtracted, then the lowest centred energy
across the five templates is chosen. The S7 TxT table is used for every run.

On the fresh top-5 LOO benchmark this reaches **59/123 official** (60 native),
above S7’s 55/123 and S8’s 56/123. The blind package passes 400/400
PoseBusters, 400/400 validator and 400/400 atom/graph audit, and reaches
**207/400 SuCOS > 0.55** (median 0.557). The live leaderboard result is
**56.0%**, so the LOO gain did not translate into a leaderboard gain; S7
remains the best submission at 59.5%.

### 2.10. Submission 10 — multi-task native + SuCOS refinement

Submission 10 trains the scoring function on the top-1 LOO pool with two objectives:
native-pose ranking (BiSyRMSD < 1.5 Å) and SuCOS ranking (poses above 0.70
should outrank low-SuCOS decoys). The harmonic restraint is centered on the
original table with a relative scale floor of 0.1.

The fitted table was then sparsified without retraining: parameters changed by
more than 10% were ablated back to default; accepted changes were midpointed and
tested for full reversal one parameter at a time; a final midpoint scan and
greedy restoration gave pruned4-restored. It changes 124 of 900 parameters (13.8%).

### 2.1. Submission 11 — Refinement based on S10
Submission 11 refines the scoring function on a fresh five-seed top-5 LOO pose pool, 
where each query is docked against its five nearest MCS template receptors; training 
uses within-template native-vs-decoy and SuCOS>0.70 ranking losses, with a harmonic 
restraint centred on S10 at harm=1. Unlike S7–S8, which trained on top-1 LOO, and S9, 
which used the S7 table with top-5 template selection, S11 uses the top-5 pool to 
tune the parameters while keeping single-template, lowest-energy valid pose selection 
for the blind submission. The fitted table was then pruned toward the original 2vinardo 
parameters in four relative-change buckets, with every midpoint/restore trial freshly 
re-docked on both the top-1 LOO and 400-ligand blind pools and accepted only if it 
preserved S11-level performance (top-1 official ≥76/123, blind SuCOS >0.70 ≥110/400). 
The final pruned S11 table has relative L2 distance 11.98% from the original scoring 
function and achieves fresh scores of top-1 LOO 76/123 (77/123 after the final scan), 
top-5 LOO 77/123, PUB redocking 81/123, and blind SuCOS >0.70 112/400.

### 2.1. Submission 12 — Refinement based on S10
Since S11 was unable to improve leaderboard success, we used S10 as the base function, 
but re-preparing cyclic amines as neutral instead of charged, as obabel -p 7.4 prepares
them. Changed to obabel with no "-p" flag.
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

| Submission | Receptor/Pocket | Pose Rule | PUB redock /123 | LOO native /123 | SuCOS >0.70 | Leaderboard |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| **S1** | single 29HN | lowest energy across 20 seeds | 41/123 (33.3%) | — | 29/400 | 36.5% |
| **S2** | per-ligand MCS template | top-energy model | 41/123 (33.3%) | 41/123 (33.3%) | 61/400 | 40.5% |
| **S3** | per-ligand MCS template | SuCOS-based pose selection (0.5 kcal window) | 68/123 (55.3%) | — | 76/400 | 51.0% |
| **S4** | per-ligand MCS template | SuCOS-based pose selection with $E - 5 \cdot \text{SuCOS}$ | 68/123 (55.3%) | — | 76/400 | 51.0% |
| **S5** | per-ligand MCS template | merged two-stage atom-pair scoring refinement | 72/123 (58.5%) | 53/123 (43.1%) | 72/400 | 51.0% |
| **S6** | per-ligand MCS template | cumulative-pool atom-pair BFGS refinement | **78/123 (63.4%)** | 53/123 (43.1%) | 73/400 | 50.5% |
| **S7** | per-ligand MCS template | LOO-regime harmonic TxT refinement | **78/123 (63.4%)** | 55/123 (44.7%) | **92/400** | **59.5%** |
| **S8** | per-ligand MCS template | compliant LOO-regime TxT refinement | 74/123 (60.2%) | 56/123 (45.5%) | 91/400 | 57.5% |
| **S9** | per-ligand MCS template | top-5 templates, median-centred selection | 78/123 (63.4%) | **59/123 (48.0%)** | 77/400 | 56.0% |
| **S10** | per-ligand MCS template | multi-task native + SuCOS TxT refinement (pruned, harm-0.25 reversals) | **79/123 (64.2%)** | 57/123 (46.3%) | **93/400** | 61.0% |
| **S11** | per-ligand MCS template | top-5 LOO multi-task native + scoring refinement (S10-centred, pruned) | **81/123 (65.9%)** | 77/123 (62.6%) | **112/400** | 61.0% |
| **S12** | per-ligand MCS template | S10 pruned scoring function + neutral-amine ligand preparation | 78/123 (63.4%) | 57/123 (46.3%) | 96/400 | 59.0% |
| **S13** | Return to S10

The S1–S4 “Pub Redock” values are pose-selection results on the default 20-pose redock pool (S2 is the MCS leave-one-out docking result). S5–S6 are fresh five-seed re-docking evaluations with the fitted table. The two groups use different protocols and are not directly comparable. S7-S8 move to using LOO public redocking as a success metric for refining scoring function instead of normal re-docking of each ligand on its own receptor. S9 extends this LOO protocol to the top-5 MCS templates with median-centred pose selection while keeping the S7 table, but did not produce positive results. S10 trains a multi-task native + SuCOS scoring function on the top-1 LOO pool, wiwth harmonic restraints to avoid overfitting, while optimizing public redocking (79/123), LOO redocking (57/123), and fresh blind SuCOS >0.70 (93/400) as measured against public ligands.

# openbind-bc1-vinardock-method
Zika virus NS2B–NS3 protease OpenBind Challenge · Vinardock docking based structure-prediction track
Contact
mvillarreal@unc.edu.ar rquiroga@unc.edu.ar

OpenBind Blind Challenge 1 — Method Report
Zika virus NS2B–NS3 protease · structure-prediction track

This report covers our Vinardock-based submissions. Both are pure docking: no protein structure prediction, no co-folding and no template transplantation. Vinardock is a new docking software based on autodock vina, but with major improvements to both scoring function and search algorithm, which results in improved docking and scoring capabilities, as well as a 100-400x speedup compared to Vina or gnina.

Since Vinardock has flexible protein sidechain capabilities but which are not exhaustively tested yet, we proceeded to use Vinardock in a rigid protein - flexible ligand manner. We started by gathering the public Zika virus NS2B–NS3 protease with ligand presence from the PDB.

1. Target, inputs and public data
Target: Zika virus NS2B–NS3 protease, NS2B cofactor (chain A) and NS3 protease domain (chain B), with one LIG residue.
Reference frame: apo structure 29HN.
Challenge ligands: 400 blinded SMILES, 9–36 heavy atoms, median 23.
Public structures: 294 RCSB entries from a Zika NS2B–NS3 full-text search
*Filtered structures: 131 RCSB entries after filtering non-covalent, protease-orthosteric compounds, removing peptidomimetics, covalent adducts, macrocycles and receptors with missing residues inside the docking box.
1.1. Public 131-complex benchmark
Experiment	n	Median BiSyRMSD	Median lDDT-PLI	Both
Public redock baseline	131	2.48 Å	0.735	49/131 (37.4%)
MCS leave-one-out	131	2.75 Å	0.660	41/131 (31.3%)
The redock baseline uses each query’s own crystal receptor and box. The MCS leave-one-out uses a different template receptor and one seed. Success is low for the backtest redocking. Scoring function seems to produce some false-positive minima which are different to the experimental ligand structures.

2. Submission 1 — single-receptor docking with energy selection
Receptor and box. One receptor only: 29HN, chains A/B. The box is the 7HS dipeptide from 5H6V superposed onto 29HN with autobox 8 Å: centre = (13.0785, 17.0475, 14.138) size = (22.607, 21.249, 28.640) Å

Docking. vinardock static build, standard PSO-MC recipe, --conformations 20, 20 independent seeds. Each run contributes its pose 1, which is the lowest-energy conformer of that run.

Pose rule. Strict energy selection: take the lowest-energy pose across the 20 per-seed minima.

Validation. PoseBusters 398/400

Leaderboard result. 36.5% successes

2.1. Submission 2 — MCS-selected receptor and pocket
Since we are using rigid docking, template selection seems to be key. For this second submission, we will select the receptor protein for each ligand based on its similarity with the ligands from the 131 public complexes. Template selection. For every challenge ligand, each of the 131 public templates is compared by maximum common substructure:

atom comparison: element;
bond comparison: bond order;
ring matches ring only, complete rings only;
rank by largest atom-count MCS, then bond count, then Morgan Tanimoto.
The selected template supplies its experimental receptor and a docking box. This is not template transplantation: no template ligand coordinate is copied into the challenge ligand.

Box. A fixed 25 × 25 × 25 Å cube centred on the centroid of the template’s MCS-matched ligand atoms. This centre depends only on the template and the MCS mapping, not on the challenge ligand’s input conformer. All template MCS atoms lie inside the cube.

Ligand preparation. Challenge SMILES → RDKit ETKDGv3/MMFF 3D SDF → Custom Open Babel which includes new PDBT format, at pH 7.4.

Docking. Strict vinardock: one seed (42), 20 conformations, --exhaustiveness dock, 2vinardo scoring, top-energy model only. No multiseed ensemble, no co-folding, no receptor prediction, no ligand transplantation.

Coverage. Median largest-MCS coverage is 0.825; 369/400 challenge ligands share at least half of their heavy atoms with the selected template. The 131-template leave-one-out selection has median coverage 0.708 (100/131 ≥ 0.5).

SuCOS. We used SuCOS as a way to predict how similar the docking poses for the compounds included in the blind challenge are to the public complexes. For this second submission, 174/400 poses have SuCOS > 0.55 (median 0.514; 215/400 ≥ 0.50; 131/400 ≥ 0.60).

2.2. Submission 3 — E window SuCOS based pose selection
Next, we attempted to use SuCOS based pose selection within the poses that resulted in a predicted binding energy window
within a 0.5kcal/mol threshold of the global minima found. We observed that many complexes in the public 131 dataset had multiple degenerate local minima, and using SuCOS to select the pose within that window, instead of simply the most negative energy allowed redocking to improve from 49 successes to 69 successes.

2.3. Submission 4 — SuCOS based pose selection, E- 5*SuCOS
Next, we attempted to use SuCOS combined with the binding energy predicted by vinardock (2vinardo scoring function) using a formula, 
E= vinardock_energy - 5 * SuCOS (0-1 values). 

3. Results
3.1. SuCOS comparison
Runs n’ Poses-style SuCOS accepts two different ligands by comparing shape and pharmacophore features. We use the sucos_protein variant: both ligands stay in the 29HN frame and no ligand alignment is performed. The reference is the top-MCS template crystal pose.

Pose set	Median SuCOS	SuCOS > 0.55	SuCOS ≥ 0.5	SuCOS ≥ 0.6
Submission 1, energy selected	0.460	133/400	170/400	91/400
Submission 2, MCS energy selected	0.514	174/400	215/400	131/400
The MCS submission has 41 more poses above 0.55. The gain is in template shape/pharmacophore agreement. This is predicted to improve submission 2 leaderboard position respect to submission 1.

4. Programs
Component	Use
vinardock	docking. Still unpublished, binary available at https://github.com/arloa/vinardock-skill
Open Babel	our version is also available at https://github.com/arloa/vinardock-skill
RDKit	MCS, Morgan fingerprints, 3D SDF generation, graph validation
PoseBusters	0.6.5
OpenStructure	official BiSyRMSD and lDDT-PLI scoring
PLIP	3.0.1, contact analysis
5. Data use and caveats
Only public PDB entries, the challenge inputs and public tools were used. No test-set structure, label or per-compound score entered any step. Our scoring function was not re-trained or refined for this challenge.

6. Summary
Submission	| Receptor/pocket	Pose rule|	pub redock | SuCOS > 0.55 |	Median SuCOS	|  Leaderboard Success %
Submission 1|	single 29HN	lowest energy across 20 seeds| 39% |	133/400 |	0.460 |	36.5%
Submission 2|	per-ligand MCS template	top-energy model | 49% |	174/400 |	0.514 |	40.5%
Submission 3|	SuCOS based pose selection 0.5kcal window| 69% |  203/400 |	0.553 |	51.0%
Submission 4|	SuCOS based pose selection with E-5*SuCOS| 85% |  216/400 |	0.566 |	?

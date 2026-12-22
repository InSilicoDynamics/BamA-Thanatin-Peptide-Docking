# Swiss-Model Homology Loop Modeling & Targeted Peptide Docking of Thanatin to BamA

This project showcases an advanced structural biology workflow: resolving an experimentally unresolved flexible loop on a transmembrane protein using homology modeling, verifying the quality of the model, and solving a severe steric clash (repulsion) issue during peptide-protein molecular docking.

---

## 1. Project Background: Transmembrane Protein & Peptide Targeting

* **Receptor:** **BamA** (PDB: **7NRE**), the outer membrane beta-barrel assembly machinery protein of Gram-negative bacteria, representing an urgent target for novel antibiotics.
* **Ligand:** **Thanatin** (PDB: **6AFQ**), a 21-amino-acid insect-derived antimicrobial peptide targeting Gram-negative outer membrane assembly.

### The Missing Loop Problem
In the experimental structure of BamA (7NRE), a highly flexible extracellular loop spanning residues **679 to 697 (19 residues)** was crystallographically unresolved. For accurate docking, this loop must be structurally modeled.

---

## 2. Methodology & In Silico Pipeline

### Phase 1: Loop Homology Modeling
* **Homology Model:** **Swiss-Model** was utilized to perform template-based homology modeling of the 19-residue unresolved loop.
* **Refinement:** Standard crystallization ligands (detergents, magnesium ions) were removed.
* **Protonation:** All-atom protonation was conducted using the Duke University **MolProbity** suite to add and optimize hydrogen positions, yielding `Swiss-Model_cleanFH.pdb`.

### Phase 2: Quality Control (Model Validation)
We conducted a comprehensive geometric analysis of the reconstructed loop model.

* **Clashscore (0.34) — 99th Percentile:** Almost zero steric overlap/clash among the atoms of the newly modeled loop.
* **Ramachandran Plot (%96.37 Favored, %0.52 Outliers):** High conformational accuracy. Outliers are well below the critical $2\%$ threshold, indicating highly realistic peptide backbone configurations.
* **Rotamer Analysis (%98.15 Favored, %0.00 Poor Rotamers):** All side-chain orientations are positioned in their lowest energy states.
* **MolProbity Score (0.87) — 100th Percentile:** Equates the homology model's geometric quality to a high-resolution crystal structure.

---

## 3. Resolving the Docking Repulsion Hata (Steric Clash Optimization)

Peptide docking represents a major computational challenge due to the massive conformational search space (72 rotatable bonds for Thanatin).

### The Initial Failure (Small Grid Box Grid Lock)
* **Initial Setup:** Targeted docking was set up using a tight grid box of $22 \times 22 \times 22$ Å centered at the native Darobactin binding site.
* **Outcome:** The docking calculation produced a **positive binding affinity of +6.46 kcal/mol** (thermodynamically unstable).
* **Energy Term Analysis (`--score_only`):**
  * **Repulsion (Steric Clash):** **81.59**
  * **Gauss 2 (Close Contact VDW):** **3999.40**
* **Root Cause Analysis:** The tight search space and limited rotatable configurations forced the large peptide ligand to overlap with the protein atoms, resulting in massive steric clashes (high repulsion energy) instead of docking into the binding groove.

### The Solution: Grid Space & Search Optimization
To solve this, we expanded the search parameters:
1. **Grid Box Expansion:** Expanded to $40 \times 40 \times 40$ Å to encompass the entire binding groove and allow the peptide to rotate and fit.
2. **Search Depth Boost:** Increased **exhaustiveness from 8 to 16** to allow deep exploration of the large degrees of freedom.

---

## 4. Final Optimized Docking Results

The optimized parameters successfully resolved all steric clashes, yielding a highly stable binding mode.

| Mode | Affinity (kcal/mol) | RMSD Lower Bound (Å) | RMSD Upper Bound (Å) |
|:---:|:---:|:---:|:---:|
| **1** | **-8.4** | 0.000 | 0.000 |
| 2 | -8.1 | 3.037 | 9.282 |
| 3 | -8.1 | 1.373 | 2.384 |
| 4 | -8.0 | 3.300 | 11.429 |

* **Binding Affinity:** A highly stable top pose of **-8.4 kcal/mol** was achieved. For large peptide ligands, values below $-8.0$ kcal/mol demonstrate highly favorable intermolecular interactions (hydrophobic pocket fits and hydrogen bonds).
* **Structural Clustering:** The close proximity of Mode 1, 2, and 3 energies (-8.4 to -8.1 kcal/mol) with low RMSD values (1.37 Å) confirms successful convergence on a true global energy minimum.

---

## 5. Visual Snapshots of the Protocol

### Steric Clash (Initial Docking Failure)
![Steric Clash Pymol](images/Çakışma_Pymol.png)
*Figure 1: Visual inspection in PyMOL showing peptide atom overlapping directly with the BamA beta-barrel wall, causing extreme repulsion.*

### Final Optimized Binding Mode
![Optimized Output](images/Output.png)
*Figure 2: The final conformation of the Thanatin peptide (colored mesh) bound stably inside the target binding pocket of the BamA receptor.*


## Structural Validation & Renders

### 1. Repaired BamA - Thanatin Docking Pose
![Docking Pose](assets/bama_render.png)

### 2. Ramachandran Plot (Swiss-Model Validation)
![Ramachandran Plot](assets/ramachandran.png)

---

[inSilico Dynamics: molecular docking service](https://insilico-dynamics.com/molecular-docking/)

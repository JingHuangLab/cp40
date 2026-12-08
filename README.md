# CP40: Benchmark Dataset and AlphaFold 3 Input Strategies for Protein–Cyclic Peptide Complex Modeling

This repository accompanies the manuscript:

> **Closing the Loop: Enabling Cyclization in AlphaFold 3 for Protein–Cyclic Peptide Complex Modeling**  
> Kunying Niu, Rui Zhan, You Xu, and Jing Huang\*  
> \*Corresponding author: Jing Huang (`huangjing@westlake.edu.cn`)

---

## Overview

In this work, we introduce *cp40*, a post-cutoff benchmark dataset of **40** experimentally resolved protein–cyclic peptide complex structures spanning diverse cyclization chemistries, and systematically evaluate five training-free AF3 modeling strategies (**Naive**, **SMILES**, **Cyclic Offset**, **Cyclic Template**, and **Cyclic Bond**).

This repository provides:
1. The cleaned, processed experimental benchmark structures (`cp40/`).
2. Ready-to-use AF3 input files generated for the cyclization modeling strategies (`SMILES/`, `cyclic_template/`, and `cyclic_bond/`), along with custom Chemical Component Dictionary (CCD) definitions (`cyclic_bond/userCCD/`). (To keep the repository size compact, all protein target MSAs and templates have been omitted from the input JSON files; please Run the standard AlphaFold 3 data pipeline on the target protein chain to generate its MSA and structural templates, using a template release-date cutoff of **`2021-09-30`**. Only the cyclic peptide structural template is retained for reproducibility.)

---

## Repository Structure

```text
cp40/
├── cp40/                                                 # 40 processed experimental protein–cyclic peptide complexes
│   └── <pdb>_processed_target_cyclic.cif
├── SMILES/                                               # AF3 inputs for the SMILES strategy (40 complexes)
│   └── <pdb>/
│       └── fold_input.json
├── cyclic_template/                                      # AF3 inputs for the Cyclic Template strategy (40 complexes)
│   └── <pdb>/
│       ├── <pdb>_data.json                               # AF3 input JSON (references the cyclic peptide template)
│       ├── <pdb>_template_smiles_chain_<chain>_atomworks.cif  # Custom cyclic peptide structural template
│       └── combined_ccd.cif                              # Combined custom CCD definitions 
├── cyclic_bond/                                          # AF3 inputs for the Cyclic Bond strategy (40 complexes)
│   ├── <pdb>/
│   │   ├── <pdb>_data.json                               # AF3 input JSON with explicit bondedAtomPairs
│   │   └── combined_ccd.cif                              # Combined custom CCD definitions
│   └── userCCD/                                          # custom CCD .cif files accounting for cyclization chemistry
│       └── <CCD_ID>.cif
└── README.md
```

---

## Benchmark Dataset (`cp40/`)

`cp40/` contains **40** processed experimental protein–cyclic peptide complex structures in mmCIF format (`<pdb>_processed_target_cyclic.cif`), curated from PDB entries released after the AlphaFold 3 training cutoff (**September 30, 2021**). Complexes with incomplete atomic coordinates or multi-interface/multi-target peptide interactions were excluded to focus on single-target recognition.

The dataset spans four cyclization categories:
- **Head[bb]–Tail[bb]**: Head-to-tail backbone cyclization (3 complexes).
- **Mid[sc]–Head/Tail[bb]**: Side-chain-to-backbone cyclization.
- **Mid[sc]–Mid[sc]**: Side-chain-to-side-chain cyclization (including stapled α-helical peptides / helicons and ACE-containing closures).
- **Linker**: Linker-mediated cyclization through rigid chemical scaffolds (e.g., bicyclic peptides).

---

## Modeling Strategies & Generated Inputs

The strategy directories contain AF3 input files generated according to each representation:

- **`SMILES/` (SMILES Strategy)**:  
  Represents the entire cyclic peptide directly as a SMILES-defined small-molecule ligand with explicit stereochemical annotations (`@` chirality descriptors) alongside the polymer target protein.

- **`cyclic_template/` (Cyclic Template Strategy)**:  
  A two-stage transfer strategy in which the cyclic peptide conformation predicted by the SMILES strategy is mapped back to residue-level atom ordering via subgraph isomorphism and supplied as a custom single-chain structural template for a residue-based AF3 prediction.

- **`cyclic_bond/` (Cyclic Bond Strategy)**:  
  A hybrid input representation that encodes cyclization-site residues and chemical crosslinkers as ligand-like chemical components while retaining polymer representation for the remainder of the peptide. Cyclization linkages are explicitly specified as bonded atom pairs (`bondedAtomPairs`). Because AF3 does not natively account for atom additions/removals during cyclization reactions, `cyclic_bond/userCCD/` and per-complex `combined_ccd.cif` files provide customized CCD definitions with exact atom types and bonding patterns.

---

## Citation

If you use the CP40 dataset or these AF3 input strategies in your research, please cite:

```bibtex
@article{
  title={Closing the Loop: Enabling Cyclization in AlphaFold 3 for Protein--Cyclic Peptide Complex Modeling},
  author={Niu, Kunying and Zhan, Rui and Xu, You and Huang, Jing},
  year={2026}
}
```
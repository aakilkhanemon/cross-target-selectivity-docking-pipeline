# Wakame ACE-1 / ACE-2 Cross-Target Docking Pipeline

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](environment.yml)
[![Docking Engine: AutoDock4Zn](https://img.shields.io/badge/Docking-AutoDock4Zn-green.svg)](external_tools/README.md)

A reproducible computational drug-discovery pipeline evaluating **20 *Undaria pinnatifida* (Wakame) bioactives** (including stereochemically validated all-L short peptides and polyunsaturated fatty acids such as EPA and DHA) alongside **5 reference controls** across human **ACE-1 C-domain**, **ACE-1 N-domain**, and counter-target **ACE-2**.

<p align="center">
  <img src="assests/Architectural_workflow.png" alt="Cross-Target Docking Pipeline
" width="850">
</p>

---

## Executive Overview & Multi-Tiered Workflow

This repository organizes cross-target structure-based screening around target-specific metalloproteinase biology, tetrahedral zinc parameterization (`TZ` pseudo-atoms and `AD4Zn.DAT`), and strict validation gates:

1. **Ligand Curation & AI-ADMET Gatekeeping:** Standardizes all-L peptides (`VY`, `FY`, `IW`, `YH`, `KY`, `AW`, `VW`, `AIYK`), fatty acids (`EPA`, `DHA`), remaining Wakame bioactives, and controls at physiological pH 7.4, filtering candidates via ADMET pharmacokinetic and toxicity criteria before structure-based docking.
2. **Target-Engineered Receptor Preparation:** Retains Chain A, the catalytic $\text{Zn}^{2+}$ triad (`HEXXH+E`), and target-specific chloride ions, while stripping waters and glycans and anchoring `TZ` pseudo-atoms via `zinc_pseudo`.py.
3. **Site-Specific AutoDock4Zn Docking & Redocking Validation:** Generates `60 × 60 × 60` (`0.375 Å` spacing) grids centered on each active site and requires native co-crystal redocking heavy-atom $\text{RMSD} \le 2.0\text{ \AA}$ prior to interpreting bioactive poses.
4. **Rescoring, Induced-Fit Docking & MD/MM-GBSA Refinement:** Supports downstream `GNINA` 3D-CNN pose rescoring, induced-fit docking (IFD) to capture pocket plasticity and ACE-2 subdomain hinge closure (~16°), and explicit-solvent molecular dynamics (MD) with MM/GBSA and MM/PBSA free-energy refinement.

---

## Repository Directory Map

```text
wakame-ace-selectivity-docking/
├── .github/
│   └── workflows/
│       └── validate-repo.yml           # Checks YAML configs, script syntax, and summary CSV headers
├── config/
│   ├── targets.yaml                    # Receptor PDB IDs, grid centers, box dimensions, CL rules, triads
│   └── ligands.yaml                    # 20 Wakame bioactives + 5 controls (IDs, SMILES, protonation notes)
├── data/
│   ├── raw/
│   │   ├── receptors/                  # Original RCSB structures
│   │   └── ligands/                    # Source SDF/MOL2 files and co-crystal ligands (LPR, XX5)
│   └── processed/
│       ├── receptors/                  # Cleaned Chain A PDBs, prepared PDBQTs, and *_tz.pdbqt files
│       └── ligands/                    # Prepared pH 7.4 MOL2 and ligand PDBQT files
├── external_tools/
│   ├── README.md                       # Upstream provenance, version notes, and license attribution
│   ├── AD4Zn.DAT                       # AutoDock4Zn zinc-coordination parameter file
│   ├── zinc_pseudo.py                  # Adds tetrahedral TZ pseudo-atoms to receptor PDBQTs
│   ├── prepare_gpf4zn.py               # Generates zinc-aware grid parameter files (.gpf)
│   ├── prepare_gpf.py                  # Standard GPF helper script
│   ├── prepare_receptor4.py            # MGLTools receptor preparation utility
│   ├── prepare_ligand4.py              # MGLTools ligand preparation utility
│   └── prepare_dpf42.py                # MGLTools AutoDock4.2 DPF generator
├── scripts/
│   ├── 01_clean_receptors.py           # Extracts Chain A, strips waters/glycans, applies target CL rules
│   ├── 02_prepare_ligands.py           # Validates stereochemistry/protonation and exports batch inputs
│   ├── 03_run_windows_batch.bat        # Windows CMD runner for receptor/ligand prep, autogrid4, autodock4
│   ├── 04_run_linux_colab.sh           # Linux / Google Colab shell execution script
│   ├── 05_validate_redocking.py        # Computes heavy-atom RMSD for redocked LPR and XX5 poses
│   ├── 06_parse_dlg_results.py         # Parses .dlg logs into binding energies, cluster stats, and Zn contacts
│   └── 07_analyze_subsite_contacts.py  # Maps ligand contacts across S2', S1', S1, and S2 residues
├── notebooks/
│   ├── 01_redocking_validation.ipynb   # Verifies RMSD <= 2.0 A gatekeeper across all three targets
│   ├── 02_cross_target_selectivity.ipynb # Compares C-domain, N-domain, and ACE-2 off-target profiles
│   └── 03_publication_figures.ipynb    # Generates summary figures and structural visualization scripts
├── results/
│   ├── grids/                          # .gpf and .glg files (large .map files ignored via .gitignore)
│   ├── docking_logs/                   # Target subfolders with .dpf and .dlg logs
│   ├── summary_tables/
│   │   ├── redocking_rmsd.csv
│   │   ├── binding_energies_master.csv
│   │   └── subsite_interaction_matrix.csv
│   └── figures/                        # Exported plots and structural figures
├── .gitignore                          # Ignores *.map, *.maps.fld, temporary files, and cache folders
├── environment.yml                     # Python/Conda environment for analysis and cheminformatics scripts
├── CITATION.cff                        # Citation metadata for GitHub and Zenodo archiving
├── LICENSE                             # Repository code license
└── README.md                           # Project documentation and workflow guide

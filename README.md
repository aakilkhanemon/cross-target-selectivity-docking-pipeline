# cross-target-selectivity-docking-pipeline

Directory:

wakame-ace-selectivity-docking/
├── .github/
│   └── workflows/
│       └── lint-and-validate.yml       # CI check verifying YAML configs, Python scripts & CSV schemas
├── config/
│   ├── targets.yaml                    # PDB IDs, grid centers, box sizes, retained CL ions, catalytic triads
│   └── ligands.yaml                    # 20 Wakame bioactives + 5 controls (CIDs, SMILES, protonation state)
├── data/
│   ├── raw/
│   │   ├── receptors/                  # Original RCSB PDB downloads (1O86.pdb, 2C6N.pdb, 1R4L.pdb)
│   │   └── ligands/                    # Source SDF/MOL2 files & reference co-crystal ligands (LPR, XX5)
│   └── processed/
│       ├── receptors/                  # Cleaned Chain A PDBs, base PDBQTs, and _tz.pdbqt files
│       └── ligands/                    # pH 7.4 protonated MOL2 and prepared PDBQT files
├── external_tools/
│   ├── README.md                       # Provenance, citations, and versions for AutoDock4Zn & MGLTools scripts
│   ├── AD4Zn.DAT                       # Zinc-coordination parameter file
│   ├── zinc_pseudo.py                  # Tetrahedral TZ pseudo-atom generator
│   └── prepare_gpf4zn.py               # Zinc-aware GPF generator
├── scripts/
│   ├── 01_clean_receptors.py           # Chain A extraction, water/glycan stripping, target-specific CL retention
│   ├── 02_prepare_ligands.py           # Stereochemical & pH 7.4 validation (all-L peptides, PUFAs, controls)
│   ├── 03_run_windows_batch.bat        # Automated Windows CLI runner (prepare_receptor4 -> autogrid4 -> autodock4)
│   ├── 04_run_linux_colab.sh           # Parallel Linux/Colab runner for high-throughput execution
│   ├── 05_validate_redocking.py        # Heavy-atom RMSD calculation against native LPR and XX5 poses
│   ├── 06_parse_dlg_results.py         # Extracts lowest binding energy, cluster size, Ki, and TZ/ZN distances
│   └── 07_analyze_subsite_contacts.py  # Automated contact mapping (S2', S1', S1, S2, Glu403 vs Arg381, Arg273)
├── notebooks/
│   ├── 01_redocking_validation.ipynb   # Visual & statistical check of RMSD <= 2.0 A gatekeeper
│   ├── 02_cross_target_selectivity.ipynb # C- vs N-domain selectivity & ACE-2 off-target heatmaps
│   └── 03_publication_figures.ipynb    # High-DPI matplotlib/seaborn plots & PyMOL/ChimeraX render scripts
├── results/
│   ├── grids/                          # .gpf and .glg logs (ignore heavy .map files via .gitignore!)
│   ├── docking_logs/                   # Organized by target: 1O86/, 2C6N/, 1R4L/ (.dpf and .dlg files)
│   ├── summary_tables/
│   │   ├── redocking_rmsd.csv
│   │   ├── binding_energies_master.csv
│   │   └── subsite_interaction_matrix.csv
│   └── figures/                        # Publication-ready PNG/SVG/PDF charts
├── .gitignore                          # Excludes massive .map files, __pycache__, .DS_Store, temp files
├── environment.yml                     # Conda/Python environment (RDKit, MDAnalysis, Biopython, pandas, seaborn)
├── CITATION.cff                        # Machine-readable citation metadata for Zenodo DOI archiving
├── LICENSE                             # MIT (for code) / CC-BY-4.0 (for data)
└── README.md                           # Master documentation

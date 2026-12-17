# 5HT1A-cation-regulation-supplementary

Official data repository for *"Cation-Mediated Regulation of the Conformational Landscape Underlying Constitutive Activity in the Human 5-HT1A Receptor"* (Gardi, Massaccesi, Galeazzi).

Contains GROMACS run input files (`.tpr`) and final simulation structures (`.gro`) for all active- and inactive-state systems and replicas, alongside trajectory analysis and interaction energy profiles (`.xvg`) for the most representative systems.

---

This repository includes: 
* **Initial modeled structures (.pdb)**: starting structural models of the human 5-HT1A receptor used to set up the simulations.
* **Simulation input files (.tpr)**: GROMACS run input files for all simulated active- and inactive-state systems and independent replicas.
* **Final coordinate files (.gro)**: final simulation structures for all active- and inactive-state systems across all investigated conditions and replicas.
* **Trajectory analysis and interaction energy profiles (.xvg)**: analysis datasets for the **most representative systems**, including:
  - Interaction energy: short-range ion–receptor interaction energy profiles (Coul-SR / LJ-SR).
  - Ion–binding site distance: minimum distance between cations and the serotonin orthosteric binding site (Asp116 (3.32)/Cys120 (3.36)).
  - Inter-helical distance: TM3–TM6 separation (Arg134 (3.50)–Glu340 (6.30) Cα–Cα distance).
  - Microswitch dihedrals: side-chain χ1 and χ2 dihedral angles of Trp358 (6.48).
  - Receptor stability and flexibility: receptor RMSD, transmembrane (TM) bundle and per-helix RMSDs, per-residue receptor RMSF and radius of gyration (Rg).

---

## Contact

For any questions regarding these files, please contact the corresponding author:
* **Roberta Galeazzi**: `r.galeazzi@univpm.it`

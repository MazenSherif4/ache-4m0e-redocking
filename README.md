# Acetylcholinesterase (4M0E) — redocking validation and ligand poses

Docking study against human acetylcholinesterase (AChE, PDB **4M0E**): protocol validation by
redocking the co-crystallised ligand, followed by docking of candidate ligands, with binding-mode
figures for the best-scoring poses.

## Why redocking comes first

Before any candidate ligand is docked, the co-crystallised ligand of 4M0E is removed and docked back
into the same site. If the recovered pose reproduces the crystallographic pose, the search box, the
sampling settings and the scoring function are shown to be adequate *for this target*. Scores for new
ligands are only interpretable once that control passes. The redocking figures in this repository are
that evidence.

## Contents

| Path | Contents |
| --- | --- |
| `docking_files/ache/config.txt` | Search box and exhaustiveness used for all runs |
| `docking_files/ache/best_redocked_pose_1.sdf` | Redocked pose of the 4M0E co-ligand (validation control) |
| `docking_files/ache/best_pose_s9.sdf`, `best_pose_s10.sdf` | Best-scoring poses of candidates S9 and S10 |
| `docking_files/ache/best_poses_library.zip` | Best pose per screened ligand |
| `docking_files/ache/Images/Redocking/` | Crystallographic vs redocked pose, 2D/3D interaction maps, H-bond views |
| `docking_files/ache/Images/s9/`, `Images/s10/` | Binding-mode and H-bond figures for S9 and S10 |

`.dsv` files are Discovery Studio Visualizer sessions; the corresponding `.png` files show the same
views and need no licensed software to inspect.

## Target

| | |
| --- | --- |
| Protein | Acetylcholinesterase (AChE) |
| Structure | [PDB 4M0E](https://www.rcsb.org/structure/4M0E) |
| Engine | GNINA (Vina-style sampling + CNN rescoring) |
| Validation | Redocking of the co-crystallised ligand |

## To reproduce

1. Download 4M0E from the RCSB PDB and prepare the receptor (remove waters and the co-ligand, add hydrogens, assign charges).
2. Use the box parameters in `config.txt`.
3. Redock the co-ligand first and confirm the pose before docking anything else.
4. Dock the candidate ligands and compare against the poses deposited here.

## Reported values

Docking scores and RMSD values for the redocking control and for each candidate are to be added to
this README as a table. Scores without the accompanying RMSD control are not reported here by design.

## Licence

See `LICENSE`. Structural data derived from the PDB remains subject to the PDB's terms of use.

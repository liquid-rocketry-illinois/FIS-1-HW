# FIS-1-HW: Fluids and Internal Structures

The hardware design repository for the Fluids and Internal Structures team for the 2026-2027 school year. It holds PCB projects, shared ECAD libraries, and templates for new designs. Designs are in ECAD of either Altium Designer and KiCad.


## Repository layout

| Path | Contents |
|---|---|
| `pcb/<project>/` | One folder per board, e.g. `pcb/elec-p-002/` |
| `libraries/altium/` | Shared Altium symbols, footprints, sheet templates, 3D models, and datasheets (`lri_lib.LibPkg`) |
| `libraries/kicad/` | Shared KiCad symbols, footprints, 3D models, and datasheets |
| `templates/altium_pc104/` | Altium project template for a PC/104-form-factor board |
| `templates/kicad_pc104/` | KiCad project template for a PC/104-form-factor board |
| `.github/` | Code owners and the pull request template |


## Software

- **Altium Designer** 
- **KiCad 10.0**
- **Git**
- **Git LFS** (Altium files are binary and are stored in [Git LFS](https://git-lfs.com/))


## Setting Up

1. Install Git and Git LFS, then clone the repository and run `git lfs install`.
2. Read [CONTRIBUTING.md](CONTRIBUTING.md) before making changes. It covers branching, the file-locking rules for Altium files, how to start a board from a template, how to add parts to the shared library, and how to open a pull request.

Two rules to know up front:
- Never commit directly to `main`. Use a branch and a pull request.
- Lock an Altium file (`git lfs lock <file>`) before you edit it, because Git cannot merge binary files.


## Starting a new board

Copy an entire template folder from `templates/` into `pcb/<new-project>/`, rename it, and follow the steps in [CONTRIBUTING.md](CONTRIBUTING.md#starting-a-new-board-from-a-template). Use the shared libraries in `libraries/` rather than keeping a private copy per board.


## Libraries

Shared parts live in `libraries/altium/` and `libraries/kicad/`. New parts go in through a personal staging file and a reviewed pull request, not by editing the shared library files directly. Changes under `libraries/` and `templates/` need approval from the electronics leads (see `.github/CODEOWNERS`).


## Contact

Questions about the hardware or the repo workflow: ask the electronics leads.

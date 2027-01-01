# Contributing to FIS-1-HW

This repo holds the hardware designs (Altium and KiCad), shared ECAD libraries, and project templates for FIS-1. This guide covers how to get set up, make changes, and get them reviewed.

## Repo layout

| Path | Contents | Reviewed by |
|---|---|---|
| `pcb/<project>/` | One folder per board (e.g. `pcb/elec-p-002/`) | Open: any reviewer |
| `libraries/altium/` | Shared Altium symbols, footprints, 3D models, datasheets | Electronics leads |
| `libraries/kicad/` | Shared KiCad symbols, footprints, 3D models, datasheets | Electronics leads |
| `templates/` | Starting points for new boards | Electronics leads |

Ownership is defined in `.github/CODEOWNERS`.

## The rules that matter most

1. **Never commit directly to `main`.** Work on a branch and open a pull request.
2. **Close Altium / KiCad before running any git command** that changes your working files (`pull`, `checkout`, `merge`).
3. **Lock an Altium file before you edit it.** Altium files are binary, and Git cannot merge them. See [Locking](#locking-altium-files).
4. **Never commit generated folders** (`History/`, `Project Logs for*/`, `Project Outputs for*/`, `__Previews/`). `.gitignore` covers them. If `git status` shows one, stop and ask.

## 1. One-time setup

Install [Git](https://git-scm.com/) and [Git LFS](https://git-lfs.com/). Then:

```bash
git lfs install
git clone https://github.com/liquid-rocketry-illinois/FIS-1-HW.git
cd FIS-1-HW
git config lfs.https://github.com/liquid-rocketry-illinois/FIS-1-HW.git/info/lfs.locksverify true
```

The last line makes `git push` refuse changes to files someone else has locked.

**Authentication:** GitHub does not accept account passwords over HTTPS. Git for Windows ships with Git Credential Manager, which opens a browser login the first time. Otherwise, create a personal access token (GitHub > Settings > Developer settings) and use it as the password. SSH also works if you have a key set up:

```bash
git clone git@github.com:liquid-rocketry-illinois/FIS-1-HW.git
```

## 2. Start a task

Do this for every new task, with Altium and KiCad closed.

```bash
git checkout main
git pull origin main
git checkout -b <branch-name>
```

Name the branch after your netID and the task, e.g. `jsmith-adc-front-end`.

## 3. Make your changes

### Locking Altium files

These file types are stored in Git LFS and are **lockable**: `.SchLib`, `.PcbLib`, `.IntLib`, `.SchDoc`, `.PcbDoc`, `.SchDot`. Lockable files are read-only until you lock them, so Altium cannot save over one you have not locked.

```bash
git lfs lock "pcb/elec-p-002/1_masterconnections.SchDoc"   # before editing
git lfs locks                                              # see who holds what
git lfs unlock "<path>"                                    # after your PR is merged
```

**Hold the lock until your pull request is merged**, not just until you push. If you release it early, someone else can lock the file on `main`, edit an older version, and their work will collide with yours. If you stop working on a task, unlock anything you are not using.

If a file is locked by someone else, ask them or a lead. Do not make it writable to get around the lock. Leads can release a stale lock with `git lfs unlock --force`.

The text-based files (`.PrjPcb`, `.BomDoc`, `.LibPkg`, KiCad files) do not need locks, but tell your team if you are editing a shared one.

### Starting a new board from a template

Copy the **whole template folder** in Explorer, rename the copy, and place it under `pcb/<new-project>/`. Do not use Altium's *Save Project As*: it copies only the `.PrjPcb` file, and the new project keeps pointing at the template's schematic and PCB.

1. Delete `History/`, `Project Logs for*/`, and `*.PrjPcbStructure` from the copy.
2. Rename the `.PrjPcb` and `.BomDoc` to the new project name.
3. Open the new `.PrjPcb`, compile it (**Project > Compile PCB Project**), and run **Design > Update PCB Document**.
4. Check that the shared libraries resolve (see below). Do not copy `libraries/altium` into your project folder.

### Libraries

Projects use the shared libraries in `libraries/altium/` and `libraries/kicad/`. Do not keep a private copy per board, because fixes would never reach your other boards.

### Adding a new part to the shared library

Do not edit the shared library files directly. Add new parts through a personal staging file, so two people never edit the same library:

1. Create `libraries/altium/staging/staging_<netid>.SchLib` and `staging_<netid>.PcbLib` (lock them like any other file).
2. Draw the symbol and footprint there. On the symbol, set the footprint model's library to **Any**, not to your staging file, so it resolves after the part moves.
3. Fill in the parameters: manufacturer part number, LCSC part number, and datasheet link. Put the datasheet in `libraries/altium/datasheets/` and any 3D model in `libraries/altium/3d/`.
4. Open a pull request (see below). A lead will review it and copy the approved parts into the category library. The staging files are then removed before merge.

A new part is ready for review when:
- Footprint dimensions match the datasheet, and the 3D model (if present) lines up with the pads.
- Symbol pin names and numbers match the datasheet.
- The footprint name matches what the symbol references.
- MPN, LCSC number, and datasheet link are filled in.

### KiCad

KiCad files are text, so they do not use LFS or locks. They still merge poorly when two people change the same schematic or board, so coordinate with your team before editing the same file.

## 4. Commit and push

Check what changed before you stage anything:

```bash
git status
```

Only the files you meant to change should appear. Then:

```bash
git add <files>          # or `git add .` once you have checked git status
git commit -m "Short summary of what changed and why"
git push -u origin <branch-name>
```

If `git status` lists many files you did not touch, it is probably line-ending differences from Windows. Do not commit them. Ask a lead.

## 5. Open a pull request

1. On GitHub, click **Compare & pull request** for your branch (or **Pull requests > New pull request**).
2. Check **Base: `main`** and **Compare: `<branch-name>`**.
3. Add a clear title and description, and link issues (e.g. `Closes #12`).
4. Complete the checklist in the PR template.
5. Request reviewers. Changes under `libraries/` and `templates/` need an electronics lead's approval.
6. Wait for approval, then merge. After it merges, release your locks.

### If you get a merge conflict in a binary file

Git cannot merge Altium files. **Do not try to resolve it yourself.** Keep one version, note what the other change was, and redo it by hand. Ask a lead for help. Locking exists to prevent this, so if you hit one, check who edited the file without a lock.

## 6. Releasing a board to fabrication

Tag the repo at the commit you sent to the fab, so you can rebuild exactly what was built:

```bash
git tag <project>-rev-A
git push origin <project>-rev-A
```

## Troubleshooting

| Problem | What to do |
|---|---|
| Altium says the file is read-only or cannot save | Lock it first: `git lfs lock "<path>"` |
| `git lfs lock` says it is locked by someone else | Contact the holder or a lead. Do not override it. |
| `git push` is rejected because of a lock | Someone else holds the lock on a file you changed. Restore your copy of it and ask the holder. |
| `git pull` or `checkout` fails because files changed | Close Altium/KiCad, commit or stash your changes, and retry. |
| `git lfs` is not a command | Install Git LFS and run `git lfs install`. |
| Files show as modified but you did not edit them | Probably line endings. Do not commit them. Ask a lead. |

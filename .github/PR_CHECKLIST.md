## What changed and why

<!-- Short description. Link issues, e.g. Closes #12 -->

## Checklist

**All changes**
- [ ] Branched from an up-to-date `main`
- [ ] `git status` showed only files I meant to change
- [ ] No `History/`, `Project Logs`, `Project Outputs`, or `__Previews` files included
- [ ] I still hold my Altium locks (release them after this PR merges)

**Board changes** (`pcb/`)
- [ ] Project compiles and PCB is updated from the schematic (no unmatched components)
- [ ] Design rule check run, and any remaining violations explained below

**Library changes** (`libraries/`, new parts via staging files)
- [ ] Footprint dimensions checked against the datasheet
- [ ] Symbol pin names and numbers match the datasheet
- [ ] Symbol's footprint model library is set to "Any"
- [ ] MPN, LCSC number, and datasheet link filled in
- [ ] Datasheet and 3D model added to `datasheets/` and `3d/` (if available)

# build support

Build configuration for this repo's three products. How to build and release them is in [docs/BUILDING.md](../docs/BUILDING.md).

| File | Purpose |
| --- | --- |
| `api.cfg`, `fp.cfg`, `tc.cfg` | One build config per product, read by the shared `build.bat`. |
| `LEIDEN API.vipb`, `LEIDEN FP.vipb`, `LEIDEN TC.vipb` | Each product's version, product name, LabVIEW target and release notes. Edit them in VIPM. |
| `Inno.iss` | The Inno Setup bootstrapper that wraps the FP and TC NI installers. Shared by both. |
| `Remove OpenG Tools from llb.vi` | Not part of the build. Run once on each new set of Leiden sources: deletes the OpenG and MGI VIs embedded in their `.llb` files. |

`FP Build.vi`, `TC Build.vi`, `Build ALL.vi` and the `Pre-Build` / `Post-Build Custom Action` VIs belong to the previous build flow and are not used.

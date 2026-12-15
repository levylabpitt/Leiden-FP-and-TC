# Leiden-FP-and-TC

LabVIEW control software for Leiden Cryogenics dilution refrigerators, built from Leiden's own sources plus LevyLab additions. **This repo ships three products**, each released separately:

| Product | Config | Ships | Tag |
| --- | --- | --- | --- |
| LEIDEN API | `build support\api.cfg` | VI package from `src\shared` (the `Inst.FP` / `Inst.TC` instrument classes) | `api/<ver>` |
| LEIDEN FP | `build support\fp.cfg` | FrontPanel installer, from `src\FrontPanel.lvproj` | `fp/<ver>` |
| LEIDEN TC | `build support\tc.cfg` | TC installer, from `src\TC.lvproj` | `tc/<ver>` |

"The version" or "the release" is ambiguous here: say which product.

## Building

The procedure is in [docs/BUILDING.md](docs/BUILDING.md). In short: `"Build ALL.bat" [release|test] [api] [fp] [tc]` from the repo root, which drives the shared `build.bat` once per config and writes per-product release notes to `builds\release notes\`. Use `test` for anything that is not an actual release.

- **There is deliberately no `build.cfg`.** The user renamed it to `fp.cfg` because a default that silently meant FP was confusing. So bare `build.bat "<repo>"`, `build_all.bat` and the Patrick Builder GUI cannot build this repo; always name the config.
- **Everything builds 32-bit, LabVIEW 2019.** TC must, because of the CQS CIN (`32-64.txt`). `api.cfg` and `fp.cfg` pin `LVBIT=32`; `tc.cfg` takes it from the `.vipb`.
- **Only the patch and build numbers change.** Versions are `major.minor.patch.build`; major and minor stay fixed (FP 4.57, TC 4.61, API 0.0). The user bumps patch by hand in VIPM, the build bumps the build number. Never suggest a major or minor bump.
- **Tags before September 2026 are bare or ad hoc** (`4.57.8.11`, `TC_4.61.6.10`, `TC_..-FP_..-LCAPI_..`). The prefixed ones are the current scheme.
- **`api/` tags from October 2026 have no GitHub release.** `api/0.0.6.13` and `api/0.0.7.14` were tagged on the same merge commits as the FP releases, and there is no `Release api/...` commit, so they did not go through `build.bat`'s release step.
- **`releases/latest` alternates between products**, since it is per repo. Do not link users to it.
- **A test build still bumps each `.vipb`'s build number** and writes versions into `src\FrontPanel.lvproj` and `src\TC.lvproj`.
- **Releases run `git add -A`**, so uncommitted work rides along in the release commit.
- **Each product empties `builds\latest`** before building, so after a multi-product run only the last product's artifact is there.
- **Leiden's driver code lives in `.llb` files** under `src\FP\1. Sources\Lib\` and `src\TC\1. Sources\Lib\`, which lvkit does not index. `lvkit describe` on `FrontPanel.vi` / `TC.vi` works.
- **Legacy build files** in `build support\` (`FP Build.vi`, `TC Build.vi`, `Build ALL.vi`, the custom action VIs) and `builds\build_vip.bat` are the previous flow and unused. `Remove OpenG Tools from llb.vi` is not legacy: it is run once per import of new Leiden sources, a procedure described in `docs\CONTRIBUTING*.md`.

## Known sharp edges

- **Dependency updates break links in `src\shared`, and only `vipBuild` notices.** After the Instrument Framework 1.15.13 update, `Inst.FP.MessageFromProcess.vi` lost `Message--Cluster.ctl` (September 2026; the Instrument Framework ships none, the only copies on the build machine were in the RemoteControl and Lockin-Multichannel packages). lvkit reported the VI healthy; VIPM's build failed with "source VIs or Libraries are missing". Fixing it needs LabVIEW.
- **`build.bat` closes all LabVIEW instances** and force-closes after 90 s. Ask the user before starting a build while LabVIEW is open.

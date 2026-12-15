# Building Leiden FP and TC

This repo ships three products. Each has its own config in `build support\`, its own version line in its own `.vipb`, and its own tag prefix, so their tags and GitHub releases do not collide.

| Product | What ships | Config | Built from | Tag |
| --- | --- | --- | --- | --- |
| LEIDEN API | VI package `levylab_lib_leiden_api-<version>.vip` | `api.cfg` | `build support\LEIDEN API.vipb` (packages `src\shared`) | `api/<version>` |
| LEIDEN FP | `FrontPanel_<version>_Setup.exe` | `fp.cfg` | `src\FrontPanel.lvproj`: `FrontPanel Application`, `FrontPanel Installer` | `fp/<version>` |
| LEIDEN TC | `TC_<version>_Setup.exe` | `tc.cfg` | `src\TC.lvproj`: `TC Application`, `TC Installer` | `tc/<version>` |

The builds are run by `build.bat`, the shared build script that the Build Support package installs for every LevyLab repo. It is not copied into this repo. [`Build ALL.bat`](../Build%20ALL.bat) in the repo root drives it once per product. The build-support repo's [build documentation](https://github.com/levylabpitt/build-support/blob/main/documentation/INNOSETUP.md) covers `build.bat` and the config keys in general; this page covers how this repo uses them.

## Build machine requirements

- **LabVIEW 2019 32-bit.** All three products build in 32-bit. TC has to: it uses the CQS CIN, which is 32-bit only (see `32-64.txt`).
- **The Build Support package** (VIPM), which installs `build.bat` at `%LOCALAPPDATA%\LevyLab\build-support\scripts\build.bat`.
- **g-cli 3.x**, with `vipBuild` and `lvBuild`. g-cli 2.x prints its usage text instead of building.
- **Inno Setup 6.4+** with `CodeDependencies.iss`, for the FP and TC installers. Build Support's `Setup-BuildMachine.bat` installs both.
- **The `gh` CLI, signed in**, for releases.
- **The packages the source depends on**, installed in LabVIEW 2019 32-bit. `LEIDEN API.vipb` lists them: `levylab_lib_levylab_instruments` (the Instrument Framework) 1.15.13.55 or later, `levylab_lib_leiden_mnk`, and `levylab_lib_leiden_tools`.

## Before a release

1. **Commit your work.** The release step runs `git add -A`, so anything left in the working tree goes into the release commit.
2. **Bring local `main` up to date with origin.** Otherwise the push fails partway through, after the release commit is already made.
3. **Write the release notes** in each `.vipb` you are releasing (open it in VIPM, Release Notes). They become the GitHub release body. They do not clear themselves, so last release's notes ship again unless you replace them.
4. **Bump the patch number** in the same place if the release needs one. Major and minor are not changed. The build number is bumped automatically after every build, so the `.vipb` always holds the next build's version.
5. **Save your work and close LabVIEW.** The build closes every running LabVIEW first. If one does not exit within 90 seconds (an unsaved-changes dialog, for example), it is force-closed and the unsaved work is lost.

## Building

From the repo root:

```bat
"Build ALL.bat"
"Build ALL.bat" release
"Build ALL.bat" release fp tc
```

| Argument | Effect |
| --- | --- |
| none, or `test` | Builds everything, touches nothing in git. The default. |
| `release` | Builds and releases each product: commit, merge to `main`, tag, push, GitHub release. |
| `api`, `fp`, `tc` | Builds only the products named, in the order given. Default is `api fp tc`. |

A failed product stops the run. The products before it are already built, and in release mode already released, so rerun with only the remaining ones (`"Build ALL.bat" release tc`).

A full run takes about 35 minutes, mostly the two application builds and Inno compressing the NI installer media.

To build a single product without the wrapper, run `build.bat` against the repo with the config name:

```bat
"%LOCALAPPDATA%\LevyLab\build-support\scripts\build.bat" "<repo root>" test fp
```

The Patrick Builder GUI cannot build this repo. It only builds a repo's default `build.cfg`, and this repo deliberately has none, because no one of the three products is the default.

## What a build does

For each product, in order:

1. Moves whatever is in `builds\latest` to `builds\old releases`.
2. Builds it:
   - **API**: VIPM builds the package into `builds\Package` and the `.vip` is copied to `builds\latest`.
   - **FP and TC**: clears the compiled cache, builds the application (`builds\Application`), builds the NI installer (`builds\Installer`), then Inno Setup wraps `builds\Installer\Volume` and its prerequisites into a single `builds\latest\<name>_<version>_Setup.exe`.
3. Bumps the build number in the `.vipb`.
4. In release mode: commits on `develop`, merges to `main`, tags `<prefix><version>`, pushes `main`, `develop` and the tag, then creates the GitHub release from the `.vipb`'s release notes with the files in `builds\latest` attached.

`Build ALL.bat` also writes `builds\release notes\release-notes-<date>_<time>.md`, with a section per product: its title, tag, assets and release notes, ready to paste into a GitHub release page. In a test build it is a preview of what a release would publish.

Because each product empties `builds\latest` before it builds, only the last product's output is left there at the end. FP's earlier installer is in `builds\old releases` and the API package is in `builds\Package`. In a release this does not matter, since each product's GitHub release is created before the next product starts.

## After a test build

A test build still bumps the build number, and the application builds write the version into `src\FrontPanel.lvproj` and `src\TC.lvproj`. Those files show as modified afterwards. Keeping the bump is harmless, it just skips a build number. To undo it, revert the `.vipb` files, but note that reverting one also throws away any release notes you have typed into it and not committed.

## Installing a release

`releases/latest` on GitHub is per repo, not per product, so it points at whichever of FP, TC or API was released most recently. Link to the [releases page](https://github.com/levylabpitt/Leiden-FP-and-TC/releases) and pick the product, rather than linking to `releases/latest`.

## Troubleshooting

- **`vipBuild` fails with "The following source VIs or Libraries are missing".** A link in `src\shared` no longer resolves, usually after a dependency update. In September 2026 it was `Message--Cluster.ctl`, called by `Inst.FP.MessageFromProcess.vi`, after the update to Instrument Framework 1.15.13. Fix the link in LabVIEW, save, and build again.
- **"LabVIEW still running after 90 s - force-closing it."** LabVIEW was open with something blocking its exit. Its next launch will show the "did not shut down properly" prompt. Close LabVIEW yourself before building.
- **A release stopped partway.** Look at the last step the log reached. If the tag was pushed but the GitHub release was not created, create it by hand from the release notes file.

## The rest of `build support\`

- `Remove OpenG Tools from llb.vi` is not part of the build. Run it once on each new set of sources from Leiden, as part of importing them (see the CONTRIBUTING docs). It deletes a fixed list of OpenG (`__ogtk`) and MGI VIs from every `.llb` under the folder you give it, so those VIs resolve to the installed OpenG and MGI packages instead of copies embedded in the Leiden sources.
- `FP Build.vi`, `TC Build.vi`, `Build ALL.vi`, the `Pre-Build` and `Post-Build Custom Action` VIs, and `builds\build_vip.bat` belong to the previous build flow and are not used by the current one.

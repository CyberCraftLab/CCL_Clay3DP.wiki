# Releases

CCL_Clay3DP follows [Semantic Versioning](https://semver.org/) with an `-alpha` suffix while pre-release. Every release is tagged in git, summarized in [`CHANGELOG.md`](https://github.com/CyberCraftLab/CCL_Clay3DP/blob/main/CHANGELOG.md), and published as a **GitHub Release object** with the dist bundle attached.

Download the latest from **[Releases](https://github.com/CyberCraftLab/CCL_Clay3DP/releases)** on GitHub.

## Not yet released

These changes are in the current source and will be in the next release. The rest of this wiki already describes them. **If you use the 1.3.0-alpha download, this is what is different for you:**

| Topic | Current source | 1.3.0-alpha |
|---|---|---|
| **Opening the panel** | Ready to use with your saved settings | Locked until you click **Settings → OK**, once per Rhino session |
| **Default layer height** | 2.0 mm | 4.0 mm, larger than the default bead: lower it before your first slice |
| **Preset and mode switch in the panel** | Saved, and the part is re-sliced | Only for the next slice; saved with the next **Settings → OK** |
| **Settings** | Marks problems while you type | No checks while typing |
| **Run all** | Shows a summary and asks before sending | Sends at once. ⚠ After a cancelled pick or a refused slice it can send the **previous** part |
| **Send** | Refuses a toolpath that no longer matches the part or settings | ⚠ Sends it. Always slice again after a change |
| **After Send** | The panel says whether the program is ready, incomplete or missing | Step 03 turns green as soon as the toolpath is handed over. Check the [log](05-send#if-something-goes-wrong) |
| **Analyze** | Says how much of the surface is too steep | Always says "issues 0" |

The KUKA post-processor and the RoboDK station have not changed since 1.3.0-alpha. To get these changes now, [build from source](install#path-b-build-from-source). The complete list is in the [CHANGELOG](https://github.com/CyberCraftLab/CCL_Clay3DP/blob/main/CHANGELOG.md) under *Unreleased*.

## Released versions

| Version | Date | Highlights |
|---|---|---|
| **[1.3.0-alpha](https://github.com/CyberCraftLab/CCL_Clay3DP/releases/tag/v1.3.0-alpha)** | 2026-12-16 | New dock panel ("Workflow Rail") with preset chips and mode switch; toolpath spacing in mm; configurable outer-wall bracing with W/2 overlap; **Travel speed** setting (default 10 mm/s); post-processor retract handling and HSC smoothing at 0.2 mm / 5°. Upgrading: check Settings → Travel speed, since saved settings keep their old value |
| **[1.2.1-alpha](https://github.com/CyberCraftLab/CCL_Clay3DP/releases/tag/v1.2.1-alpha)** | 2026-05-03 | Panel handler / timer leak fix; ARCHITECTURE.md refresh; code-review cleanup |
| **[1.2.0-alpha](https://github.com/CyberCraftLab/CCL_Clay3DP/releases/tag/v1.2.0-alpha)** | 2026-05-03 | Settings UI redesign (landscape 3-col); Material section expansion (Water %, Shrinkage); build-volume safety; auto-rebuild on settings + geometry change; Skirt + Base in Preview; elliptical-pipe preview; ARCHITECTURE.md added |
| **[1.1.1-alpha](https://github.com/CyberCraftLab/CCL_Clay3DP/releases/tag/v1.1.1-alpha)** | 2026-04-25 | Skirt; Build Volume preview; Print Position marker; auto-translate to origin; Import/Export settings; bundled CCL RoboDK config; PBR clay material per preset; spiral-follows-curve-normal; Outer Wall Bracing ruled-geometry gate |
| **[1.1.0-alpha](https://github.com/CyberCraftLab/CCL_Clay3DP/releases/tag/v1.1.0-alpha)** | 2026-04-21 | Initial polish-branch base — Spiral / Layer modes, printability analyzer, RoboDK Send, original Inner Wall Bracing |
| **[1.0.3-alpha](https://github.com/CyberCraftLab/CCL_Clay3DP/releases/tag/v1.0.3-alpha)** | 2026-04-19 | Earliest tagged version |

For full per-release detail (Added / Changed / Fixed / Removed / Migration notes), read [`CHANGELOG.md`](https://github.com/CyberCraftLab/CCL_Clay3DP/blob/main/CHANGELOG.md). The wiki only summarizes; the changelog is canonical.

## Dist bundle convention

Each release ships as `CCL_Clay3DP-vX.Y.Z-alpha.zip` containing:

```
CCL_Clay3DP-vX.Y.Z-alpha/
├── CCL_Clay3DP.dll              ← the plugin
├── Newtonsoft.Json.dll          ← dependency
├── PostProcessor/
│   └── KUKA_CNC_2_1_ISG_CCL_3DP_…HSC_WAIT_S_DELAY.py
├── robodk_station/
│   ├── 3DP_v0.4.rdk
│   ├── settings.ini
│   └── layout6.0.1.ini
├── README.md
├── CHANGELOG.md
├── LICENSE
└── NOTICE
```

The bundle is build-output only — no source. To compile from source, see [Install — Path B](install#path-b-build-from-source).

## Release workflow checklist

For maintainers cutting a new release:

### Pre-tag

- [ ] Bump `<Version>` in `CCL_Clay3DP/CCL_Clay3DP.csproj`
- [ ] Add a CHANGELOG.md entry under `## [X.Y.Z-alpha] — <date>` with Added / Changed / Fixed / Removed / Migration sections as relevant
- [ ] Bump the version line in `README.md` (top of file)
- [ ] Clean build: `dotnet build -c Release`
- [ ] Both test sets pass: `dotnet test Tests`, and `dotnet run` in `RhinoTests` ([Contributing → Tests](contributing#tests))
- [ ] Run gitleaks on the working tree (`gitleaks detect`) and confirm zero findings. The pre-commit hook and the GitHub `gitleaks` Action check again on every commit and PR

### Tag and push

- [ ] Land the release changes on `main` through a pull request (`main` is protected)
- [ ] `git tag vX.Y.Z-alpha` on the merge commit
- [ ] `git push origin vX.Y.Z-alpha`

### Build dist bundle

- [ ] `dotnet build -c Release` → `bin/Release/CCL_Clay3DP.dll`
- [ ] Mirror the prior release's bundle layout under `dist/CCL_Clay3DP-vX.Y.Z-alpha/`
- [ ] Copy DLL, dependency, post-processor, station folder, README, CHANGELOG, LICENSE, NOTICE
- [ ] Zip the folder

### Create the GitHub Release object

- [ ] `gh release create vX.Y.Z-alpha dist/CCL_Clay3DP-vX.Y.Z-alpha.zip --prerelease --title "CCL_Clay3DP vX.Y.Z-alpha" --notes "<summary + link to CHANGELOG>"`
- [ ] Or on GitHub: **Releases → Draft a new release**, pick the tag, same title, tick **Set as a pre-release**, attach the zip, publish

> ⚠ **The git tag and the GitHub Release object are separate.** Pushing a tag does NOT create a Release. The Release object is what users see on the Releases page and what carries the dist bundle download. Skip this step and the release is invisible.

### Post-release

- [ ] Bump csproj `<Version>` to next planned (e.g. `1.2.2-alpha`) on a follow-up commit so working state isn't tagged the same as released
- [ ] Update [Releases](releases) page on this wiki with the new entry, and empty its "Not yet released" section. Remove the "current source" notes on [Home](home) and [The pipeline](pipeline)
- [ ] If the release introduced new fields / settings / CLI flags, update [Settings reference](settings-reference) and [Pipeline](pipeline) pages

## Past slips worth remembering

The v1.2.0 / 1.2.1 cycle exposed a few easy-to-miss steps:

- **Forgot the README version bump** in 1.2.0 — caught and patched in 1.2.1.
- **Forgot the GitHub Release object** initially — git tag was pushed but no Release page existed. The checklist above makes this an explicit item.
- **Forgot the post-tag csproj bump** initially — committed via `ce6c058` after the fact. Now an explicit post-release step.

## See also

- [`CHANGELOG.md`](https://github.com/CyberCraftLab/CCL_Clay3DP/blob/main/CHANGELOG.md) — canonical per-release detail
- [Install](install) — how to consume a release
- [Contributing](contributing) — how to land changes that go into a release

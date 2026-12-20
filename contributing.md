# Contributing

This page covers what you need to know to contribute code, post-processor changes, or wiki edits to CCL_Clay3DP. The audience is split: lab members + interested external forkers.

## Dev environment

- **Windows 10 or 11** (64-bit)
- **Rhino 8** (with the plugin loaded for testing)
- **[.NET SDK](https://dotnet.microsoft.com/download)** (GitHub builds with version 9). The plugin targets .NET Framework 4.8
- **Python** on the PATH, for the tests of the RoboDK script
- **Visual Studio 2022** or **VS Code with C# Dev Kit** — the solution is `3DP.sln` at the repo root
- **RoboDK** for end-to-end testing. The plugin uses RoboDK's own Python (`C:\RoboDK\Python-Embedded\python.exe`) and API (`C:\RoboDK\Python`); it needs no separate Python install

```bash
git clone https://github.com/CyberCraftLab/CCL_Clay3DP.git
cd CCL_Clay3DP/CCL_Clay3DP
dotnet build
```

The output `bin/Debug/CCL_Clay3DP.dll` can be loaded in Rhino via `_PlugInManager → Install…`. **Close Rhino before re-building** — Rhino locks loaded DLLs.

## Tests

| Command | What it checks | Needs |
|---|---|---|
| `dotnet test Tests` (in the repo root) | Settings, presets, the RoboDK script and how its result is read | Python |
| `dotnet run` (in `RhinoTests`) | Slices six parts in 26 ways in hidden Rhinos and compares the toolpaths with `toolpaths.txt`. Also goes through Send, Run all, the quick switches and Settings. About 15 seconds. | Rhino 8 with a licence |

Both use temporary settings and never contact RoboDK, so Rhino and RoboDK can stay open.

GitHub builds the plugin, runs the first set and checks the post-processor's syntax on every pull request. It can't slice, because that needs Rhino. **Run the Rhino checks yourself before you open a pull request.**

If you changed toolpaths on purpose, `dotnet run --accept` saves the new ones. Check the differences in `toolpaths.txt` before you commit them.

## Architecture before code

Before changing anything non-trivial, read [`ARCHITECTURE.md`](https://github.com/CyberCraftLab/CCL_Clay3DP/blob/main/ARCHITECTURE.md) — Mermaid diagrams + tables documenting:

- Folder map and dependency direction
- Every panel button and what it triggers
- The slice pipeline (`RunPipeline` is the single entry point)
- The Send-to-RoboDK pipeline
- Settings flow + class diagram
- Cached state in the panel (fields that span method calls)
- "Where to look when fixing X" cheat sheet
- Recent slice history (context for why decisions were made)

## Lab quirks (read these before opening a pull request)

These conventions exist for hardware reasons. Violating them either breaks the cell or produces unsafe motion.

### S1 idle, slow plunge and retract

`S1` means extruder off; it ends every print pass, and the post moves it 0.25 s earlier to allow for clay still flowing. Approach and retract should run at 10 mm/s (`F600`); in plugin programs that's Settings → **Travel speed**. Don't change either without testing on scrap. See [G-code conventions](gcode-conventions).

### G-code only via the official RoboDK post-processor

No hand-written or hand-edited `.nc` files for CCL-ALTAR-01. The pipeline is:

```
Rhino geometry → CCL_Clay3DP plugin → RoboDK → KUKA CNC ISG post → .nc file
```

If you need a G-code feature the post doesn't emit, **modify the post**, regenerate, verify on scrap, then deploy. See [G-code conventions](gcode-conventions).

### Eto popup centering

All panel-originated popups must use:

```csharp
CenterOnActiveScreen(dlg);
dlg.ShowModal();              // parentless
```

**Never** `dlg.ShowModal(this)` — anchoring to the docked panel causes popups to clip when the panel is narrow or on a screen edge. The convention is consolidated in `CenterOnActiveScreen`'s docstring; respect it.

Questions in the panel go through its overridable methods (`ShowMessage`, `ConfirmSend`, …), so that the Rhino checks can answer them.

Eto layout gotchas worth knowing:

- Use `Size`, not `MinimumSize`, to constrain wrap labels — `MinimumSize` doesn't always trigger reflow.
- Add a null soaker row above any button row in `TableLayout` — without it the button row inherits weird vertical stretching.

### No personal data on the wiki

Per OTH IT guidelines, **no laptop hostnames, full personal-account paths, or other identifying data** appear in wiki content or commit metadata. The wiki's "Last edited by" indicator on GitHub bypasses `.mailmap`, so:

- New wiki clones must set local `user.name` / `user.email` to the canonical identity (Christophe Barlieb / christophe.barlieb@oth-regensburg.de). The global git config is fixed as of 2026-05-03 but verify per-clone if you cloned earlier.
- Screenshots must be scrubbed for window titles, taskbar usernames, and RoboDK license info.

## Branching

- `main` — released and release-candidate work; protected on GitHub
- Feature branches — short-lived, named `<kind>/<topic>` (e.g. `fix/send-message`, `feature/run-all-summary`, `docs/update`). Delete them after the merge
- Tags — annotated, named `vX.Y.Z-alpha` (or `vX.Y.Z` post-alpha)

For destructive history operations (filter-repo, force-push, tag rewrite), GitHub branch protection must be toggled before the push, and `--force-with-lease` needs an established remote-tracking ref via `git fetch` first.

## Adapting to your own lab

If you're forking CCL_Clay3DP for a different cell, the lab-coupled bits are concentrated in:

| File | What's lab-specific |
|---|---|
| `Models/RobotSettings.cs` | Default RoboDK paths, station template, nozzle dropdown options |
| `RoboDK/RoboDKSubprocess.cs` | Robot / tool / frame names, `3DP_Template` machining-project assumption |
| `robodk_station/3DP_v0.4.rdk` | The cell model, nozzle frames and the robot's post-processor assignment |
| `Settings/SettingsDialog.cs` | Nozzle dropdown values (`T10`/`T11`/`T12`) |
| Your copy of the post-processor | KUKA-specific G-code dialect, lead compensation, dwell unit conversion |

The slicer (`Core/`), printability heatmap (`Analysis/`), and plugin scaffolding (`UI/`, `Settings/`, `Commands/`) are generic and should run on any Rhino 8 install without changes.

Credit back to the CyberCraft Lab and Prof. Barlieb is appreciated but not legally required (Apache-2.0).

## Post-processor changes

The post lives in the code repo at `PostProcessor/KUKA_CNC_2_1_ISG_CCL_3DP_WIP_MS_S_INT_HSC_WAIT_S_DELAY.py`. The copy RoboDK runs is in `C:\RoboDK\Posts\`. Change the repo copy, never the deployed one.

1. **Branch** from `main` and edit the `.py`. Tuning constants (`EXTRUDER_OFF_DELAY_S`, `RETRACT_LOOKAHEAD_POINTS`, `RETRACT_SPEED_RATIO`, `RAPID_FEED_MM_MIN`, the `#HSC` values) sit at the top of the class. Note your change in the file header's CCL modifications list.
2. **Test without touching the deployed post.** RoboDK only loads posts from `C:\RoboDK\Posts\`, so copy your version there under a **different name** (e.g. `CCL_TEST_<topic>.py`). Point the robot at it, for example from RoboDK's Python: `robot.setParam('PostProcessor', 'CCL_TEST_<topic>')` and generate the program for a real Send. Then switch back and delete the test file.
3. **Check the output** against the [checklist](06-post-process#3-read-the-file-before-you-print). Test at least the lab's speeds and the plugin defaults: some bugs only show when print speed is faster than travel speed.
4. **Open a pull request.** Add a CHANGELOG entry, list what you tested, and state that it hasn't run on the robot yet if it hasn't.
5. **After merge**, copy the merged file over `C:\RoboDK\Posts\<post name>.py` and regenerate any program you're about to run. Then test on scrap before a real print.

## Wiki contributions

The wiki lives at `https://github.com/CyberCraftLab/CCL_Clay3DP/wiki/` and is backed by a separate git repo at the same URL with `.wiki.git`. Two ways to edit:

- **Web UI** — edit any page directly on GitHub. Saves to a single `Update <page>` commit.
- **Local clone** — `git clone <wiki-url>.wiki.git`, edit markdown files, commit + push. Better for batch changes or when adding multiple linked pages.

The sidebar (`_Sidebar.md`, capital S: GitHub ignores other spellings) controls the persistent left rail; update it when you add a new top-level page.

Mermaid renders natively. Image attachments live under `uploads/` (drag-and-drop in the web editor or commit them directly to the wiki repo).

## Future direction

A **Grasshopper component pair** under the [CyberCraft Toolbox](https://github.com/CyberCraftLab) umbrella is planned to address cross-platform compatibility (macOS support) and to unify Clay3DP, Corals, and TreeSupports as separate-but-related components on one CyberCraft GH tab. Track this work via GitHub issues when scoping begins.

## Reporting issues

- **Bugs** — GitHub Issues on the project. Include Rhino version, RoboDK version, steps to reproduce, and the `%TEMP%/ccl_clay3dp_<TIMESTAMP>.log` if the issue is in the Send pipeline.
- **Hardware-side issues** (calibration drift, ratio-pot questions) — flag in the lab study log and ping Prof. Barlieb.
- **Security / IT compliance issues** — do not open as a public Issue. Email christophe.barlieb@oth-regensburg.de directly.

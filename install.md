# Install & first run

CCL_Clay3DP is a Rhino 8 plugin. You install one `.dll` in Rhino, run the `CCL_Clay3DP` command, and a dockable panel appears. The panel drives RoboDK. For the RoboDK side to work you also install a KUKA post-processor file, and optionally the lab's RoboDK UI config.

This page covers the full install on **Windows**. macOS is not supported; see [the end of this page](#macos--not-currently-supported).

---

## Prerequisites

| | |
|---|---|
| **OS** | Windows 10 or 11 (64-bit) |
| **Rhino** | Rhino 8 |
| **RoboDK** | RoboDK 6.0.x, installed at `C:\RoboDK\`. The plugin uses RoboDK's own embedded Python (`C:\RoboDK\Python-Embedded\python.exe`) and its Python API (`C:\RoboDK\Python`), which come with RoboDK. You do not install Python separately. |
| **RoboDK license** | A license that allows program generation and post-processing (the free trial or a lab license) |
| **Robot station** | The bundled `robodk_station/3DP_v0.4.rdk`. It already contains the KUKA KR 10 R1100-2, the nozzle frames `T10`/`T11`/`T12`, the build plate `BasePlate02` and the `3DP_Template` machining project. |
| **.NET** | .NET Framework 4.8. It is already on Windows 10/11; you only need the SDK if you build from source. |

> ⚠ **Lab-coupled.** This plugin is built around the CCL-ALTAR-01 cell. If your robot, TCPs or post-processor differ, see [Adapting to your own lab](contributing#adapting-to-your-own-lab). You will need to rebuild from source.

---

## Choose your install path

| Path | Use this if |
|---|---|
| **A. Pre-built release** ↓ | You are a CCL lab user, or you trust a tagged release |
| **B. Build from source** ↓ | You are developing the plugin or adapting it |

---

## Path A: pre-built release (recommended)

### 1. Download the release bundle

Go to **[Releases](https://github.com/CyberCraftLab/CCL_Clay3DP/releases)** on GitHub and download the latest `CCL_Clay3DP-v<version>.zip`.

Unzip it anywhere you like. You get a folder like this:

```
CCL_Clay3DP-v<version>/
├── CCL_Clay3DP.dll              ← the plugin
├── Newtonsoft.Json.dll          ← dependency, keep it next to the plugin
├── PostProcessor/
│   └── KUKA_CNC_2_1_ISG_CCL_3DP_WIP_MS_S_INT_HSC_WAIT_S_DELAY.py
├── robodk_station/
│   ├── 3DP_v0.4.rdk             ← RoboDK station template
│   ├── settings.ini             ← optional RoboDK UI config
│   └── layout6.0.1.ini          ← optional RoboDK UI config
├── README.md
├── CHANGELOG.md
├── LICENSE
└── NOTICE
```

> **Tip:** put the folder somewhere permanent (for example `Documents\CCL_Clay3DP\`). Rhino loads the `.dll` from where you installed it, and Settings points at the station file inside it.

### 2. Install the plugin in Rhino

1. If an older version of the plugin is loaded, **close Rhino first**. Rhino locks loaded DLLs.
2. Open Rhino 8.
3. Type `_PlugInManager` in the command line. The Rhino Options dialog opens on **Plug-ins**.
4. Click **Install…** at the bottom of the plug-in list.
5. Browse to the unzipped folder and select **`CCL_Clay3DP.dll`**.
6. `CCL_Clay3DP` now appears in the list with **Loaded: Yes**. Click **OK**.

![Rhino Options → Plug-ins, with the Install… button and the loaded CCL_Clay3DP entry](uploads/screenshots/plugin-manager-install.png)

### 3. Install the KUKA post-processor in RoboDK

The robot program is generated through a custom KUKA CNC ISG post-processor. RoboDK only finds it in its `Posts` folder:

```
PostProcessor\KUKA_CNC_2_1_ISG_CCL_3DP_WIP_MS_S_INT_HSC_WAIT_S_DELAY.py
        ↓  copy into  ↓
C:\RoboDK\Posts\KUKA_CNC_2_1_ISG_CCL_3DP_WIP_MS_S_INT_HSC_WAIT_S_DELAY.py
```

**The filename must match exactly.** The station template refers to the post by name. When a new plugin release ships an updated post-processor, copy it again; it replaces the old file.

### 4. (Optional) Apply the CCL RoboDK UI config

This gives you the same view, dock layout and load behaviour the lab uses:

1. **Close RoboDK fully.** RoboDK rewrites its config files on exit, so a running instance overwrites anything you copy in.
2. Copy `robodk_station\settings.ini` and `robodk_station\layout6.0.1.ini` into `%APPDATA%\RoboDK\`. You can paste `%APPDATA%\RoboDK` into the Explorer address bar.
3. Reopen RoboDK.

The layout file is tied to RoboDK 6.0.x. On another RoboDK version it is ignored harmlessly.

### 5. Continue with [First run](#first-run)

---

## Path B: build from source

### 1. Clone the repository

```bash
git clone https://github.com/CyberCraftLab/CCL_Clay3DP.git
cd CCL_Clay3DP
```

### 2. Build

```bash
cd CCL_Clay3DP
dotnet build                 # → bin\Debug\CCL_Clay3DP.dll
dotnet build -c Release      # → bin\Release\CCL_Clay3DP.dll
```

> ⚠ **Close Rhino before rebuilding.** Rhino locks the loaded DLL, and the build fails with a file-in-use error while Rhino has the plugin loaded.

### 3. Load the DLL in Rhino

Same as Path A, step 2: `_PlugInManager` → **Install…** → pick your built `CCL_Clay3DP.dll`. Rhino remembers that path, so later rebuilds are picked up on the next Rhino start.

### 4. Install the post-processor and (optionally) the RoboDK config

Same as Path A, steps 3 and 4. The files live in the repo at `PostProcessor/` and `robodk_station/`.

---

## First run

1. **Open Rhino 8** and type **`CCL_Clay3DP`** in the command line. The Clay3DP panel docks on the right. You can drag its tab anywhere, like any Rhino panel.

   On first open everything is greyed out, and the console says **"Open Settings to begin"**:

   ![The panel before Settings has been reviewed: all steps locked](uploads/screenshots/panel-locked.png)

2. Click **SETTINGS** (top right of the panel). The Settings dialog opens:

   ![The Settings dialog](uploads/screenshots/settings-dialog.png)

3. Check at least these fields. Every field is explained in the [Settings reference](settings-reference).
   - **Robot / Extruder → RoboDK executable:** normally `C:\RoboDK\bin\RoboDK.exe`.
   - **Robot / Extruder → Station template:** click **…** and pick `robodk_station\3DP_v0.4.rdk` from the folder you unzipped.
   - **Layer height ≤ Bead diameter.** On a fresh install the defaults are a layer height of 4.0 mm and a bead diameter of 3.0 mm. That combination is rejected when you slice, so lower the layer height (for example 1.5–2.5 mm) or raise the bead diameter.

4. Click **OK**. Settings are saved, and the panel unlocks: step **01 Slice** becomes active and the buttons light up.

   ![The panel after Settings → OK: steps unlocked](uploads/screenshots/panel-unlocked.png)

You are ready to print. Continue with [The pipeline](pipeline).

> The **Settings → OK** review is required **once per Rhino session**, on purpose: it stops you from printing with stale values from a previous day.

---

## Updating to a new version

1. Close Rhino.
2. Unzip the new release bundle. Either overwrite the old folder, or use a new folder and re-run **Install…** in `_PlugInManager` pointing at the new `.dll`.
3. Copy the new post-processor into `C:\RoboDK\Posts\` (Path A, step 3). The [CHANGELOG](https://github.com/CyberCraftLab/CCL_Clay3DP/blob/main/CHANGELOG.md) says whether it changed.
4. Your settings are kept. They live in `%APPDATA%\McNeel\Rhinoceros\8.0\Plug-ins\CCL_Clay3DP\settings.json`, and older files are migrated automatically.

The version is shown in the yellow badge at the top of the panel (for example **ALPHA 1.3.0**).

---

## Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| `CCL_Clay3DP` is not in the Plug-ins list after Install | Rhino was running when you replaced the DLL. Close Rhino, reopen it, and install again. |
| `Unknown command: CCL_Clay3DP` | The plugin is not loaded. Check `_PlugInManager`: the entry must say **Loaded: Yes**. Install the DLL with **Install…**; copying it into a folder is not enough. |
| All panel buttons stay grey | Open **SETTINGS** and click **OK** once. The panel unlocks after the first review in each session. |
| "Layer height exceeds bead diameter" on the first Slice | Fresh-install defaults (4.0 mm layer, 3.0 mm bead). Lower the layer height in Settings. See [Slice → safety checks](03-slice#safety-checks). |
| "Build volume exceeded" when slicing | The part (after shrinkage scaling) is bigger than the configured build volume. Scale the part, or check the Build Volume values in Settings. |
| Send to RoboDK opens RoboDK, but no program appears | Check that the post-processor is in `C:\RoboDK\Posts\` with the exact filename, and that **Station template** points at `3DP_v0.4.rdk`. Then read the log file named in the Rhino command line. See [Send to RoboDK → if something goes wrong](05-send#if-something-goes-wrong). |
| `3DP_Template machining project not found` | The station file is not the CCL template, or it was modified. Point **Station template** at the original `3DP_v0.4.rdk` from the release bundle. |
| Build fails with "file in use" | Rhino has the DLL locked. Close Rhino and rebuild. |

For every Settings field, see [Settings reference](settings-reference). For architectural questions, see [`ARCHITECTURE.md`](https://github.com/CyberCraftLab/CCL_Clay3DP/blob/main/ARCHITECTURE.md).

---

## macOS: not currently supported

The plugin targets **.NET Framework 4.8** (Windows-only) and launches RoboDK through a Windows subprocess (`cmd.exe`). It will not load in Rhino for Mac, and building it on macOS does not produce a working plugin.

**Cross-platform plan:** instead of porting this plugin, the lab is moving towards a **Grasshopper component pair** under the [CyberCraft Toolbox](https://github.com/CyberCraftLab) umbrella. It will be cross-platform from day one, alongside Corals and TreeSupports, under one CyberCraft Grasshopper tab. Until then, Mac users need a Windows machine or a Windows VM.

# Performance Diagnostics

**Performance Diagnostics** is an editor window for diagnosing editor lag in large projects. It shows live metrics for
the editor process, watches for main-thread stalls and scans open scenes and project assets on demand.

Open **Tools &gt; YKYToolkit &gt; Performance Diagnostics**.

![Performance Diagnostics window](/yky-toolkit/performance-diagnostics.png)

The window has three tabs: **Overview**, **Scene Complexity** and **Project Assets**. The two scans only run when you
press their button and show a cancelable progress bar; nothing is scanned automatically when the window opens.

## Overview

### Live metrics

The metrics refresh every 250 ms while the tab is visible.

| Metric | What it shows |
|--------|---------------|
| CPU % | CPU usage of the Unity editor process. |
| Working set | Physical memory currently in use by the editor process. |
| Private memory | Private memory allocated to the editor process. |
| Mono used / heap | Managed memory used by the Mono runtime and the size of its heap. |
| Reserved / allocated memory | Memory reserved by Unity and how much of it is allocated. |
| GC counts (Gen0 rate) | Garbage collection counts, including the Gen0 collection rate. |
| Editor state | Whether the editor is idle, compiling, importing, building or in play mode. |
| Active scene / root count | The active scene and how many root objects it contains. |

### Main-thread stall monitor

The **Main-Thread Stall Monitor** measures the gaps between `EditorApplication.update` ticks with a stopwatch. A gap
longer than the threshold means the main thread was blocked for that time and the editor could not repaint or respond.

- Enabled by default.
- The threshold popup selects the minimum gap to record: 50, 100, 250 or 500 ms.
- Records the last 200 gaps at or above the threshold, each tagged with the editor state it occurred in:
  Compiling, Importing, Building, Play mode or Idle.
- Shows how many recorded gaps are above 100 ms, 250 ms and 500 ms, plus the maximum and average gap.
- **Clear** resets the recorded stalls.
- History resets on every domain reload.

The monitor shows when the editor stalled and for how long, but not which plugin or asset caused the stall. Use the
Unity Profiler to attribute a stall to a specific call or asset. Sleeping the computer, losing window focus and script
reloads also affect the gaps between updates, so they can appear as stalls too.

The collapsible **Help** section explains the metrics and the stall monitor, and includes guidance for working with
VRChat avatars.

## Scene Complexity

**Scene Complexity** scans open scenes on demand. Choose the **Scope** first — **Active scene** or **All open scenes**
— then press **Scan Open Scenes**. The scan shows a cancelable progress bar and includes inactive objects. It never
scans automatically when the window opens.

The summary counts:

| Group | Counts |
|-------|--------|
| Hierarchy | GameObjects active and inactive, roots, maximum depth, Transforms. |
| Components | Components, missing components, Behaviours, MonoBehaviours. |
| Rendering | Renderers, MeshRenderers, SkinnedMeshRenderers, MeshFilters, Lights, Cameras, Canvases. |
| Scene systems | Animators, ParticleSystems, AudioSources. |
| Resources | Unique meshes, vertices, triangles, unique materials and textures. |

### Rankings

| Ranking | Rows | What it measures |
|---------|------|------------------|
| Heaviest Roots | Top 30 | Objects, components, renderers, skinned meshes, triangles, materials, depth and score for each root object. |
| Heaviest GameObjects | Top 25 | The direct cost of each GameObject, without its children. |
| Heaviest Subtrees | Top 25 | Nested subtrees including their descendants. |

The score is `objects + components + renderers × 5 + skinned × 10 + triangles / 1000`. For roots, materials are added
as `materials × 2`.

Rows carry a severity badge:

| Badge | Meaning |
|-------|---------|
| HIGH | The cost is above the recommended threshold and is likely to slow the editor down. |
| WARN | The cost is elevated and worth reviewing. |
| INFO | The row is within the normal range. |

Threshold advice is built in for huge object counts, renderers, SkinnedMeshRenderers, Animators, triangles, materials
and textures, hierarchy depth and missing scripts. Clicking a row selects and pings the scene object. **Copy Report**
copies the summary and rankings to the clipboard; **Clear** resets the results.

Mesh triangle counts assume triangle topology. The load estimates are editor-side guidance and are not a guarantee of
runtime VRChat performance.

## Project Assets

**Project Assets** measures the size of the project on demand. Press **Scan Project Assets**; the scan shows a
cancelable progress bar.

`Assets/` and `Packages/` are always measured separately and never mixed:

- File counts and total bytes for each side.
- Categories used by both sides: Scripts (`.cs`), Prefabs, Materials, Textures, Models, Animations/Controllers, Scenes,
  Shaders, Audio, Fonts and Other.
- Largest files and largest folders for `Assets/`.
- Largest files and largest folders for `Packages/`.

`.meta` files are excluded. Registry packages are resolved through `PackageInfo.resolvedPath`. Clicking an asset or
folder row pings and reveals it in the Project window. The on-screen summary and **Copy Report** keep the `Assets/` and
`Packages/` sections separate. **Clear** resets the results.

## Limitations

- The scans are explicit snapshots and only run when you press their button. Numbers become stale after assets or
  scenes change until you scan again.
- Stall history is not saved and resets on domain reload.
- The window measures the Unity editor and project, not runtime performance inside VRChat.

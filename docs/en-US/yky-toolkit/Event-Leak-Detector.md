# Event Leak Detector

**Event Leak Detector** audits serialized `UnityEvent` persistent call lists (`m_PersistentCalls.m_Calls`) in open scenes,
selected assets and project prefabs. It reports listeners that point at missing targets, call methods that no longer
exist, have mismatched signatures or are duplicated on the same event.

Open **Tools &gt; YKYToolkit &gt; Event Leak Detector**.

![Event Leak Detector window](/yky-toolkit/event-leak-detector.png)

## Scan scope

| Toggle | What it scans |
|--------|---------------|
| Open scenes | Every component under all loaded scenes, including inactive objects. On by default. |
| Selected assets and folders | The selected prefabs and ScriptableObjects; a selected folder scans the prefabs and ScriptableObjects inside it. |
| All prefabs in Assets/ | Every prefab asset under `Assets/`. |

Choose at least one scope and press **Scan**. An inline progress bar in the window shows the current object or asset
and has a **Cancel** button; the scan is split across editor updates so the window stays responsive. A cancelled
scan keeps the partial results it found.

## Findings

| Severity | Kind | When it is reported |
|----------|------|---------------------|
| ERROR | Missing target | An enabled persistent call has a method name but its target is missing, destroyed or not assigned (including a missing file ID). |
| ERROR | Missing method | The live target exists but has no method with the recorded name (inherited, non-public and interface methods are checked). |
| WARN | Signature mismatch | The method exists, but no overload matches the persistent call mode (Void, Object, Int, Float, String or Bool) and its object argument type. |
| WARN | Duplicate listener | Another enabled listener on the same event has the same target, method, mode and arguments; the finding notes the first call index. |
| WARN | Unresolved target type | The recorded target type name cannot be resolved; the listener is still checked against the live target's type. |

Disabled persistent calls (`Call State = Off`) and calls with an empty method name are ignored. Each finding shows the
severity badge, description, location (scene or asset path), hierarchy path, component, event property path, target
summary and method name. Click a finding to select and ping the owning component in the scene or the asset in the
Project window. Hover a row to see the full details in a tooltip.

## Window controls

- **Severity filter** switches the list between All severities, Errors only, Warnings only and Info only.
- The summary line counts scanned objects, events, listeners (with how many are enabled) and findings, broken down into
  errors, warnings and info. Before the first scan it shows "No scan yet."
- **Copy Report** puts a plain-text report with the time, scope, summary and every finding on the clipboard.
- **Clear** resets the results and summary.
- **How it works & limitations** is a collapsible section that repeats the scan rules and the caveats below.

## How it works & limitations

- Only serialized `UnityEvent` persistent call lists are inspected. Runtime-added C# delegates such as
  `button.onClick.AddListener(...)` in code are not visible to the editor and are not scanned.
- UdonSharp behaviours and other custom event systems that do not use `UnityEvent` persistent calls are out of scope.
- Duplicates are detected only within the same event field; duplicates across different event fields, or across prefab
  variants and instances, are not visible to the scan.
- Disabled calls (`Call State = Off`) are ignored; enabling one later makes it active again.
- A clean scan does not guarantee that no runtime event leak exists.

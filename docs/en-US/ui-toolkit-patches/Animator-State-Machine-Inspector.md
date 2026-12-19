# Animator State Machine Inspector

Unity's inspector for an Animator state machine is replaced with a UI Toolkit view when a single `AnimatorStateMachine` is selected. The view keeps Unity's own state machine data and transition editor; only the inspector drawing is replaced.

![Animator state machine inspector](/ui-toolkit-patches/animator-state-machine-inspector.png)

## Behaviours list

When a layer or sub-state machine is selected, its behaviours are shown as foldouts:

- Each foldout uses the behaviour's title and script icon. Expanded state is remembered through Unity's inspector expanded state.
- The **?** button opens Unity's script help page when the behaviour has one.
- The preset button opens Unity's preset selector when the target supports presets.
- The **⋮** button opens the behaviour context menu; right-clicking the header opens the same menu.
- **Add Behaviour** opens Unity's native behaviour picker for the selected state machine.
- When the state machine has a transition editor, it is shown at the top of the view with its own editor.

## Behaviour inspector bodies

Each behaviour body is chosen automatically:

1. If the behaviour editor implements the package's `IEmbeddedInspector` interface, its UI Toolkit view is used.
2. Otherwise, if the behaviour editor's `CreateInspectorGUI()` returns a UI Toolkit element, that element is shown directly.
3. If neither returns a UI Toolkit view, the behaviour's own `OnInspectorGUI()` is hosted in an `IMGUIContainer`, so legacy editors keep working with their fields and custom drawing.

Adding a behaviour, running a context menu action or expanding or collapsing a behaviour refreshes the list without losing the surrounding inspector state.

## Behaviour context menu

The **⋮** button and the right-click menu on a behaviour header provide:

| Action | What it does |
| --- | --- |
| Edit Script | Opens the behaviour's script asset. |
| Reset | Resets the behaviour to its default values. |
| Save changes in PlayMode | Saves edits made during Play Mode and writes them back when Edit Mode is entered. |
| Remove | Removes the behaviour from the state machine. |
| Move Up / Move Down | Reorders behaviours in the list. |
| Copy | Copies the behaviour type and current values. |
| Paste Behaviour As New | Adds a new behaviour of the copied type to the state machine and pastes the values. |
| Paste Behaviour Values | Pastes the values into a behaviour of the same type. |

Actions that Unity cannot perform in the current state (for example **Save changes in PlayMode** outside Play Mode) are disabled. Labels use Unity's translations where available and the package's localization otherwise.

## Fallback

When the target is not a single `AnimatorStateMachine`, or when an exception occurs while building the view, Unity's native inspector is used. Turning off **Override Animator State Machine Inspector** in [Preferences](./Preferences.md) also restores the native inspector.

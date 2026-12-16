# Animator Parameter Curves

**Animator Parameter Curves** edits root Animator parameter curves stored in an `AnimationClip`. Unity's Animation window only officially exposes Float parameters, so this window makes adding and editing those curves direct.

Open it from:

- **Tools &gt; YKYToolkit &gt; Animator Parameter Curves**
- the Animation window tab context menu: **YKY Toolkit &gt; Animator Parameter Curves...**
- **Assets &gt; YKYToolkit &gt; Edit Animator Parameter Curves...**

![Animator Parameter Curves window](/yky-toolkit/animator-parameter-curves.png)

## Editing curves and keys

- Choose the **Animation Clip** and **Animator Controller**. Curves are written to the root `Animator` component; Float parameters are the officially supported type.
- **Existing Animator Parameter Curves** lists each parameter with all of its keyframes. Click a row to select that parameter; the × button removes the curve.
- The selected parameter name appears at the top of the editor card, followed by the controller parameter picker and name field with a Float/non-Float hint.
- Set **Frame**, **Value** and **Step key (constant)** before adding a key; **Add / Update Key** writes it at that frame. **Set Whole Clip** sets the whole clip to the value.
- **Keys of &lt;Parameter&gt;** lists every key with its frame/time and an editable **Value** field. Change a value and press Enter or leave the field to update the curve; the × button removes that key.
- The window refreshes itself while open: a 0.2 s poll plus Undo/Redo, project change and focus events keep curves, keys and controller parameters up to date when they are edited elsewhere.

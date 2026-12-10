---
title: Magic object names
nav_order: l0s005
---

# Magic object names
{: .no_toc }

---

# Definition

Magic object names are reserved placeholders that make step configurations independent of a specific VI or window name. Use a magic object name instead of an actual name in any supported object-name field.

Magic object names are case-sensitive and must be entered exactly as shown.


# Types

MacroAssert currently provides two magic object names:

| Name | Resolves to |
| --- | --- |
| `VI_ACTIVE` | The active or frontmost VI |
| `WIN_FOREGROUND` | The foreground or frontmost window |


## VI_ACTIVE

Use `VI_ACTIVE` anywhere a step requires a VI name. The value represents the VI that is currently frontmost.

MacroAssert resolves `VI_ACTIVE` as follows:

- In a LabVIEW Development System application instance, it calls `App.GetActiveVIRef`.
- In a LabVIEW Run-Time System application instance, it searches the VIs in memory and selects the VI whose `FP.IsFrontmost` property is `TRUE`.

**Note:** Steps that require a control name are configured to check the frontmost VI for the control using this magic object name. There is currently not an option to check non-frontmost VIs for the control name.


## WIN_FOREGROUND

Use `WIN_FOREGROUND` anywhere a step requires a window name. The value represents the window that is currently in the foreground.

MacroAssert obtains the foreground window by calling the `GetForegroundWindow` function in `user32.dll`.


# Remarks

Magic object names do not apply to steps that report or compare the active object itself:

- The <code>Boolean Assertion &rarr; VI Front Panel is Open</code> step does not accept `VI_ACTIVE` as a VI name.
- The <code>String Assertion &rarr; Frontmost VI Name</code> step does not accept `VI_ACTIVE` as a VI name.
- The <code>String Assertion &rarr; Frontmost Window Name</code> step does not accept `WIN_FOREGROUND` as a window name.
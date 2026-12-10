---
title: Known issues
nav_order: l0s006
toc: false
---

# Known issues

The following are known limitations in the current version of MacroAssert.

## Submacros and repeated steps

- When a [submacro](step-types/submacro.md) repeats, the status of its contained steps does not reset to **Not started** in the main window's step tree.
- A submacro reports only **Pass** or **Fail**. It cannot currently report partial pass/error states, or **Completed** when the submacro contains only action steps at the lowest level.
- If a submacro is aborted, it remains **In Progress** after the abort.
- For repeated steps of every type, the reported result is the result of the last run of that step. The tool does not yet aggregate or otherwise represent the results of earlier runs.
- Submacros and assertion steps do not currently apply the **Delay** parameter.

## Mouse and keyboard input

- Aborting a macro after a mouse **Hold** or keyboard **Key Down** action but before the corresponding release action can leave that mouse button or key pressed. MacroAssert does not ensure that all mouse buttons and keys are released.
- A macro can end while a mouse button or key is held, or the **Stop Step** can end the macro in that state.
- A keyboard **Key Down** action can simulate the configured abort key sequence. MacroAssert cannot distinguish an actual abort hotkey invocation from an abort sequence simulated by a step.
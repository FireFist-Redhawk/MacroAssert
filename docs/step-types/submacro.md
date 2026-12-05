---
title: Submacro
nav_order: l2s001
parent: Step types
---

# Window Action
{: .no_toc }

<details markdown="block">
  <summary>
    Table of contents
  </summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

# Description

A submacro step provides a way to execute another macro within the currently-running macro.

# Parameters

## Submacro Path

The path to the submacro to be executed. Relative paths are allowed if the higher-level macro has been saved.



# Remarks

If the submacro itself contains a **Repeat** parameter greater than 1, that number is ignored. The submacro executes the number times specified by the **Repeat** parameter on the **Enter Step** window.

The **Delay** parameter does not currently function for submacros.
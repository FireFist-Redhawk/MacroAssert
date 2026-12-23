---
title: System Exec Action
nav_order: l0s005
parent: Step types
---

# Timing Action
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

A System Exec action calls `System Exec.vi` using the specified parameters.

# Parameters

## Command Line

Indicates the command LabVIEW calls to run a program.

If the executable is not in a directory listed in the PATH environment variable, the command line must contain the full path to the executable. To use a command that must be executed directly from a command prompt window, insert cmd /c before the command.

## Standard Input

The text to pass to the command line as standard input.

## Working Directory

The file system directory from which you want to execute the command. You do not have to set working directory.

## Run Minimized?

Specifies whether the VI minimizes the run of your executable program.

## Wait Until Completion?

If `TRUE`, **Standard Input** is available as input to the command and standard output and standard error are available when the command finishes running. If `FALSE`, the command runs in the background and its input and output are not available.

## Expected Output Size

Used to improve memory efficiency. Use a number slightly larger than the output size you expect. The command runs if you exceed this size, but LabVIEW uses its memory less efficiently.

# Remarks

The generic **Repeat** parameter is not used in this step. The generic **Delay** parameter is still used, however.
---
title: Known issues
nav_order: l0s006
toc: false
---

# Known issues

- The addition of submacros was a major effort, and there are still several issues with them. A lot of the issues involve repeated submacros and reporting.
- Submacros and assertion steps do not currently use the **Delay** parameter associated with them.
- When a submacro repeats, the result of the contained steps do not reset to `Not started` in the tree on the main window.
- The result of a submacro is currently `Pass` or `Fail`; there is no mechanism no output the report value as partially passing/erroring or `Completed` if the submacro contains only action steps at the lowest level.
- If a submacro is aborted, the result will still be `In Progress` after the abort.
- For repeated steps of all types, the result reported is the result of the last run of the step. I am still trying to figure out the best way to report the results of repeated steps.
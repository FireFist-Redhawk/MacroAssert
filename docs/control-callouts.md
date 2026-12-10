---
title: Control callouts
nav_order: l0s004
---

# Control callouts
{: .no_toc }

---

# Introduction

Many step subtypes require a control name. If only one control has that label on the front panel, enter its label directly.

In more complex front panels, multiple controls can have the same label. This commonly occurs when controls are placed in clusters or subpanels. Qualified control names distinguish one of these controls by specifying its container.


# Qualified notation

Use double colons (`::`) to separate a container name or class from a control name:

| Notation | Qualifies by | Example |
| --- | --- | --- |
| `[CONTAINER_LABEL]::[CONTROL_LABEL]` | Container label | `Dbl Click::Delete Step` |
| `@[CONTAINER_CLASS]::[CONTROL_LABEL]` | Container class | `@Cluster::Delete Step` |

For example, on the main MacroAssert front panel:

![Main panel with controls that have duplicate labels](assets/images/macroassert-control-callouts-1.png)

The **Dbl Click** cluster contains a **Delete Step** button. The front panel also contains a **Delete Step** button. If a step calls out `Delete Step` by itself, MacroAssert finds multiple controls and reports an error.

## Qualifying by container label

Use a container label when the container name distinguishes the control:

`Dbl Click::Delete Step`

This is the most specific option. It no longer identifies the control if the container label is renamed.

## Qualifying by container class

Use a container class when the control should remain identifiable after a container is renamed:

`@Cluster::Delete Step`

The `@` prefix indicates that `Cluster` is the container class rather than its label. This option is less specific. If the front panel contains multiple clusters with a **Delete Step** button, qualify the desired cluster by label instead: `Dbl Click::Delete Step`.

## Nested containers

Combine container qualifiers to address controls nested more than one level deep. For example:

`@SubPanel::Settings::Delete Step`

This addresses the **Delete Step** control inside a cluster labeled **Settings**, within a subpanel.


# Remarks

Identifying controls inside subpanels is not fully implemented when running against a remote application instance.
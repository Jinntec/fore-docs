---
title: "<fx-undo>"
date: 2026-12-14T12:00:00+01:00
tags: [elements actions]
weight: 130
---

### Description

Restores the instance data as it was before the last step, then recalculates and refreshes.

Needs the `undo` attribute on [`<fx-model>`](/elements/model/model), which also
describes [what a step is](/elements/model/model#undo-and-redo). Without a step to undo nothing happens.

```html
<fx-trigger>
    <button>Undo</button>
    <fx-undo></fx-undo>
</fx-trigger>
```

### Attributes

Only the [common action attributes](/elements/actions).

### Events

| Event | Description | Details |
|-------|-------------|---------|
| undo-done | dispatched after a step was undone | `canUndo`, `canRedo` |

### Examples

* [Undo and redo]({{% siteparam "demoUrl" %}}undo-redo.html)

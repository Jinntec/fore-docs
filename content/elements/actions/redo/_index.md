---
title: "<fx-redo>"
date: 2026-12-14T12:00:00+01:00
tags: [elements actions]
weight: 131
---

### Description

Applies the last undone step again, then recalculates and refreshes.

Needs the `undo` attribute on [`<fx-model>`](/elements/model/model), which also
describes [what a step is](/elements/model/model#undo-and-redo). Without a step to redo nothing happens.

```html
<fx-trigger>
    <button>Redo</button>
    <fx-redo></fx-redo>
</fx-trigger>
```

### Attributes

Only the [common action attributes](/elements/actions).

### Events

| Event | Description | Details |
|-------|-------------|---------|
| redo-done | dispatched after a step was redone | `canUndo`, `canRedo` |

### Examples

* [Undo and redo]({{% siteparam "demoUrl" %}}undo-redo.html)

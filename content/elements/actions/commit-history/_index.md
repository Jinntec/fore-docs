---
title: "<fx-commit-history>"
date: 2026-12-14T12:00:00+01:00
tags: [elements actions]
weight: 132
---

### Description

Draws a line in the undo history. It changes no data and creates no step.

Typing in a control is one step until the control loses the focus. `<fx-commit-history>` ends
that step early, so that the next keystroke starts a new one, eg. for a checkpoint in a long
text.

```html
<fx-trigger>
    <button>Checkpoint</button>
    <fx-commit-history></fx-commit-history>
</fx-trigger>
```

With the `clear` attribute it forgets the whole history, both undo and redo. Use this where
the data is exchanged for something undo must not lead back to, such as another document. The
action chain it is part of does not become a step either.

```html
<fx-action>
    <fx-send submission="load-document"></fx-send>
    <fx-commit-history clear></fx-commit-history>
</fx-action>
```

Needs the `undo` attribute on [`<fx-model>`](/elements/model/model#undo-and-redo).

### Attributes

| Name  | Description | Default |
|-------|-------------|---------|
| clear | boolean attribute - forget the history instead of ending the current step | false |

Plus the [common action attributes](/elements/actions).

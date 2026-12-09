---
title: "<fx-group>"
menuTitle: "<fx-group>"
date: 2026-12-08T23:16:22+01:00
tags: [elements, ui]
weight: 22
---

## Description

Groups UI elements and can set a common binding context for them. The group
handles relevance for its whole subtree.

When `ref` is set, it becomes the context node for all child elements. Their
`ref` expressions are then evaluated relative to the group's node. Without
`ref`, the group just structures the page. This is allowed and causes no
warning.

`fx-group` extends [`fx-container`]({{% ref "/elements/ui/container" %}}).
Like every container, it reacts only to the `relevant` facet of its bound
node, not to value, validity, `required` or `readonly`.

## Attributes

| Name | Description | default |
|------|-------------|---------|
| ref | (optional) XPath binding. All children inherit this node as their context. | - |
| context | (optional) Custom context node for XPath evaluation. | - |
| collapse | Marks the group as collapsible. It is reflected as an attribute and is meant to be used with CSS. The element adds no collapse behavior itself. | `false` |
| on-demand | Hides the group until it is activated, for example from an [`fx-control-menu`]({{% ref "/elements/ui/control-menu" %}}). | - |

`fx-group` also accepts the standard HTML global attributes (`id`, `class`,
`data-*`, `aria-*`, …).

## Content

An `fx-group` may contain:

* plain HTML elements
* all UI elements (`fx-control`, `fx-output`, `fx-trigger`, `fx-repeat`,
  `fx-switch`, nested `fx-group`, …)
* action elements
* `fx-var`

## Relevance

If the bound node is non-relevant or does not exist, the group gets the
`nonrelevant` attribute. The default Fore CSS hides it with
`display: none`. The group is also made `inert`, so neither the keyboard nor
assistive technology can reach anything inside it. Once the node becomes
relevant again, the group gets the `relevant` attribute and is shown again.

```html
<fx-group ref="address">
    <fx-control ref="street"><label>Street</label></fx-control>
    <fx-control ref="city"><label>City</label></fx-control>
</fx-group>
```

In this example both controls bind to `address/street` and `address/city`.
If there is no `address` node, or a `relevant` bind makes it non-relevant,
the whole section is hidden.

## On-demand groups

A group with `on-demand` is hidden at first. When it is activated, the
`on-demand` attribute is removed and the group is shown. If it is bound, it
is refreshed. Finally it dispatches a `show-group` event. Groups that were
on-demand from the start get a button that hides them again.

## Events

| Name | Description |
|------|-------------|
| enabled | Dispatched when the group becomes relevant. |
| disabled | Dispatched when the group becomes non-relevant. |
| show-group | Dispatched when an on-demand group is activated. |

## Accessibility

The group sets `role="group"` on itself. Give it an accessible name with
`aria-label` or `aria-labelledby` when the grouping is meaningful to the
user. On-demand menus and the hide button use this name, too.

## Examples

* [Group relevance]({{% siteparam "demoUrl" %}}group-relevance.html)
* [Binding]({{% siteparam "demoUrl" %}}binding.html)
* [Nested binding]({{% siteparam "demoUrl" %}}binding-nested.html)
* [Master/Detail]({{% siteparam "demoUrl" %}}master-detail.html)

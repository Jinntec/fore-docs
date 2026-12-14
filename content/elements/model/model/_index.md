---
title: "<fx-model>"
date: 2022-05-20T16:08:59+02:00
tags: [model, fx-model]
weight: 1
---

## Description

The model is responsible for:
* creating and maintaining the Main Dependency Graph (MDG). 
* creating ModelItems for bound data nodes
* calculation 
* validation

This is done with the help of <a href="/elements/model/bind" >bind</a> elements.

The `<fx-model>` element is a direct child of `<fx-fore>` and is itself a container for:
* one or more `<fx-instance>` elements
* zero, one or more `<fx-bind>` elements
* zero, one or more `<fx-submission>` elements
* zero, one or more `<fx-function>` elements

> Warning: `<fx-model>` must be in front of Fore UI elements due to not fully understood Web Components behaviour.  

```
<fx-fore>
    <fx-model>
        <fx-instance><fx-instance>
        <fx-instance id="second"><fx-instance>
        <fx-instance id="third"><fx-instance>
        
        <fx-bind></fx-bind>
        <fx-bind></fx-bind>
        ...
        
        <fx-submission id="load"></fx-submission>
        <fx-submission id="save"></fx-submission>
    </fx-model>
    <!-- UI here -->
</fx-fore>
```


If there's more than one `<fx-instance>` or `<fx-submission>` you need
to add an `id` attribute for identification.

## Attributes

| Name | Description | Default |
|------|--------------|---------|
| undo | boolean attribute - if present, enables [undo and redo](#undo-and-redo) for this model. Without it no instance data is ever copied for the history. | false |
| undo-depth | maximum number of steps kept. Only takes effect together with `undo` and a positive number. | 50 |
| undo-instances | space-separated ids of the instances undo applies to. `default` names the first instance. Only takes effect together with `undo`. | all instances |

## Undo and redo

With the `undo` attribute the model keeps a history of its instance data, which the
[`<fx-undo>`](/elements/actions/undo), [`<fx-redo>`](/elements/actions/redo) and
[`<fx-commit-history>`](/elements/actions/commit-history) actions work on.

A step is

* one outermost action - everything an `<fx-action>` changes is undone at once
* the typing in a control, until the control loses the focus or `<fx-commit-history>` runs
* an upload, or reordering by drag and drop

A change of data after an undo discards the steps which could have been redone.

### Limiting undo to some instances

An application often keeps data which undo should not touch, such as the selected tab, a
search term or a large lookup list. List the instances which undo applies to:

```html
<fx-model undo undo-instances="order">
    <fx-instance id="order" src="order.xml"></fx-instance>
    <fx-instance id="ui" src="ui.xml"></fx-instance>
    <fx-instance id="products" src="products.xml"></fx-instance>
</fx-model>
```

* Only the listed instances are copied and restored, which keeps the history small.
* A change which leaves all of them as they were is no step, and what was undone can still be redone.
* List all instances which one action changes together, eg. `undo-instances="order stock"`. An
  instance which is not listed stays as it is on undo.
* An id which no instance of the model has is reported on the console.

A nested `<fx-fore>` whose model has no instances of its own uses the history of the model
around it, and therefore its settings.

For keyboard shortcuts see the `keyboard-shortcuts` attribute of
[`<fx-fore>`](/elements/fore).

## Events

| Event | Description | Details
| ------------ | --- | --- |
| model-construct | first event to be emitted by Fore | - |
| model-construct-done | emitted when model has been initialized | - |
| rebuild-done | when a rebuild has taken place | 'maingraph' - the maingraph object being used
| recalculate-done | when a recalculation has taken place | 'subgraph' - the subgraph object being used

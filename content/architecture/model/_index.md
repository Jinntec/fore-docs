---
title: "The model"
linkTitle: "The model"
description: "The model of Fore as a module that knows nothing of the page, and what changed compared to dev."
tags: [architecture, model, changeset]
---

# The model of Fore: what changed compared to `dev`

Branch `model-changesets`, 28 commits on top of `dev` (which has not moved since). This describes the
architecture before and after, what the new one buys, what it costs, and what is left. The rules the
model follows are in `doc/model-semantics.md`, the working log in
`doc/model-changesets-plan.md`, user-visible changes in `CHANGELOG.md`
(section *Unreleased*).

## In one paragraph

On `dev` the model is custom elements: `fx-model`, `fx-bind` and the model items are tied to the
page, and every change reaches the UI by the model calling into it. On this branch the model is a
module (`src/model/`) that knows nothing of the page. It computes, and it returns what happened as a
**changeset**. `fx-model` and `fx-bind` became thin elements around that module, `fx-fore` refreshes
from the changesets, and the same module runs in Node without a browser: with actions, submissions
and injected network and storage.

## Before and after

```
dev                                          model-changesets

 fx-fore (page)                               fx-fore (page)
   |  refresh                                   |  takes changeset      refresh-done {changes}
   |                                            v
 fx-model ---notify()---> controls            fx-model  ---- thin element ---+
 fx-bind                  (observers)         fx-bind                        |
   |                                                                         v
 ModelItem  (knows fore, observers,           src/model/  (no page, no DOM globals)
   |         boundControls, bind elements)      model-state   items, rebuild, recalculate, revalidate
 xpath-evaluation  (finds instances,            changeset     what happened since the last look
   |         repeats, functions via the page)   model-item     value + facets of one node
 repeats and bind elements each create          bind-graph    dependencies of facets
 their own model items                          xpath         XPath on an explicit evaluation context
                                                actions       setvalue, insert, delete, send ...
                                                submission    serialize, send, replace (adapters)
                                                create-model  the model without a page
```

| Aspect | `dev` | `model-changesets` |
|---|---|---|
| Where the model lives | `fx-model`, `fx-bind`, `modelitem.js`, `xpath-evaluation.js` (page-bound) | `src/model/`, shared by `fx-model` and `createModel()` |
| Model → UI | the model calls `notify()`, `addToBatchedNotifications()` on the page | the model calls nobody; the page takes a changeset |
| Who creates model items | bind elements, repeats, controls, actions, each its own way | only the model (`createModelItem`); the page asks it |
| Item ↔ node | matched by path/position on rebuild | the item follows its node, also when the node moved |
| XPath context | found through the page (`fx-fore`, DOM lookups) | an explicit evaluation context handed in |
| Rebuild of structure | after insert/delete the next full update | one deferred rebuild at the end of the action |
| Runs without a browser | no | yes (`createModel`, tested in Node) |
| Actions, submissions | elements only | also plain definitions: `run()`, `runAsync()`, `submit()` |
| Tests of model behaviour | through a page in Chrome | in Node, plus property tests |

Size: `fx-model.js` 1458 → 811 lines, `fx-bind.js` 687 → 402, `xpath-evaluation.js` shrinks to a page
adapter (854 lines); `modelitem.js` is a two-line re-export. The logic moved to `src/model/` (about
4900 lines, of which `xpath.js` is 1700 and `model-state.js` 1100). `src/model/` imports nothing from
the page; `test-node/boundary.test.js` pins that.

## The pieces

**Shared computing (`model-state.js`).** A mixin, `withModelState`, holds what `fx-model` did:
model items and their indexes, rebuild, recalculate, revalidate, structure changes, deletion.
`fx-model` (an element) and `createModel()` (plain) both use it, so there is one implementation of
the semantics rather than a page version and a test double.

**Changeset (`changeset.js`).** The model records which items it touched or removed. The client takes
them as one object:

```js
{ items, removed,                              // the model items behind the entries below
  values:    [{ path, old, new }],             // items whose value differs
  states:    [{ path, relevant, readonly, required, valid }],  // effective states, incl. inherited
  structure: [{ type: 'remove' | 'move' | 'add', path, from?, value? }],
  errors, effects }                            // headless operations only
```

A client applies `structure` in the order remove, move (all at once), add; `values` and `states`
use the new paths. `fx-fore` is the one client on a page: at the start of a refresh it takes the
changeset, queues the observers of what changed, and passes the changeset on in `refresh-done`.

**Items follow their nodes.** On `dev` a rebuild matched old and new items by position, so after
rows were inserted or removed a control could end up with the item of another node, and `initial`
could overwrite the wrong value. Now a rebuild reuses the item of the same node (or lens, for JSON),
and paths are renumbered at once after structure changes.

**One way to create items.** `FxBind.createModelItem()` is gone. The model creates items; binds,
repeats and controls ask for them (`model.getModelItem(node)`, `FxModel.lazyCreateModelItem()`).
The "dewey" path rewrite for repeat rows (`item[3]_1`) is gone: paths are real paths.

**Explicit evaluation context (`xpath.js`, `evaluation-context.js`).** Expressions are evaluated
against instances, variables, namespaces, repeat indexes and an error sink that are handed in. On a
page `xpath-evaluation.js` builds that context from the DOM. Headless, the caller builds it.

**Headless model (`create-model.js`).** Instances and bind definitions in, changesets out:
`setValue`, `insert`, `delete`, `validate`, `item`, `run`, `runAsync`, `submit`. Actions
(`actions.js`) are plain objects with `if`, `while`, `iterate` and `context`, run as one block with
one update cycle at the end, like on a page. What a page would do outside the model (`message`,
`load`) comes back as `effects`. Submissions (`submission.js`) get the network, storage and the XML
DOM as injected functions: `http({url, method, headers, body})`, `storage`, `xmlDom`.

```js
import { createModel } from '@jinntec/fore/model';   // dist/fore-model.js, runs in Node

const model = createModel(
  {
    instances: { default: { xml: parseXml('<order><qty>2</qty><price>5</price><total/></order>') } },
    binds: [{ ref: 'total', calculate: '../qty * ../price' },
            { ref: 'qty', constraint: '. > 0', alert: 'too few' }],
    submissions: { save: { resource: '/orders', method: 'post', done: [/* actions */] } },
  },
  { xmlDom, http },
);

model.setValue('qty', 6);        // { values: [qty 2→6, total 10→30], states: [], structure: [], errors: [] }
model.validate();                // { valid, invalid: [{ path, reason, alerts }], ... }
await model.runAsync([{ type: 'setvalue', ref: 'qty', text: '9' }, { type: 'send', submission: 'save' }]);
```

`examples/node-validation/` is a server that checks received data this way.

## Advantages

1. **Testable without a page.** A model test is: definition and data in, operation, expected
   changeset out. No fixture, no waiting for events, no Chrome. 88 model tests run in about a second
   in Node (`npm run test:model`).
2. **Evidence of correctness, not only examples.** Property tests (fast-check) generate binds,
   data and sequences of writes, inserts, deletes, action blocks and instance replacements, for XML
   and JSON, and check two properties: after any sequence, the incrementally maintained model equals
   a model newly set up on the current data; and applying the changesets, in order, to what a client
   first read yields the model's values and states. This is testing, not proof: it speaks for what the
   generators produce (limits are listed in `model-semantics.md`).
3. **It found real bugs, in the page as well.** Among them: items matched to the wrong node after
   structure changes; facets computed before the calculated value they read after several writes;
   facets left stale when an expression reads its own empty node, failed once, or reads `.` in JSON;
   `0`, `''`, `false` JSON values failing as "context is absent"; constraints on JSON instances and on
   inner binds without `ref` silently ignored; required on JSON ending in a `TypeError`; spurious
   `Cyclic` errors with several constraints; binds with value-dependent `ref` not selecting anew.
   All are fixed, with page tests where the page was affected.
4. **One implementation.** Page and headless model share their computing, so a server's second-level
   validation runs the rules the form runs, and a change to the semantics changes both.
5. **A simpler contract for clients.** The UI no longer needs hooks the model calls; it reads one
   object. The same changeset drives the refresh, the debugger (new **Changes** tab, and the
   **Performance** tab now records every update cycle, not only `updateModel()`), logging, or a
   server response.
6. **More XForms-conformant.** Actions leave readonly data alone; validation ignores nodes that are
   not relevant; `select` follows values; new nodes get their facets at the end of the action. The
   behaviour is written down (`model-semantics.md`) and pinned in tests.
7. **Faster where it matters most** (below).

## Performance against `dev`

A repeat of 1,000 rows with `required`, `constraint` and `calculate` binds, headless Chrome, medians
of 5 runs in ms, the same benchmark file on both branches:

| 1000 rows | dev | branch |
|---|---|---|
| Load (until `ready`) | 839 | 347 |
| Change one value | 167 | 185 |
| Insert a row | 167 | 150 |
| Delete a row | 259 | 240 |
| Full `updateModel()` plus refresh | 1012 | 296 |

Loading and full updates are faster because rebuilds no longer waste work (items follow nodes;
sibling positions are cached while binds select and while dependencies are collected again).

Insert and delete were first about twice as slow (372 and 450 ms), because every structure change
rebuilt all binds and computed everything again. Now, after nodes came or went, the model computes
only the facets of new items and those which read the children of the changed node (the graph notes
which facets list the children of which node), and keeps the states of the other items. A change is
therefore as cheap as the number of facets it can affect, not as the size of the form. Binds with
`whitespace`, a `ref` selecting by values, JSON instances and callers which do not say where nodes
came or went still compute everything. The rebuild of the binds itself is still done for all of them, but what facets read (the
expensive part of it) is taken from the rebuild before for all expressions which do not depend on values,
unless they listed the children of a changed node (`cachedReferences()`). The properties of `model-semantics.md` check this path
(`without whitespace or predicates` generates binds reading the children of the changed nodes).

Facets which can change without a node they read changing are computed after every insert and delete:
those using `index()`, `depends()`, `event()`, `now()`, `random()` or a function with a prefix of its
own. With all 1000 rows calculating through `index()` or such a function, an insert takes about
170 to 180 instead of 115 to 120 ms, a delete about 270 instead of 210 ms.

### Larger forms with a sum and four kinds of binds

A second benchmark, to see how the numbers grow: a repeat of N rows, each with a `calculate`
(`qty * price`), a `required` and a `constraint` on `qty`, a `readonly` depending on a value, and a
`sum()` over all rows. Milliseconds per action, medians of three runs, headless Chrome, the same
test file on both branches:

| rows | | load | setvalue | insert | delete |
|---|---|---|---|---|---|
| 200 | dev | 185 | 31 | 27 | 9 |
| 200 | branch | 157 | 22 | 24 | 11 |
| 1000 | dev | 1088 | 66 | 78 | 40 |
| 1000 | branch | 525 | 56 | 68 | 48 |
| 3000 | dev | 6219 | 142 | 211 | 116 |
| 3000 | branch | 1390 | 125 | 201 | 166 |

- **Load** is 1.2 to 4.5 times faster, and the gap grows with the size: `dev` is not linear here.
- **Setvalue** is on par. It was up to 1.8 times slower until a facet whose reads depend on values
  (`sum(x[...])`, `!`, `if`) stopped removing and adding all its dependency edges each time it was
  computed: the graph keeps its edges as lists, so that was quadratic. Only the edges which differ
  are changed now (`rewireFacet()`).
- **Insert** is on par with `dev`, **delete** takes about 1.2 to 1.4 times as long, with new rows
  getting their facets, which on `dev` they did not. Both selected everything anew after nodes came
  or went. Now a bind whose `ref` is a plain path of child and attribute steps (`qty`, `a/b/@c`)
  reuses what it selected below every row which did not change: the model knows the nodes nodes
  came or went below, and their ancestors, and only these are selected anew. Paths of nodes are
  built from the path of their parent while the rebuild runs. Binds with predicates, `..` or other
  axes select anew, as does a rebuild which does not know where nodes changed.

What is left of a delete at 3000 rows is entering every selected node with its facets into the
dependency graph again. Positional paths (`item[2]`) shift for all rows after the changed one, so
the graph is built again as a whole. Keeping it between rebuilds needs a graph keyed by node
instead of by path; this is not done. `test/rebuild-reuse.test.js` pins that new and old rows get
their facets and that a child added to an old row is still selected.

## What existing pages notice

Listed in `CHANGELOG.md`; the ones that can change what a form shows or accepts:

- Actions have no effect on readonly data (declared, calculated or inherited) and log a warning.
- Validation ignores nodes that are not relevant: forms may accept data they rejected before.
- Two kinds of `constraint` that were ignored now count (JSON instances; inner binds without `ref`):
  forms may reject data they accepted before.
- `fx-submission validate="true"` validates only the data submitted.
- Binds with value-dependent `ref` select anew when values change, so states that were stale are
  now current.
- New rows from `fx-insert`, `fx-append`, `fx-insertchild`, `fx-setattribute` show `required`,
  `readonly` and calculated values at the end of the action; `rebuild-done` is dispatched after such
  actions if the model has binds.
- Removed: static `FxBind.createModelItem()`, the `item[3]_1` style paths, `ModelItem.notify()`
  reaching the page directly (the page takes changesets).
- Outside code that called `model.takeChanges()` would starve the page: `fx-fore` is its only
  intended consumer.

- Actions without effect on readonly data include `fx-insert` without `ref` and `context` on
  `create-nodes` forms, and attributes of the submitted root which are not relevant are not sent.

## Before merging and releasing

- **Try real pages.** Build the branch (`npm run build`) and run applications against `dist/fore.js`.
  Tests and demos do not cover everything pages do. Look first at pages which insert or delete rows,
  which declare `readonly` and write with actions, which have constraints on JSON instances or on
  inner binds without `ref`, and at large forms.
- **Check the behaviour changes** above and in `CHANGELOG.md` (*Unreleased*): several change what an
  existing form shows or accepts.
- **Choose the version accordingly.** A public method is removed (`FxBind.createModelItem()`) and
  forms may behave differently, so a major release (6.0.0, from 5.2.0) is suggested rather than a
  minor one.
- **Merge into `dev` after review** of the pull request by a second person.

## Insert in the model and on a page

The model has one method for inserting, `insert(spec)`; a page has `fx-insert`, `fx-append` and
`fx-insertchild`. **The same insert gives the same data and the same error message in both.** A
second layer of validation can read a page on a server, take the model out of it and run the same
actions: what it does must never differ from what the page did. `test/insert-parity.test.js` runs
`fx-insert` on a page and `insert()` of the model with the same attributes, on the same XML and
JSON data, and compares the data and the messages. A difference is a bug in one of them.

`insert(spec)` takes `ref`, `origin`, `at`, `position`, `context` and `keepValues`, like the
attributes of `fx-insert`:

- `at` is 1-based, a number or an expression. Out of range is the first or the last node; no `at`
  is the last. `position` is `before` or `after`; for a JSON array also `first` and `last`.
- `context` is where every expression starts, and the parent if `ref` selects nothing (default: the
  root). The new node goes next to the node `ref` selects, also with a `context`.
- Without `origin` the last node or array member is copied and emptied, unless `keepValues`.
  `origin` is an XPath expression selecting the node to copy, or a node. For JSON it is a value, a
  JSON literal (`{...}`) or a lookup (`?a?b`).
- A `ref` which selects nothing appends to `context` or the root. A multi-step `ref` (`a/b`) does
  not create `a`.
- For JSON `ref` names the array (`?rows`), or one of its members (`?rows?2`) next to which the
  value goes. `?rows?*` and anything which is not a lookup name no array.

What goes wrong is said in the same words on both sides, from `src/model/messages.js`: the model
lists it in `errors` of its result, a page dispatches an `error` event on the action and logs a
warning.

| refused because | message |
|---|---|
| nothing to copy | `nothing to insert for '<ref>'` |
| `ref` names no array (JSON) | `'<ref>' selects no array` |
| readonly data | `'<ref>' is readonly and cannot be inserted into` |
| next to an attribute | `nodes cannot be inserted next to an attribute` |

**What only a page does.** The model reports what changed as a changeset (`structure`,
`restructured`); everything below needs a page, and is not part of `insert()`:

- Setting the `index` of a repeat (`at="index('id')"` or the enclosing repeat), and the `insert`,
  `index-changed` and `execute-action` events which repeats use for their rows.
- `origin="#repeat-id"`, the data template of a repeat in create-nodes mode, and creating the
  missing parent steps of a `ref` there.
- JSON from `<template>` elements in the markup (`template="id"` or inline), and `fx-append`, which
  builds a node from the markup of a template, and `fx-insertchild`, which creates an element by
  name.

A server which runs the actions of a page has to hand such an `origin` over as a node or a value.

Both go through the same primitives: `insertIntoArray()` for JSON, `emptied()`/`emptiedJson()` for
the cleared copy, `clampedIndex()` for `at`, `structureChanged()` to tell the model which nodes
came or went (it records their element names for the page, `structureNames`), and
`refuseReadonly()`/`isReadonly()` for readonly data.

### Delete and setvalue

`fx-delete` and `fx-setvalue` are held to the model's `delete` and `setvalue` by
`test/delete-parity.test.js` and `test/setvalue-parity.test.js` in the same way, for XML and JSON
data, readonly data included (`'<ref>' is readonly and cannot be deleted` / `... written to`). Two
rules the model shares with the page: the `value` of a `setvalue` is evaluated at the node it
writes to, and a value which is a JSON member writes the member's value. A `ref` which selects
nothing does nothing and says nothing, as does a `delete` of the root element.

### Toggleboolean and setattribute

`fx-toggleboolean` and `fx-setattribute` are held to the model by
`test/toggle-setattribute-parity.test.js`. Both do nothing, quietly, if `ref` selects no node. The
`name` (`{expr}` parts) and `value` of a `setattribute` are evaluated at the element the attribute
is set on, like the `value` of a `setvalue` at its bound node: from `item[1]` the sibling's
attribute is `../item[2]/@x`. A readonly element or attribute is refused with
`'<ref>' is readonly and cannot be written to`; `ref` selecting something which is no element says
`referenced item is not an element`.

### Insertchild and append

`insertChild({parent, child, position})` of the model (action type `insertchild`) does what
`fx-insertchild` with a `child` does: it creates an empty element in the namespace of `parent`, as its
first or last child; `{expr}` parts of the name are evaluated at the context.
`test/insertchild-parity.test.js` holds both to the same data and messages
(`parent '<expr>' does not select an element`, `'<name>' is not a valid element name`,
`'<parent>' is readonly and cannot be inserted into`). With an `origin`, `fx-insertchild` is an
`fx-insert` and is covered by its tests.

`fx-append` is page only and has no model counterpart: it builds the new node from the markup of the
`fx-repeat` template, which a model without a page does not have. Use `fx-insert` for what a server
has to repeat.

## What is not done

- `fx-insert` still places nodes itself (repeat index, templates, create-nodes); the model's
  `insert()` is held to the same results by a parity test, see [insert in the model and on a
  page](#insert-in-the-model-and-on-a-page). Page actions do not build the plain definitions yet. The
  same holds for `fx-append`, which is page only (see below).
- `fx-submission` has its own pipeline next to `submitData()` (`src/model/submission.js`). Only the
  relevance filter (`relevantCopy()`) is shared; the page-only `replace` modes, events and headers
  are not.
- Not in the model: `fx-var`, `event()`, undo, custom function libraries.
- Not covered by the properties: `initial`, expressions depending on more than the instances
  (`now()`, host functions), cycles (rejected), a few JSON
  expression shapes (see `model-semantics.md`).
- Repeats add and remove rows from the `insert` and `deleted` events, which page authors may also
  listen to, and since the model reports `restructured` in its changesets, also when nodes came or
  went without those events (a submission, a script, `model.deleteNodes()`). The events handlers
  still do the work for the actions (index handling, windows); only repeats whose nodeset differs
  from their rows are refreshed on `restructured`.
- The selection of all binds is evaluated again after insert and delete (see performance).
- A calculated node stays readonly even with `readonly="false()"`, which XForms 2.0 (Fore's
  reference, though not final) allows to override.
- Validation by `fore-server` is a later step; the Node example shows what it will call.
- Demos of the model without markup: `demo/headless-model.html`, and in Node `demo/headless-model-node.html`.

## Verifying it yourself

```bash
npm test                    # browser tests, 1214
npm run test:model          # model in Node, incl. property tests
FC_RUNS=20000 FC_SEED=random npm run test:model     # search further
npx cypress run             # with `npx vite --port 8090` running
node examples/node-validation/server.js
```

Where to read: `src/model/` (start with `changeset.js` and `create-model.js`),
`test-node/` (model tests, `model-properties.test.js`), `src/fx-fore.js` (`_takeModelChanges`),
`tools/debug/fx-debugger.js` (Changes tab).

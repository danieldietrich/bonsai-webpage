---
name: write-widget
description: Build interactive UI from markdown in a bonsai document: charts, forms, tables, controls, UI generated for a task. Triggers: widget, interactive block, render a fenced code block as UI.
---

## Source
- widget state = markdown in the document, no state elsewhere
- widget = fenced code block at the top level, info string's first word = kind: ```` ```chart ````
- fence content = data the widget parses, JSON unless the user names a format

## Register
- `document.widgets.register({ kind, mount, styles? })` returns `Dispose`, kind `[a-z][a-z0-9-]*`, new in the document
- find fences → `document.widgets.fences()`: `{ key, kind, range }` in document order; a key stays through edits around and inside its fence, a new fence gets a new key
- `mount(root, context)` returns `{ update?(source), dispose() }`
- `root`: fresh element in the view's `<bonsai-widget>` host, light DOM: fill it, it inherits the view's font and colors, never `customElements.define`, no `<style>` of its own
- look or state CSS can express (`:hover`, `:checked`, `:has()`, `<details>`) → `styles`, no listener
- `styles`: CSS text scoped to the host (`:scope`), in layer `bonsai.widget`: beats the view's CSS, unset properties inherit from the view; none of the view's styles → start with `* { all: revert; }`; options for pages → custom properties `--<kind>-*`
- `context`: `source`, `document`, `key`, `id(name)`, `write(source)`, `shared`
- element ids → `context.id(name)`: unique per instance and view, for `<label for>` and `aria-*` references
- no `update` → a source change disposes and mounts again

## Views
| view | shows by default | widget appears |
|---|---|---|
| preview | every kind | in place of the fence |
| editor | none | nowhere, the fence stays text; a part mounts hosts of its own |
| custom view | none | where the view mounts hosts |

- a view's kinds → `createPreview(element, doc, { widgets: ['chart'] })`, `createEditor(element, doc, { widgets })`; more at run time → `view.widgets.show(['chart'])`, returns `Dispose`
- not shown in a view → the view shows the fence as without the widget
- one instance per view: saved state lives in the fence, never in the instance
- state shared across views but not saved (open tab, playback position, scroll) → `context.shared`: `get()` (a new instance starts from it), `set(value)` calls every instance's `on('change', handler)`, this one's too; plain data; gone with the fence, never in the text
- an edit around the fence keeps the instance and its DOM: focus, scroll, media keep going

## Host in a view
- `view.widgets.show(['chart'])`, then per fence: an element with attributes `kind` and `key` from `document.widgets.fences()`, `view.widgets.mount(host)` returns `Dispose`
- the host's children belong to the widget, place the host anywhere in the page
- fence gone, kind unregistered, kind hidden → the widget is disposed, the host stays empty

## Fence-free items
- UI whose state isn't content (toolbar button, navigation entry, a question for the user) → no fence, a view item
- `view.items.slots()` → the slots a view offers, none in the editor and the preview
- `view.items.add({ slot, order?, styles?, mount })` returns `Dispose`; `mount(root, { document, id })` returns `{ dispose() }`
- the action it offers → `document.commands.run(id, args)`
- an agent's item → through `view.scope(agentName)`, gone with the agent's scope

## Write back
- user changes the widget → `context.write(source)`: replaces the fence content, one undo step, origin `widget:<kind>`
- every view's instance then gets `update(source)`
- fence inside a list or quote → `write` throws

## Events
- events bubble from the widget through the view and the page, as on any page; tell the page something → `root.dispatchEvent(new CustomEvent('<kind>-<name>', { bubbles: true, detail }))`
- handled a key or copy → `event.preventDefault()`: bonsai's listeners (page keys, the preview's copy) skip it, the page still sees it
- nobody above may see it → `event.stopPropagation()`
- user-triggerable action of bonsai → `context.document.commands.run(id, args)`

## Lifecycle
- `dispose` → remove listeners, timers, observers, workers
- `mount`, `update` or `dispose` throws → reported as `document.on('error')`, the other widgets keep running
- heavy computation → Web Worker, terminate in `dispose`

## Test
- `const doc = createDocument({ text })`, `createPreview(element, doc)`, `doc.widgets.register(widget)`
- assert `element.querySelector('bonsai-widget button')`, `doc.text` after an interaction

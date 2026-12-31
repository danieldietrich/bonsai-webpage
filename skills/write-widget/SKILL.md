---
name: write-widget
description: Build interactive UI from markdown in a bonsai document: charts, forms, tables, controls, UI generated for a task. Triggers: widget, interactive block, render a fenced code block as UI.
---

## Source
- widget state = markdown in the document, no state elsewhere
- widget = fenced code block at the top level, info string's first word = kind: ```` ```chart ````
- fence content = data the widget parses, JSON unless the user names a format

## Register
- `view.widgets.register({ kind, mount, styles? })` returns `Dispose`, kind `[a-z][a-z0-9-]*`, new on the view: the view shows the kind's fences as the widget
- the one programmatic way: per view, `preview.widgets.register(widget)` and the same on every other view showing it; in a root → `root.views.<name>.widgets.register(widget)`
- in an extension → declare it: `widgets: [widget]` in the manifest, registered on every view of the root: write-extension skill
- find fences → `view.widgets.fences()`: `{ kind, range }` of the kinds registered on the view, in document order
- the fence object is the fence's identity: every view of the document hands out the same object as long as the fence lives, through edits around and inside it; compare with `===`, key a `Map` by it; a new fence, a changed kind, a fence brought back by undo → a new object
- `fence.range` → live, where the fence is now with its fence lines, `undefined` once it is gone; never store its offsets
- kinds of a view → `view.widgets.list()`
- `mount(root, context)` returns `{ update?(source), dispose() }`
- `root`: fresh element in the view's `<bonsai-widget>` host, light DOM: fill it, it inherits the view's font and colors, never `customElements.define`, no `<style>` of its own
- look or state CSS can express (`:hover`, `:checked`, `:has()`, `<details>`) → `styles`, no listener
- `styles`: CSS text scoped to the host (`:scope`), in layer `bonsai.widget`: beats the view's CSS, unset properties inherit from the view; none of the view's styles → start with `* { all: revert; }`; options for pages → custom properties `--<kind>-*`
- `context`: `source`, `fence`, `document`, `id(name)`, `write(source)`, `shared`
- element ids → `context.id(name)`: unique per instance and view, for `<label for>` and `aria-*` references
- no `update` → a source change disposes and mounts again

## Views
| view | shows | widget appears |
|---|---|---|
| preview | the kinds registered on it | in place of the fence |
| editor | fences as text, always | nowhere; a part registers a kind on the editor and mounts hosts of its own |
| custom view | the kinds registered on it | where the view mounts hosts |

- kind not registered on a view → the view shows the fence as without the widget
- one instance per view: saved state lives in the fence, never in the instance
- state shared across views but not saved (open tab, playback position, scroll) → `context.shared`: `get()` (a new instance starts from it), `set(value)` calls every instance's `on('change', handler)`, this one's too; plain data; gone with the fence, never in the text
- an edit around the fence keeps the instance and its DOM: focus, scroll, media keep going

## Host in a view
- `view.widgets.register(widget)`, then per fence of `view.widgets.fences()`: `view.widgets.mount(host, fence)` returns `Dispose`; `host` any element, no attributes needed, a `<bonsai-widget kind>` gets the styles written for hosts
- `mount` throws → `widget-kind-unknown` (kind not registered on the view), `fence-unknown` (the fence is gone or another document's: take it from `fences()` right before), `host-mounted` (the host holds a widget already)
- rendering again → keep the host of each fence object, mount only new ones, unmount and remove those whose fence left `fences()`: https://bonsai.md/examples/widget-panel/widget-panel.md
- the host's children belong to the widget, place the host anywhere in the page
- fence gone, kind unregistered → the widget is disposed, the host stays empty

## Fence-free items
- UI whose state isn't content (toolbar button, navigation entry, a question for the user) → no fence, a view item
- `view.items.slots()` → the slots a view offers, none in the editor and the preview
- `view.items.add({ slot, order?, styles?, mount })` returns `Dispose`; `mount(root, { document, id })` returns `{ dispose() }`
- the action it offers → a command of the view or root it was added to, from the closure of the code adding it: `view.commands.run(id, args)`, in bonsai.md `bonsai.run(target, id, args)`; the item's context has no commands; a button for any target: https://bonsai.md/examples/toolbar/toolbar.md
- an agent's item → through `view.scope(agentName)`, gone with the agent's scope

## Around the fence
- where the widget is → `context.fence`, the object of `widgets.fences()`: `fence.range` live, `undefined` once it is gone; never search the text for `source`, two fences can hold the same
- what is around it → `context.document.ast` compared with `fence.range`: the last `heading` starting before `range.from` = its section; HTML tags on lines of their own → `html-block` siblings of the fence, never its parents
- depends on text outside the fence → `context.document.on('change', show)`: `update` is called for the fence's content only
- registered through `context.document` → removed with the instance; its edits carry the owner that registered the widget; the widget's own fence → `context.write`

## Write back
- user changes the widget → `context.write(source)`: replaces the fence content, one undo step, owner `widget:<kind>`
- every view's instance then gets `update(source)`
- fence inside a list or quote → `write` throws `fence-nested`; fence gone → `fence-gone`, not recoverable: the instance is disposed, stop using it

## Events
- events bubble from the widget through the view and the page, as on any page; tell the page something → `root.dispatchEvent(new CustomEvent('<kind>-<name>', { bubbles: true, detail }))`
- handled a key or copy → `event.preventDefault()`: bonsai's listeners (page keys, the preview's copy) skip it, the page still sees it
- nobody above may see it → `event.stopPropagation()`
- user-triggerable action of bonsai → a command of the view or root the widget was registered on, from the closure of the code registering it: `view.commands.run(id, args)`, in bonsai.md `bonsai.run(target, id, args)`; `context` has no commands

## Lifecycle
- `dispose` → remove timers, observers, workers, listeners outside bonsai; those of `context.document` and `context.shared` go by themselves
- `mount`, `update` or `dispose` throws → reported as `document.on('error')` (`owner-code-threw`, the thrown value in `error.cause`), the other widgets keep running
- heavy computation → Web Worker, terminate in `dispose`

## Test
- `const doc = createDocument({ text })`, `const preview = createPreview(element, doc)`, `preview.widgets.register(widget)`
- assert `element.querySelector('bonsai-widget button')`, `doc.text` after an interaction

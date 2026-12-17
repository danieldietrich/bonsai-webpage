---
name: write-view
description: Write a custom bonsai view: a new way to show a document beside the editor and preview, such as an outline or a presenter view. Triggers: new view, new pane showing the document, createViewHost.
---

## View
- view = a function `createX(element, document, options) => View`, built on `createViewHost` from `@bonsai/view`
- transforms the preview's output instead of showing the document itself → preview part, write-part skill
- `createViewHost<V>(element, document, { name, members, parts })` → `{ view, add, publish }`, return `view`
- `name` → the view's name (`'outline'`), default `'view'`: `view.name`, the `source` of its domain events from `view.created` on, its key and target in a root
- host gives `name`, `element`, `document` scoped like the view, `commands`, `widgets`, `items`, `use`, `scope`, `on('destroy')`, `destroy`, owners, error reports, `parts` run
- the document knows no view: the view follows it through its events, nothing lists a document's views
- `members(owner)` → the members `View` requires (`reveal`, `visibleRange`, `scrollAnchors`) plus the view's own, a new object per call, called for the view and each scope
- member registering something → `owner.add(dispose)`, return its `Dispose`: removed with the owner's scope, part or the view
- member calling code of an owner later (handler, hook) → `owner.guard(handler, fallback)`: a throw becomes the owner's `error`, the view carries on
- own events → `members(owner).on(event, handler)`, the host routes `'destroy'` itself
- something happened in the view at application level (an entry chosen, a slide shown, the selection moved) → `publish(type, detail, owner?)`: a domain event on the document's stream (`document.observe`), `source` the view's name; `type` dotted lowercase, area first (`outline.chosen`), `detail` plain data; domain level only: never rendering, DOM patches, scrolling, key dispatch
- the host publishes for you: `view.created`, `view.destroyed`, the view's commands (`command.ran`, …), widgets and items; a user-triggerable action → a command, no event of its own
- view's own listeners, timers, DOM it added → `add(cleanup)`, run at `destroy` after parts and scopes
- render from `document.ast`, again on `document.on('change')` and `document.on('syntax')`, registered with `add`
- `reveal(offset)`: scroll what shows `offset` into view; `visibleRange()`: `{ from: 0, to: document.text.length }` without layout; `scrollAnchors()`: `{ offset, top }` per shown block in document order, `[]` for none
- navigate other views → take them as an option (`createOutline(element, document, { reveal: [editor, preview] })`), call `reveal(offset)`: https://bonsai.md/examples/outline/outline.md
- action on the view → `view.commands.register({ id, description, args, run })`, ids unique per view; `createViewHost(…, { title: 'the outline' })` → what command errors call it, default `'the view'`
- member with the user's selection → `selection: { get() }`: undoing an edit made through `view.document` restores it
- widgets → the kinds registered on the view with `view.widgets.register(widget)`, none until then; per fence of `view.widgets.fences()` a `<bonsai-widget kind>` host, `view.widgets.mount(host, fence)`, dispose it when the host goes; a fence is the same object as long as it lives: keep a host per fence object (`Map<WidgetFence, …>`) while rendering again, its children are the widget's; `createViewHost(…, { widgetsChanged })` renders again when a kind is registered or removed; write-widget skill, https://bonsai.md/examples/widget-panel/widget-panel.md
- fence-free UI (toolbar, navigation, an agent's question) → `createViewHost(…, { slots: { name: element } })`, items added by parts and agents land there in `order`; never a member of your own for it
- in a root → create the view yourself on an element inside the root element, then pass the instance in the list: `createRoot(element, { document, views: [editor, preview, createX(pane, document)] })` from `@bonsai/extension`, known by its `name`, here `outline`; two views of one name throw `view-name-duplicate`; the root creates and places nothing, the layout is yours; `root.views.outline`, its commands under the target `outline` in `root.manifest()`, the `widgets` of extension manifests registered on it, an extension's `views: { outline: part }` installed on it; never name a view `root`; `root.destroy()` destroys it, its element stays yours
- after `destroy()` the host makes every call on the view, its members and its scopes throw `view-destroyed` (not recoverable), your members included; `destroy` again, a scope's `add` and `dispose` and `view.document` stay usable; cancel pending frames and timers in `add(cleanup)` so nothing calls the view afterwards
- an error the view throws on purpose (a wrong argument) → `bonsaiError({ code, reason, fixes })` from `@bonsai/core`, as every error of bonsai
- import `@bonsai/core`, `@bonsai/view`, never `@bonsai/core/internal` or `@bonsai/view/internal`

## Test
- element unchanged by `document.edit` after `destroy()`
- a member called after `destroy()` throws `code: 'view-destroyed'`
- `document.observe` hears the events the view publishes, with its `source`
- `view.scope(owner).document.edit(…)` carries `owner`
- element after `document.edit`
- state after `destroy()` equals state before create
- widget: `view.widgets.register(widget)`, host element kept and its children after `document.edit` above the fence

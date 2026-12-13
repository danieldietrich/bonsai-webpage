---
name: write-view
description: Write a custom bonsai view: a new way to show a document beside the editor and preview, such as an outline or a presenter view. Triggers: new view, new pane showing the document, createViewHost.
---

## View
- view = a function `createX(element, document, options) => View`, built on `createViewHost` from `@bonsai/view`
- transforms the preview's output instead of showing the document itself → preview part, write-part skill
- `createViewHost<V>(element, document, { members, parts })` → `{ view, add }`, return `view`
- host gives `element`, `document` scoped like the view, `use`, `scope`, `on('destroy')`, `destroy`, owners, error reports, `parts` run, attach to `document.views`
- `members(owner)` → the members `View` requires (`reveal`, `visibleRange`, `scrollAnchors`) plus the view's own, a new object per call, called for the view and each scope
- member registering something → `owner.add(dispose)`, return its `Dispose`: removed with the owner's scope, part or the view
- member calling code of an owner later (handler, hook) → `owner.guard(handler, fallback)`: a throw becomes the owner's `error`, the view carries on
- own events → `members(owner).on(event, handler)`, the host routes `'destroy'` itself
- view's own listeners, timers, DOM it added → `add(cleanup)`, run at `destroy` after parts and scopes
- render from `document.ast`, again on `document.on('change')` and `document.on('syntax')`, registered with `add`
- `reveal(offset)`: scroll what shows `offset` into view; `visibleRange()`: `{ from: 0, to: document.text.length }` without layout; `scrollAnchors()`: `{ offset, top }` per shown block in document order, `[]` for none
- navigate other views → `document.views`, skip `view.element === element`, call `reveal(offset)`
- widgets → `createViewHost(…, { widgets: ['kind'] })` or `'*'`, default none, more with `view.widgets.show`; per fence of `document.widgets.fences()` a `<bonsai-widget kind key>` host, `view.widgets.mount(host)`, dispose it when the host goes; keep a host by its key while rendering again, its children are the widget's; `widgetsChanged()` renders again when the shown kinds change; write-widget skill
- fence-free UI (toolbar, navigation, an agent's question) → `createViewHost(…, { slots: { name: element } })`, items added by parts and agents land there in `order`; never a member of your own for it
- bonsai.md root → `createRoot(element, { views: { name: createX } })`, the view gets a pane `.view[data-view="name"]` outside the root's grid, place it with CSS
- import `@bonsai/core`, `@bonsai/view`, never `@bonsai/core/internal` or `@bonsai/view/internal`

## Test
- `doc.views` contains `view` after create, not after `destroy()`
- `view.scope(owner).document.edit(…)` carries `origin` = owner
- element after `document.edit`
- state after `destroy()` equals state before create
- widget: host element kept and its children after `document.edit` above the fence

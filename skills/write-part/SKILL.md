---
name: write-part
description: Write a bonsai part: inline markdown syntax, document, editor or preview behavior, or a feature across them. Triggers: new inline syntax, editor shortcut or behavior, custom preview rendering.
---

## Parts
| part | install | read |
|---|---|---|
| syntax | `document.syntax.register(syntax)` or `createDocument` option `syntax` | `syntax.md` |
| document | `document.use(part)` | |
| editor | `editor.use(part)` or `createEditor` option `parts` | `editor.md` |
| preview | `preview.use(part)` or `createPreview` option `parts` | `preview.md` |

- feature = parts sharing one `name`, one module per part, each part optional
- editor part never imports preview part, and the reverse
- part = `(host) => void | Promise<void>`, `host` = the document or view, scoped to the part
- every registration through `host`, `host.document` and their members is removed with the part, also after `await`; one made after the part's `Dispose` is removed at once
- anything outside bonsai (timers, workers, page listeners) → `host.add(dispose)`
- `use` returns `Dispose`, install and remove any time, install order = hook order
- act for an owner (agent, plugin) → `const me = host.scope(owner)`: same shape, edits carry `origin` = owner, `me.dispose()` removes all, and what is registered through `me` later at once
- `use(part)` keeps the owner, `scope(owner)` starts a new one
- thrown while `use` runs the part → `use` throws; later, in a handler, hook, transform or a rejected part → `document.on('error', ({ owner, error }) => …)`, the rest keeps running
- user-triggerable action → `host.document.commands.register({ id, description, args, run })`, key → `editor.keys.bind('cmd b', id, args?)`, args JSON as `commands.run` takes them; acts on one view → `view: host`
- react to text change → `host.document.on('change', ({ changes, origin }) => …)`, skip own `origin`
- markdown structure → syntax only, parts read `document.ast`, `document.positionAt(offset)`, `document.isVerbatim(offset)`
- block-level UI → write-widget skill, syntax adds no block syntax
- import `@bonsai/core`, `@bonsai/view`, `@bonsai/editor`, `@bonsai/preview`, never `@bonsai/core/internal` or `@bonsai/view/internal`

## Test
| part | assert |
|---|---|
| syntax | `extension` nodes in `createDocument({ text, syntax }).ast` |
| editor | `document.text`, `selection.get()`, `decorations.get(name)` after `document.edit` or `document.commands.run(id)` |
| preview | `preview.element` after `document.edit` |
| removal | state before `use` equals state after `Dispose` |

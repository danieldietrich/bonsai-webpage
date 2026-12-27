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
- act for an owner (agent, plugin) → `const me = host.scope(owner)`: same shape, edits carry `owner`, `me.dispose()` removes all, and what is registered through `me` later at once
- `use(part)` keeps the owner, `scope(owner)` starts a new one
- thrown while `use` runs the part → `use` throws; later, in a handler, hook, transform, cleanup or a rejected part → `document.on('error', ({ owner, error }) => …)`, `error` a `BonsaiError` with `code: 'owner-code-threw'` and what was thrown in `error.cause`, the rest keeps running; a rejected part keeps what it registered, remove it with the `Dispose` from `use`
- user-triggerable action → `view.commands.register({ id, description, args, run })` on the view it acts on (a view part: `host.commands`), id unique per view, key → `editor.keys.bind('cmd b', id, args?)`, args JSON as `commands.run` takes them; a document has no commands, a document part registers none
- react to text change → `host.document.on('change', ({ changes, owner, kind }) => …)`, skip own `owner`; `kind`: `'edit'`, `'undo'`, `'redo'`, `'load'` (other content replaced the text); editing in the handler is fine, its event comes after the current one
- react to anything else that happened (a command ran, an edit was refused, an extension loaded, the selection moved) → `host.document.observe(({ type, source, owner, detail }) => …)`: every domain event of the document, its views and its root, removed with the part; only some → a second argument `{ allow?, deny? }`, entries a type or an area (`'resource.*'`), `deny` wins, never wider than the document's own filter; types: https://bonsai.md/docs/embedding-bonsai.md#311-domain-events
- tell observers something happened that no command, edit, widget or item says → `host.document.publish('proofread.done', { issues })`: `type` dotted lowercase with the part's own area first, else `event-type-invalid`; bonsai's areas (`document`, `syntax`, `command`, `resource`, `view`, `widget`, `item`, `root`, `grammar`, `extension`) throw `event-type-reserved`; `detail` plain data, default `{}`; the event carries the part's owner and the host as `source`: the view's name in a view part, `'root'` in a root part, `'document'` in a document part; a user-triggerable action → a command, it arrives as `command.ran`
- keep a place through edits → `host.document.track(range)`, read `.range` when needed; a mark that means nothing once its text changed → `track(range, { dropOnEdit: true })`: `.range` is `undefined` after an edit touching it
- resolve a relative URL of the document → `resolveUrl(url, host.document.location)` from `@bonsai/core`, fetch → `host.document.resources.fetchText(url)` resolving to `{ text, url }`
- an error your part throws on purpose → `bonsaiError({ code, reason, fixes })` from `@bonsai/core`: a stable kebab-case `code`, a `reason` starting with where, `fixes` as complete instructions
- ship parts with an extension → its manifest's `views: { editor: part, preview: part }`: write-extension skill
- edit for someone else (a remote user) → `edit(changes, { author })`, `owner` stays yours
- keep text from being changed → `host.document.refuse(({ changes, author, owner, kind }) => reason | undefined)`: the refused `edit`, undo, redo or `load` throws `code: 'edit-refused'` with the reason; a `load` changing only the location is asked with `kind: 'load'` and empty `changes`; a reason for everything → read-only; the check never throws: a throw refuses the edit (`edit-refused`, the thrown value in `error.cause`) and is reported as the part's `error`
- view destroyed while the part still runs (past an `await`, in a timer) → calls on `host` throw `view-destroyed`, not recoverable: stop; `host.add`, `host.dispose` and `host.document` don't throw; part removed while its view lives → nothing throws, what it registers is removed at once
- fetch with a time limit → `host.document.resources.fetchText(url, { timeoutMs })`, rejects with `fetch-timeout`
- markdown structure → syntax only, parts read `document.ast`, `document.positionAt(offset)`, `document.isVerbatim(offset)`
- block-level UI → write-widget skill, syntax adds no block syntax
- import `@bonsai/core`, `@bonsai/view`, `@bonsai/editor`, `@bonsai/preview`, `@bonsai/extension`, never `@bonsai/core/internal` or `@bonsai/view/internal`

## Test
| part | assert |
|---|---|
| syntax | `extension` nodes in `createDocument({ text, syntax }).ast` |
| editor | `document.text`, `selection.get()`, `decorations.get(name)` after `document.edit` or `editor.commands.run(id)` |
| preview | `preview.element` after `document.edit` |
| removal | state before `use` equals state after `Dispose` |

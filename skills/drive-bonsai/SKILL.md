---
name: drive-bonsai
description: Act as an agent inside a running bonsai.md page: read and edit the document, call commands, install parts and widgets at runtime. Triggers: code running in bonsai.md, augment bonsai at runtime.
---

## Entry
- root → `const bonsai = document.querySelector('bonsai-root').bonsai`, every `<bonsai-root>` holds its own, no global; members `document`, `views` (the views by name: `views.editor`, `views.preview`), `commands`, `manifest`, `run`, `keys`, `styles`, `on`, `use`, `scope`, `extensions`
- everything a user can trigger is a command in `bonsai.manifest()`: share, clear, view mode, scroll sync, formatting
- capabilities → `bonsai.manifest()`: every command of the root and its views as a tool `{ target, id, description, args? }`, target `'root'` or the name of a view: `'editor'`, `'preview'`
- run one → `bonsai.run(target, id, args)`: `bonsai.run('editor', 'format.bold')`; unknown target or id → throws `target-unknown` or `command-unknown`, its `fixes` naming the ones there are
- syntax → `bonsai.document.syntax.list()`, widget kinds of a view → `bonsai.views.preview.widgets.list()`
- skills: `https://bonsai.md/skills/<name>/SKILL.md` for `write-part`, `write-widget`, `write-extension`, `embed-bonsai`; all of them → `/skills/index.json`
- docs and skills with one line each → `/llms.txt`; a doc in the page → `https://bonsai.md/?#https://bonsai.md/docs/<name>.md`

## Scope
- first → `const root = bonsai.scope('<agent-id>')`: its `document` and `views` are scoped with it; below `document` = `root.document`, `editor` = `root.views.editor`, `preview` = `root.views.preview`
- everything through `root`: registrations are yours, edits carry `owner` = agent id
- anything outside bonsai (workers, timers, page listeners) → `root.add(dispose)`
- done, failed or user asks → `root.dispose()`
- your errors → `root.document.on('error', ({ owner, error }) => …)`, keep those with your id
- every error bonsai throws or reports → a `BonsaiError`: branch on `error.code` (stable), read `error.reason`, do one of `error.fixes` (any one is enough) when `error.recoverable`; not recoverable → something is gone or broken, stop that intent; what your code threw arrives as `owner-code-threw` with the thrown value in `error.cause`
- `error.code` `root-destroyed` or `view-destroyed` (not recoverable) → the root or view you hold was destroyed: let go of it, find the root again on its element; `root.document` still reads and edits, what you register through it is undone at once; your scope's `add` and `dispose` never throw
- other owners' registrations → never dispose unless the user asks
- spawned agent → own scope, own id

## Act
| need | API |
|---|---|
| user context | `document.text`, `document.ast`, `document.location` (the URL the text was loaded from, or `undefined`), `editor.selection.get()`, `view.visibleRange()`, view mode |
| show the user a place | `view.reveal(offset)` |
| existing capability | `root.run(target, id, args)` as `root.manifest()` names it, never simulate keys |
| view mode | read → `root.element.getAttribute('mode')`, follow → the event `mode.changed` with `detail.mode` (Observe), change → `root.run('root', 'view.mode', { mode: 'editor' \| 'split' \| 'preview' })`, next → `root.run('root', 'view.cycle')` |
| new capability | command on what it acts on: `root.commands.register` with page key `root.keys.bind(binding, id, args?)`, `editor.commands.register` with editor key `editor.keys.bind` |
| change behavior or look | write-part skill |
| change that travels with the document | `<bonsai-extension>` in the text: write-extension skill |
| change the preview's markup | `preview.transform`, never DOM changes after `render`: write-part skill |
| UI for the task | widget kind on each view showing it: `preview.widgets.register(widget)`: write-widget skill |
| front matter | `document.ast.children[0]`: a `front-matter` leaf with `yaml`, nodes with ranges, or `problem`; edit a value at its `range`: https://bonsai.md/docs/embedding-bonsai.md#36-the-ast |
| other content into the document | `document.resources.fetchText(resolveUrl(url, document.location).href)` → `{ text, url }`, then `document.load({ text, location: url })`: one change of kind `'load'`, the undo history starts again; `resolveUrl` from `@bonsai/core` |
| long computation | `new Worker(url)`, `root.add(() => worker.terminate())` |
| persistence | `localStorage` keys prefixed `bonsai:<agent-id>:` |

- work across an `await` (a model call) → `const tracked = root.document.track(range)` before, edit at `tracked.range` after (`undefined`: its text was deleted), `tracked.dispose()`; offsets read before the `await` are stale
- an edit throws with `code: 'edit-refused'` → that text is protected by `error.owner`, the text is unchanged: edit elsewhere
- a widget fence → an object of `view.widgets.fences()`, the same in every view as long as the fence lives: hold it, read `fence.range` when needed (`undefined`: the fence is gone), never remember its offsets
- react to user edits → `root.document.on('change', …)`, skip `owner` = own id; `kind` tells an edit from `'undo'`, `'redo'` and `'load'`
- no guardrails: documents run their HTML, keep secrets out of documents and storage

## Observe
- wait for something to happen → `root.document.observe(event => …)`, never poll: every domain event of the document, the views and the root, one at a time, `{ type, source, owner?, detail }`; removed with your scope
- `source` → `'document'`, `'root'`, `'editor'`, `'preview'`; `owner` → whose code caused it, skip your own id
- only some types → `observe(handler, { allow?, deny? })`, entries a type (`'document.change'`) or an area (`'command.*'`), `deny` wins
- a throw in your observer is logged to the console, not reported as `error`
- tell other agents and extensions something happened → `root.document.publish('<your area>.<what>', detail)`, dotted lowercase (`review.done`), `detail` plain data; bonsai's areas (`document`, `syntax`, `command`, `resource`, `view`, `widget`, `item`, `root`, `grammar`, `extension`) throw `event-type-reserved`; the event carries your scope's owner and `source: 'root'`

| happened | type | detail |
|---|---|---|
| text or location changed | `document.change` | `{ kind, author, changes, location }`, the text → `root.document.text` |
| an edit was refused | `document.refused` | `{ kind, author, by, reason }`, `owner` who tried |
| the user ran an action (key, button) or an agent did | `command.ran`, `command.failed` | `{ id, args, result }`, `{ id, args, error }`, `source` the target |
| the view mode changed | `mode.changed` | `{ mode }`, source `'root'` |
| the selection moved | `view.selection` | `{ from, to }`, source `'editor'` |
| an extension loaded, failed or went | `extension.loading`, `extension.active`, `extension.failed`, `extension.removed` | `{ from, src?, error? }` |
| something was fetched | `resource.requested`, `resource.loaded`, `resource.failed` | `{ as, url?, error? }` |
| code of an owner threw | `error` | `{ error }` |
| a capability came or went | `command.registered`, `command.removed`, `syntax.registered`, `syntax.removed`, `widget.registered`, `widget.removed`, `grammar.registered`, `grammar.removed` | `{ id }`, `{ name }`, `{ kind }`, `{ languages }` |

- all types → https://bonsai.md/docs/embedding-bonsai.md#311-domain-events
- no rendering, DOM or key events in the stream: the preview's `render` → `preview.on('render', …)`

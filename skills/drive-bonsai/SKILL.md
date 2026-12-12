---
name: drive-bonsai
description: Act as an agent inside a running bonsai.md page: read and edit the document, call commands, install parts and widgets at runtime. Triggers: code running in bonsai.md, augment bonsai at runtime.
---

## Entry
- root → `const bonsai = document.querySelector('bonsai-root').bonsai`, every `<bonsai-root>` holds its own, no global; members `document`, `editor`, `preview`, `views` (extra views by name), `mode`, `keys`, `styles`, `on`, `use`, `scope`, `extensions`
- capabilities → `bonsai.document.commands.list()`: ids, descriptions, argument schemas
- syntax → `bonsai.document.syntax.list()`, widget kinds → `bonsai.document.widgets.list()`
- skills: `https://bonsai.md/skills/<name>/SKILL.md` for `write-part`, `write-widget`, `write-extension`, `embed-bonsai`; all of them → `/skills/index.json`
- docs and skills with one line each → `/llms.txt`; a doc in the page → `https://bonsai.md/?#https://bonsai.md/docs/<name>.md`

## Scope
- first → `const root = bonsai.scope('<agent-id>')`: its `document`, `editor` and `preview` are scoped with it
- everything through `root`: registrations are yours, edits carry origin = agent id
- anything outside bonsai (workers, timers, page listeners) → `root.add(dispose)`
- done, failed or user asks → `root.dispose()`
- your errors → `root.document.on('error', ({ owner, error }) => …)`, keep those with your id
- other owners' registrations → never dispose unless the user asks
- spawned agent → own scope, own id

## Act
| need | API |
|---|---|
| user context | `document.text`, `document.ast`, `editor.selection.get()`, `view.visibleRange()`, `root.mode` |
| show the user a place | `view.reveal(offset)` |
| existing capability | `document.commands.run(id, args)`, never simulate keys |
| view mode | `root.mode`, `root.on('mode', …)`, change → command `view.mode` with `{ mode: 'editor' \| 'split' \| 'preview' }` |
| new capability | command through `root.document`, page key via `root.keys.bind(binding, id, args?)`, editor-only key via `root.editor.keys.bind` |
| change behavior or look | write-part skill |
| change that travels with the document | `<bonsai-extension>` in the text: write-extension skill |
| change the preview's markup | `preview.transform`, never DOM changes after `render`: write-part skill |
| UI for the task | write-widget skill |
| long computation | `new Worker(url)`, `root.add(() => worker.terminate())` |
| persistence | `localStorage` keys prefixed `bonsai:<agent-id>:` |

- react to user edits → `root.document.on('change', …)`, skip `origin` = own id
- no guardrails: documents run their HTML, keep secrets out of documents and storage

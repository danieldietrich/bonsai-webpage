---
description: "Map of the public exports of @bonsai/core, @bonsai/view, @bonsai/editor and @bonsai/preview, grouped by task."
bonsai:
  extensions:
    - fullscreen
---
# Bonsai API overview

`@bonsai/core` is the kernel: a document holding markdown text, syntax, AST, undo history, commands and widgets, without DOM. `@bonsai/editor` and `@bonsai/preview` are views: they attach to a document and don't depend on each other. `@bonsai/view` holds what views share. Every registration returns a `Dispose` and works any time, so agents extend and shrink bonsai while the user writes. Three primitives carry it: a **part** is a function installed with `use`, a **scope** is the document or a view for one owner, and every registration through a scope belongs to its owner, removed together, its errors reported with the owner.

This is a map of the public exports. The concepts behind them, from the top down, are in [architecture.md](architecture.md); the full reference, with examples and pitfalls, is [embedding-bonsai.md](embedding-bonsai.md). Agents read the skills, listed in [/skills/index.json](/skills/index.json) and [/llms.txt](/llms.txt).

## Wiring

```ts
import { bonsaiSyntax, createDocument } from '@bonsai/core';
import { createEditor, format, softBreak, autoClose, autoIndent, indentOutdent } from '@bonsai/editor';
import { createPreview } from '@bonsai/preview';

const doc = createDocument({ text: '# Hello', syntax: bonsaiSyntax });
const editor = createEditor(paper, doc, {
    parts: [format({ bold: 'cmd b', italic: 'cmd i' }), softBreak, autoClose, autoIndent, indentOutdent({ indent: 'tab', outdent: 'shift tab' })],
});
const preview = createPreview(previewElement, doc, { delay: 200 });
```

## `@bonsai/core`

`createDocument({ text, syntax })` returns a `BonsaiDocument`:

| member | purpose |
|---|---|
| `text`, `ast` | the text, its parse (cached per version) |
| `syntax` | `list()`, `register(syntax)`: add a `Syntax` at runtime, views render again; `parse(source)` with the document's syntax |
| `positionAt(offset)`, `isVerbatim(offset)` | leaf, line and list item at an offset; whether markdown is interpreted there |
| `edit(changes, { selection, undo })` | the only way to change the text: one transaction of sorted changes with the scope's owner as origin (`'user'` unscoped), one undo step per `undo` name in quick succession; `selection` is placed and revealed by views, without it views keep the user's selection |
| `history` | `undo`, `redo`, `clear` |
| `commands` | `register({ id, description, args, view, run })`, `run(id, args)`, `list()`; an id registered per `view` runs in the view focused last; `undo` and `redo` built in |
| `widgets` | `register({ kind, mount, styles? })`, `get`, `list`, `fences`; `styles` CSS scoped to the host in the layer `bonsai.widget`; `fences()` lists `{ key, kind, range }` with keys stable through edits; views show the kinds they opt in to |
| `on('change' \| 'syntax' \| 'widgets' \| 'error', handler)` | change events carry `text`, `changes`, `origin` (`'user'`, `'undo'`, `'redo'`, an owner), `selection`; `error` carries `{ owner, error }` of code that threw after bonsai called it |
| `use(part)` | install a document part: `(document) => void \| Promise<void>`, the document scoped to the part |
| `scope(owner)` | the document for `owner`: same members plus `owner`, `add(dispose)` for cleanups outside bonsai, `dispose()` removing everything registered through it |
| `views`, `attach(view)` | the attached views; factories attach |

| area | exports |
|---|---|
| syntax | `gfmSyntax` (a document's default), `bonsaiSyntax` (GFM, math, footnotes, abbreviations); `autolinks`, `math`, `footnotes`, `abbreviations`; `Syntax` and its rule types |
| AST | `MarkdownDocument`, block and inline types, `LinePosition`, `isVerbatimLeaf` |
| text changes | `diffText`, `mapOffset`, `mapRanges` |
| types | `View`, `Part`, `Scope`, `Dispose`, `Command`, `Widget`, `WidgetContext`, `WidgetFence`, `ViewWidgets`, `SharedState`, `ViewItem`, `ViewItemContext`, `ViewItems`, `DocumentSyntax`, `TextChange`, `TextRange`, `ChangeEvent`, `EditOptions` |

AST rules:
- Offsets are absolute, ranges are half-open.
- Every source line belongs to exactly one leaf block; blank lines are `blank` leaves.
- On each line, everything before `contentStart` is container markup.

A `Syntax` holds syntax only: `name`, `text`, `trigger` and `definition` rules, `verbatim` node types. Syntax can't add blocks; interactive blocks are widgets.

`@bonsai/core/internal` shares parsing and document ownership between bonsai's packages. It is not public API.

## `@bonsai/view`

| area | exports |
|---|---|
| custom views | `createViewHost(element, document, { members, parts, widgets, widgetsChanged, slots })` → `{ view, add }`: `members(owner)` adds the view's own members per owner (`ViewOwner`: `owner`, `add`, `guard`), the host the rest of `View`; `widgets` the kinds shown by default, `widgetsChanged()` when they change; `slots` the elements offered to view items, by name; `add(cleanup)` runs at `destroy()`; types `ViewHost`, `ViewHostOptions`, `ViewMembers`, `ViewOwner` |
| key display | `formatBinding('cmd b')` → `⌘B` |

`@bonsai/view/internal` shares key matching, DOM patching, HTML escaping, and slugs between bonsai's packages. It is not public API.

## Views

Every view implements `View`, built on `createViewHost`: `element`, `document`, `reveal(offset)`, `visibleRange()`, `scrollAnchors()`, `lastFocused()`, `widgets`, `items`, `use(part)`, `scope(owner)`, `on(event, handler)`, `destroy()`. A part is `Part<View>`: `(view) => void | Promise<void>` with the view scoped to the part, whose `document` is scoped with it; everything registered through them is removed with the part, also after `await`, cleanups outside bonsai go through `view.add`. `destroy()` removes every part, scope and registration of the view.

`view.widgets` shows the document's widgets: `show(kinds)` adds kinds until disposed (`'*'` for every registered kind), `shows(kind)`, `mount(host)` fills a `<bonsai-widget kind key>` host for the fence of that key in `document.widgets.fences()` until disposed. The widget gets a fresh element in the host's light DOM; an edit around the fence keeps it, one inside calls `update`. `context.shared` (`get`, `set`, `on('change')`) is state the fence's instances share across views without saving it. The preview shows every kind by default, the editor and custom views none; `widgets` in their options sets it.

`view.items` holds fence-free UI, a toolbar button or an agent's question, in the slots a view offers: `slots()`, `add({ slot, order?, styles?, mount })` returning `Dispose`. `mount(root, { document, id })` fills a fresh element in a `<bonsai-item>` host placed by `order`; the item is removed with the scope or part that added it. Actions it offers run commands. The editor and the preview offer no slots; a custom view offers them with `createViewHost`'s `slots`.

Handlers, hooks, transforms, node attributes, syntax rules and widgets that throw are reported as the document's `error` with their owner; bonsai carries on (a hook keeps the default rendering). What throws while `use` runs a part throws to the caller.

### `@bonsai/editor`

`createEditor(element, doc, { caret, parts, widgets })` returns an `EditorAPI`:

| member | purpose |
|---|---|
| `selection` | `get()`, `set({ from, to })`, `reveal()`, `center()`, `restore()` |
| `decorations` | `set`, `get`, `clear` named ranges, styled with `::highlight(name)`, mapped through edits |
| `nodes.attributes(name, node => attributes)` | `class`, `title`, `aria-*`, `data-*` on the nodes of syntax `name` |
| `nodes.code((code, language) => runs)` | spans with classes in fenced code: runs `{ text, classes }` joining to the code, `undefined` for plain, or a promise: renders again when it settles |
| `keys.bind(binding, commandId, args?)` | run a document command, with JSON arguments, on a key in the editor |
| `on('keydown' \| 'input' \| 'selection' \| 'destroy', handler)` | handlers returning `true` handle the event |

- Built-in parts: `format` (commands `format.bold`, `format.italic`), `softBreak` (`softBreak`), `autoClose` (`code.wrap`, `math.wrap`, `fence.close`), `autoIndent`, `indentOutdent` (`indent`, `outdent`). Without parts the editor only does undo and redo.
- Fences stay text, the editor shows no widget kind by default; a part shows kinds with `widgets.show` and mounts hosts of its own outside the editor element.

### `@bonsai/preview`

`createPreview(element, doc, { parts, delay, widgets })` returns a `PreviewAPI`. It renders on creation and after every text change, `delay` ms after the last one; a preview hidden in the page skips rendering until `update()`.

| member | purpose |
|---|---|
| `update()` | render now, also while hidden, also after state a hook or transform reads changed; leaves the DOM alone when the transformed HTML equals the last patch's |
| `renderHooks(factory)` | render hooks, created once per render; keys: node type, syntax name, `definition:<name>`, `code-block:<language>` |
| `transform(fragment => …)` | change the parsed HTML of every render before the diff |
| `on('render' \| 'destroy', handler)` | `render` after a render changed the DOM |

- No built-in parts and no third-party dependencies: math renders as its TeX source in `.math-inline` / `.math-block`, fenced code as plain text. bonsai.md typesets math with KaTeX, draws Mermaid diagrams and highlights code with highlight.js in its own parts this way; [embedding-bonsai.md](embedding-bonsai.md#math-diagrams-and-code-highlighting) shows the pattern.
- Render tree: `element`, `isRenderElement`, `RenderNode` (`{ tag, attributes, children }`, `{ text }` or `{ raw }`). A hook returns render nodes, or `undefined` to keep the default, including changes made to `context.default()`.
- `renderPreviewHTML(document.ast, { hooks })` renders without a live element.
- Raw HTML from the document reaches the page as written; `<script>` stays inert. Pages showing untrusted documents install a cleaning transform such as [`sanitize`](../examples/security/sanitize.md) ([security.md](security.md)).
- Rendered elements carry `data-source-line` (0-based) for scroll sync; fences of the widget kinds it shows render as `<bonsai-widget kind key>` hosts.

## Examples

- [proofread.ts](../examples/proofread.md): an agent-style editor part with decorations, a command and one `edit` transaction
- references: `@user`, `#123` and commit hashes as one feature in three modules: [syntax](../examples/references/syntax.md), [editor part](../examples/references/editor.md), [preview part](../examples/references/preview.md)
- [security/sanitize.ts](../examples/security/sanitize.md): `sanitize`, a preview transform cleaning untrusted documents

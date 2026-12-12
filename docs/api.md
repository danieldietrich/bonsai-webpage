---
description: Map of the public exports of @bonsai/core, @bonsai/view, @bonsai/editor and @bonsai/preview, grouped by task.
---
# Bonsai API overview

`@bonsai/core` is the kernel: a document holding markdown text, syntax, AST, undo history, commands and widgets, without DOM. `@bonsai/editor` and `@bonsai/preview` are views: they attach to a document and don't depend on each other. `@bonsai/view` holds what views share. Every registration returns a `Dispose` and works any time, so agents extend and shrink bonsai while the user writes. Three primitives carry it: a **part** is a function installed with `use`, a **scope** is the document or a view for one owner, and every registration through a scope belongs to its owner, removed together, its errors reported with the owner.

This is a map of the public exports. The full reference, with examples and pitfalls, is [embedding-bonsai.md](embedding-bonsai.md). Agents read the skills, listed in [/skills/index.json](/skills/index.json) and [/llms.txt](/llms.txt).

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
| `widgets` | `register({ kind, mount })`, `get`, `list` |
| `on('change' \| 'syntax' \| 'widgets' \| 'error', handler)` | change events carry `text`, `changes`, `origin` (`'user'`, `'undo'`, `'redo'`, an owner), `selection`; `error` carries `{ owner, error }` of code that threw after bonsai called it |
| `use(part)` | install a document part: `(document) => void \| Promise<void>`, the document scoped to the part |
| `scope(owner)` | the document for `owner`: same members plus `owner`, `add(dispose)` for cleanups outside bonsai, `dispose()` removing everything registered through it |
| `views`, `attach(view)` | the attached views; factories attach |

| area | exports |
|---|---|
| syntax | `gfmSyntax` (a document's default), `bonsaiSyntax` (GFM, math, footnotes, abbreviations); `autolinks`, `math`, `footnotes`, `abbreviations`; `Syntax` and its rule types |
| AST | `MarkdownDocument`, block and inline types, `LinePosition`, `isVerbatimLeaf` |
| text changes | `diffText`, `mapOffset`, `mapRanges` |
| types | `View`, `Part`, `Scope`, `Dispose`, `Command`, `Widget`, `WidgetContext`, `DocumentSyntax`, `TextChange`, `TextRange`, `ChangeEvent`, `EditOptions` |

AST rules:
- Offsets are absolute, ranges are half-open.
- Every source line belongs to exactly one leaf block; blank lines are `blank` leaves.
- On each line, everything before `contentStart` is container markup.

A `Syntax` holds syntax only: `name`, `text`, `trigger` and `definition` rules, `verbatim` node types. Syntax can't add blocks; interactive blocks are widgets.

`@bonsai/core/internal` shares parsing and document ownership between bonsai's packages. It is not public API.

## `@bonsai/view`

| area | exports |
|---|---|
| custom views | `createViewHost(element, document, { members, parts })` → `{ view, add }`: `members(owner)` adds the view's own members per owner (`ViewOwner`: `owner`, `add`, `guard`), the host the rest of `View`; `add(cleanup)` runs at `destroy()`; types `ViewHost`, `ViewHostOptions`, `ViewMembers`, `ViewOwner` |
| key display | `formatBinding('cmd b')` → `⌘B` |

`@bonsai/view/internal` shares key matching, DOM patching, HTML escaping, slugs and the widget mounter between bonsai's packages. It is not public API.

## Views

Every view implements `View`, built on `createViewHost`: `element`, `document`, `reveal(offset)`, `visibleRange()`, `scrollAnchors()`, `lastFocused()`, `use(part)`, `scope(owner)`, `on(event, handler)`, `destroy()`. A part is `Part<View>`: `(view) => void | Promise<void>` with the view scoped to the part, whose `document` is scoped with it; everything registered through them is removed with the part, also after `await`, cleanups outside bonsai go through `view.add`. `destroy()` removes every part, scope and registration of the view.

Handlers, hooks, transforms, node attributes, syntax rules and widgets that throw are reported as the document's `error` with their owner; bonsai carries on (a hook keeps the default rendering). What throws while `use` runs a part throws to the caller.

### `@bonsai/editor`

`createEditor(element, doc, { caret, parts })` returns an `EditorAPI`:

| member | purpose |
|---|---|
| `selection` | `get()`, `set({ from, to })`, `reveal()`, `center()`, `restore()` |
| `decorations` | `set`, `get`, `clear` named ranges, styled with `::highlight(name)`, mapped through edits |
| `nodes.attributes(name, node => attributes)` | `class`, `title`, `aria-*`, `data-*` on the nodes of syntax `name` |
| `nodes.code((code, language) => runs)` | spans with classes in fenced code: runs `{ text, classes }` joining to the code, `undefined` for plain, or a promise: renders again when it settles |
| `keys.bind(binding, commandId, args?)` | run a document command, with JSON arguments, on a key in the editor |
| `on('keydown' \| 'input' \| 'selection' \| 'destroy', handler)` | handlers returning `true` handle the event |

- Built-in parts: `format` (commands `format.bold`, `format.italic`), `softBreak` (`softBreak`), `autoClose` (`code.wrap`, `math.wrap`, `fence.close`), `autoIndent`, `indentOutdent` (`indent`, `outdent`). Without parts the editor only does undo and redo.
- Widgets float over their fence in a layer outside the editor element; the fence stays text.

### `@bonsai/preview`

`createPreview(element, doc, { parts, delay })` returns a `PreviewAPI`. It renders on creation and after every text change, `delay` ms after the last one; a preview hidden in the page skips rendering until `update()`.

| member | purpose |
|---|---|
| `update()` | render now, also while hidden; leaves the DOM alone when the HTML equals the last patch's |
| `renderHooks(factory)` | render hooks, created once per render; keys: node type, syntax name, `definition:<name>`, `code-block:<language>` |
| `transform(fragment => …)` | change the parsed HTML of every render before the diff |
| `on('render' \| 'destroy', handler)` | `render` after a render changed the DOM |

- No built-in parts and no third-party dependencies: math renders as its TeX source in `.math-inline` / `.math-block`, fenced code as plain text. bonsai.md typesets math with KaTeX, draws Mermaid diagrams and highlights code with highlight.js in its own parts ([packages/app/src/features/](https://github.com/danieldietrich/bonsai/tree/main/packages/app/src/features)), models for parts that do the same.
- Render tree: `element`, `isRenderElement`, `RenderNode` (`{ tag, attributes, children }`, `{ text }` or `{ raw }`). A hook returns render nodes, or `undefined` to keep the default, including changes made to `context.default()`.
- `renderPreviewHTML(document.ast, { hooks })` renders without a live element.
- Raw HTML from the document reaches the page as written; `<script>` stays inert. Pages showing untrusted documents install a cleaning transform such as `examples/security/sanitize.ts`.
- Rendered elements carry `data-source-line` (0-based) for scroll sync; widget fences render as `<bonsai-widget kind>` hosts.

## Examples

- [examples/proofread.ts](https://github.com/danieldietrich/bonsai/blob/main/examples/proofread.ts): an agent-style editor part with decorations, a command and one `edit` transaction
- [examples/references/](https://github.com/danieldietrich/bonsai/tree/main/examples/references): `@user`, `#123` and commit hashes as one feature in three modules: syntax, editor part, preview part
- [examples/security/](https://github.com/danieldietrich/bonsai/tree/main/examples/security): `sanitize`, a preview transform cleaning untrusted documents

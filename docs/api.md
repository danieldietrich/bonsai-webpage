---
description: Map of the public exports of @bonsai/core, @bonsai/view, @bonsai/extension, @bonsai/editor and @bonsai/preview, grouped by task.
---
# Bonsai API overview

`@bonsai/core` is the kernel: a document, the model holding markdown text, syntax, AST and undo history, without DOM. `@bonsai/view` holds what views share. `@bonsai/extension` makes a document and its views one root on one element, the hub agents and extensions talk to, and loads extensions. These three are the framework. `@bonsai/editor` and `@bonsai/preview` are the concrete views: they follow a document and depend neither on each other nor on the root. Every registration returns a `Dispose` and works any time, so agents extend and shrink bonsai while the user writes. Three primitives carry it: a **part** is a function installed with `use`, a **scope** is the document, a view or a root for one owner, and every registration through a scope belongs to its owner, removed together, its errors reported with the owner.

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

With extensions and agents, a root on an element containing both views (see [`@bonsai/extension`](#bonsaiextension)):

```ts
import { createRoot } from '@bonsai/extension';

const root = createRoot(element, { document: doc, views: [editor, preview] });
```

## `@bonsai/core`

`createDocument({ text, syntax, location, resources, events })` returns a `BonsaiDocument`:

| member | purpose |
|---|---|
| `text`, `ast` | the text, its parse (cached per version) |
| `location` | the absolute URL the text was loaded from, `undefined` for text written here: what the document's relative links, stylesheets and extensions resolve against |
| `resources` | where the document gets what it refers to, a `Resources`; default `platformResources` |
| `load({ text, location? })` | replaces text and location with other content as one change of kind `'load'`; the undo history starts again; throws when refused, the checks of `refuse` asked also when only the location changes |
| `syntax` | `list()`, `register(syntax)`: add a `Syntax` at runtime, views render again; `parse(source)` with the document's syntax |
| `positionAt(offset)`, `isVerbatim(offset)` | leaf, line and list item at an offset; whether markdown is interpreted there |
| `edit(changes, { selection, undo, author })` | the only way to change the text: one transaction of sorted changes made by the scope's owner (`'user'` unscoped), for `author` when it edits on behalf of someone; one undo step per `undo` name in quick succession; `selection` is placed and revealed by views, without it views keep the user's selection; throws when refused |
| `track(range, { grow, dropOnEdit })` | follows a range through every edit: `range` is current inside the edit, `undefined` once its text was deleted; with `dropOnEdit` also once an edit touched its text; `dispose()` stops it |
| `refuse(check)` | refuses the edits, undos, redos and loads `check({ changes, author, owner, kind })` returns a reason for, before they apply: the call throws `edit-refused` with the reason, the text stays; a load changing only the location is asked with `kind: 'load'` and no `changes`; a check returning a reason for everything makes the document read-only, one letting an owner through leaves it to that owner; a check that throws refuses too (`cause` the thrown value) and is reported as its owner's `error` |
| `history` | `undo`, `redo`, `clear`; undo restores the selection of the view the edit was made through (`view.document.edit`), an edit through a document that is no view's records none |
| `on('change' \| 'syntax' \| 'error', handler)` | change events carry `text`, `changes`, `author`, `owner`, `kind` (`'edit'`, `'undo'`, `'redo'`, `'load'`), `selection`, one at a time in the order the changes were made; `error` carries `{ owner, error }` of code that threw after bonsai called it, `error` always a `BonsaiError` |
| `observe(handler, filter?)` | hears every domain event of the document, its views and its root as `{ type, source, owner?, detail }` (`DomainEvent`), one at a time; `createDocument({ events: { allow, deny } })` (`EventFilter`) decides what can be observed at all, `filter` (`EventFilter`) narrows what this handler hears within it; a throwing observer is logged, not reported |
| `publish(type, detail?)` | publishes a domain event of your own to the observers, with the scope's owner (`'user'` unscoped) and the host the document was reached through as `source` (a view's name through `view.document`, `'root'` through `root.document`, `'document'` on a document reached directly): `type` dotted lowercase with your own area first (`proofread.done`), else it throws `event-type-invalid`, in an area of bonsai's own events `event-type-reserved`; `detail` plain data, default `{}` |
| `use(part)` | install a document part: `(document) => void \| Promise<void>`, the document scoped to the part |
| `scope(owner)` | the document for `owner`: same members plus `owner`, `add(dispose)` for cleanups outside bonsai, `dispose()` removing everything registered through it |

The document knows no view: commands and widgets are registered on the views and the root, and nothing lists a document's views.

| area | exports |
|---|---|
| syntax | `gfmSyntax` (a document's default), `bonsaiSyntax` (GFM, math, footnotes, abbreviations); `autolinks`, `math`, `footnotes`, `abbreviations`; `Syntax` and its rule types |
| AST | `MarkdownDocument`, block and inline types, `LinePosition`, `isVerbatimLeaf`; front matter's YAML as nodes with ranges: `YamlNode` (`YamlScalar`, `YamlSequence`, `YamlMapping`), `YamlEntry`, `YamlProblem`, `yamlValue(node)` for the plain value |
| text changes | `diffText`, `mapOffset` (with `bias` and `deleted`); types `MapOptions`, `TrackedRange`, `TrackOptions` |
| resources | `platformResources` (the platform's `fetch` and `import()`), types `Resources` (`fetchText`, `importModule`, `importCode`), `FetchedText` (`{ text, url }`), `FetchTextOptions` (`signal`, `timeoutMs`, `maxBytes`): `fetchText` rejects with `fetch-timeout` when headers and body took longer than `timeoutMs`; a `Resources` of your own implements it |
| URLs | `resolveUrl(url, base?)`: a shorthand expanded, a relative URL resolved, as a `URL`; `expandShorthand(url)` (`gist:…`, `jsdelivr:…`, see [url-api.md](url-api.md#shorthand-urls)) |
| errors | `isBonsaiError(value)`, `bonsaiError(init)`, types `BonsaiError`, `BonsaiErrorInit` |
| types | `View`, `Part`, `Scope`, `Dispose`, `Command`, `Commands`, `Widget`, `WidgetContext`, `WidgetFence`, `ViewWidgets`, `SharedState`, `ViewItem`, `ViewItemContext`, `ViewItems`, `DocumentSyntax`, `DocumentOptions`, `LoadedContent`, `TextChange`, `TextRange`, `ChangeEvent`, `ChangeKind`, `PendingEdit`, `EditOptions`, `DomainEvent`, `EventFilter` |

AST rules:
- Offsets are absolute, ranges are half-open.
- Every source line belongs to exactly one leaf block; blank lines are `blank` leaves.
- On each line, everything before `contentStart` is container markup.

Front matter is a `front-matter` leaf with `yaml`, the parsed YAML as nodes (`scalar` with `value`, `sequence` with `items`, `mapping` with `entries` of `{ key, keyRange, value, range }`), every node with a `range` into the text, or `problem` (`{ message, range }`) when the YAML is malformed. Core knows YAML, not what a key means.

Errors: everything bonsai throws or reports is a `BonsaiError`, an `Error` with `code` (stable, kebab-case: `command-unknown`), `reason` (what happened, starting with where), `fixes` (what to do, any one is enough), `recoverable` (whether one of the fixes makes the same intent succeed; not after use of something gone, a broken invariant of bonsai, a missing platform feature), and optionally `owner` and `cause`. Branch on `code`, never on the message. The reference is [embedding-bonsai.md](embedding-bonsai.md#310-errors).

A `Syntax` holds syntax only: `name`, `text`, `trigger` and `definition` rules, `verbatim` node types. Syntax can't add blocks; interactive blocks are widgets.

Domain events: everything that happens at application level to a document, its views and its root is published on one stream, `document.observe`, so every event can be a trigger for an agent. Rendering, DOM patching, key dispatch and DOM queries are not published. `source` is `'document'`, `'root'` or the name the view was created with (`'editor'`, `'preview'`, `'view'` by default), from its first event on. A part, an extension or an embedder publishes its own with `document.publish`, a custom view with `ViewHost.publish`; bonsai.md adds `mode.changed` (`{ mode }`, source `'root'`). Examples, the filter and what each event means are in [embedding-bonsai.md](embedding-bonsai.md#311-domain-events).

| type | source | owner | detail |
|---|---|---|---|
| `document.change` | `'document'` | whose code made the change | `{ kind, author, changes, location }` |
| `document.refused` | `'document'` | who tried | `{ kind, author, by, reason }` |
| `syntax.registered`, `syntax.removed` | `'document'` | who registered it | `{ name }` |
| `error` | `'document'` | whose code failed | `{ error }` |
| `resource.requested`, `resource.loaded`, `resource.failed` | `'document'` | | `{ as: 'text' \| 'module' \| 'code', url?, error? }` |
| `command.registered`, `command.removed` | the target | | `{ id }` |
| `command.ran`, `command.failed` | the target | | `{ id, args, result }`, `{ id, args, error }` |
| `view.created`, `view.destroyed` | the view | | `{}` |
| `view.selection` | the view (editor) | | `{ from, to }` |
| `widget.registered`, `widget.removed` | the view | who registered the kind | `{ kind }` |
| `widget.mounted`, `widget.disposed`, `widget.shared` | the view | | `{ kind, range }`, `{ kind }`, `{ kind, value }` |
| `item.added`, `item.removed` | the view | who added it | `{ slot }` |
| `grammar.registered`, `grammar.removed` | `'root'` | who registered it | `{ languages }` |
| `root.created`, `root.destroyed` | `'root'` | | `{ views }`, `{}` |
| `extension.loading`, `extension.active`, `extension.failed`, `extension.removed` | `'root'`, `'document'` for `applyExtensions` | `extension:<src>` | `{ from, src?, error? }` |

`@bonsai/core/internal` shares parsing and document ownership between bonsai's packages. It is not public API.

## `@bonsai/view`

| area | exports |
|---|---|
| custom views | `createViewHost(element, document, { members, parts, widgetsChanged, name, title, slots })` → `{ view, add, publish }`: `members(owner)` adds the view's own members per owner (`ViewOwner`: `owner`, `add`, `guard`), the host the rest of `View`; `widgetsChanged()` when a widget kind was registered on the view or removed; `name` the view's name, the `source` of its events and its key and target in a root (default `'view'`); `title` what messages about its commands call it (`'the outline'`, default `'the view'`); `slots` the elements offered to view items, by name; `add(cleanup)` runs at `destroy()`; `publish(type, detail, owner?)` publishes a domain event of the view, at application level only, to the observers of its document; types `ViewHost`, `ViewHostOptions`, `ViewMembers`, `ViewOwner` |
| key display | `formatBinding('cmd b')` → `⌘B` |
| styles | type `ScopedStyle`: `{ css }` or `{ href }`, what `root.styles.register` and a manifest's `styles` take |

`@bonsai/view/internal` shares key matching, DOM patching, HTML escaping, slugs and scoped styles between bonsai's packages. It is not public API.

## Views

Every view implements `View`, built on `createViewHost`: `name`, `element`, `document`, `reveal(offset)`, `visibleRange()`, `scrollAnchors()`, `commands`, `widgets`, `items`, `use(part)`, `scope(owner)`, `on(event, handler)`, `destroy()`. A part is `Part<View>`: `(view) => void | Promise<void>` with the view scoped to the part, whose `document` is scoped with it; everything registered through them is removed with the part, also after `await`, cleanups outside bonsai go through `view.add`. `destroy()` removes every part, scope and registration of the view; after it every call on the view, its members and its scopes throws `view-destroyed`, not recoverable, except `destroy`, a scope's `add` and `dispose`, and `view.document`: a document outlives its views. A scope disposed while its view lives stays silent: what is registered through it is removed at once. A view follows its document through the document's events; code that needs another view is given it.

`view.commands` holds the commands acting on the view, and every action a user can trigger is one: `register({ id, description, args, run })`, `run(id, args)`, `list()` (a tool manifest). An id is unique per view: `register` throws for a taken one (`command-registered`), `run` for an unknown one (`command-unknown`), naming the view's commands. Two editors on one document each have their own commands; a command runs in the view it is called on.

`view.widgets` holds the widget kinds registered on the view: `register({ kind, mount, styles? })` makes the view show the fences of the kind until disposed (`styles` CSS scoped to the host in the layer `bonsai.widget`), `list()` the kinds, `fences()` their fences as `{ kind, range }`, `mount(host, fence)` fills a host element with the widget of that fence until disposed. A fence object is the fence's identity: every view of the document hands out the same object for as long as the fence lives, its `range` is where the fence is now and `undefined` once it is gone. The widget gets a fresh element in the host's light DOM; an edit around the fence keeps it, one inside calls `update`. `context.fence` is the fence object the instance shows, `context.document` the document scoped to the instance: what the widget registers through it is removed with the instance. `context.shared` (`get`, `set`, `on('change')`) is state the fence's instances share across the views of the document without saving it. The preview renders a host for each fence of a kind registered on it, the editor shows fences as text, a custom view renders hosts for `fences()` and mounts them. An extension's manifest declares `widgets` for every view of its root.

`view.items` holds fence-free UI, a toolbar button or an agent's question, in the slots a view offers: `slots()`, `add({ slot, order?, styles?, mount })` returning `Dispose`. `mount(root, { document, id })` fills a fresh element in a `<bonsai-item>` host placed by `order`; the item is removed with the scope or part that added it. Actions it offers run commands of the view or root the code adding it holds (`editor.commands.run(id)`). The editor and the preview offer no slots; a custom view offers them with `createViewHost`'s `slots`.

Handlers, hooks, transforms, node attributes, syntax rules and widgets that throw are reported as the document's `error` with their owner, wrapped as `owner-code-threw` with the thrown value in `cause`; bonsai carries on (a hook keeps the default rendering). What throws while `use` runs a part throws to the caller.

### `@bonsai/editor`

`createEditor(element, doc, { caret, parts, name })` returns an `EditorAPI`, named `'editor'` unless `name` says otherwise:

| member | purpose |
|---|---|
| `selection` | `get()`, `set({ from, to })`, `reveal()`, `center()`, `restore()` |
| `decorations` | `set`, `get`, `clear` named ranges, styled with `::highlight(name)`, following edits; a range whose text is edited is dropped |
| `nodes.attributes(name, node => attributes)` | `class`, `title`, `aria-*`, `data-*` on the nodes of syntax `name` |
| `nodes.code((code, language) => runs)` | spans with classes in fenced code: runs `{ text, classes }` joining to the code, `undefined` for plain, or a promise: renders again when it settles |
| `keys.bind(binding, commandId, args?)` | run a command of the editor, with JSON arguments, on a key in the editor |
| `on('keydown' \| 'input' \| 'selection' \| 'destroy', handler)` | handlers returning `true` handle the event |

- Built-in parts: `format` (commands `format.bold`, `format.italic`), `softBreak` (`softBreak`), `autoClose` (`code.wrap`, `math.wrap`, `fence.close`), `autoIndent`, `indentOutdent` (`indent`, `outdent`). Without parts the editor only does undo and redo, its commands `undo` and `redo`. The commands are the editor's: `editor.commands.run('format.bold')`.
- Fences stay text; a part registers a kind on the editor with `widgets.register` and mounts hosts of its own outside the editor element.

### `@bonsai/preview`

`createPreview(element, doc, { parts, delay, name })` returns a `PreviewAPI`, named `'preview'` unless `name` says otherwise. It renders on creation and after every text change, `delay` ms after the last one; a preview hidden in the page skips rendering until `update()`.

| member | purpose |
|---|---|
| `update()` | render now, also while hidden, also after state a hook or transform reads changed; leaves the DOM alone when the transformed HTML equals the last patch's |
| `renderHooks(factory)` | render hooks, created once per render; keys: node type, syntax name, `definition:<name>`, `code-block:<language>` |
| `transform(fragment => …)` | change the parsed HTML of every render before the diff |
| `on('render' \| 'destroy', handler)` | `render` after a render changed the DOM |

- No parts installed by default and no third-party dependencies: math renders as its TeX source in `.math-inline` / `.math-block`, fenced code as plain text. bonsai.md typesets math with KaTeX, draws Mermaid diagrams and highlights code with highlight.js in its own parts this way; [embedding-bonsai.md](embedding-bonsai.md#math-diagrams-and-code-highlighting) shows the pattern.
- Render tree: `element`, `isRenderElement`, `RenderNode` (`{ tag, attributes, children }`, `{ text }` or `{ raw }`). A hook returns render nodes, or `undefined` to keep the default, including changes made to `context.default()`.
- `renderPreviewHTML(document.ast, { hooks })` renders without a live element.
- `documentStyles` is a part to opt into: `createPreview(element, doc, { parts: [documentStyles] })` scopes the document's own `<style>` elements to the preview and fetches its `<link rel="stylesheet">` through the document's resources, relative to the document's location. Without it they reach the page as written.
- `<bonsai-extension>` elements are left out of the output: they are instructions, not content.
- Raw HTML from the document reaches the page as written; `<script>` stays inert. Pages showing untrusted documents install a cleaning transform such as [`sanitize`](../examples/security/sanitize.md) ([security.md](security.md)).
- Rendered elements carry `data-source-line` (0-based) for scroll sync; fences of the widget kinds registered on it render as `<bonsai-widget kind>` hosts (their `key` attribute is internal to the preview).

## `@bonsai/extension`

`createRoot(element, { document, views, parts })` builds a root on `element` from a document and the views showing it, `views` the list of them, each known by the name it was created with. The root creates neither and lays out nothing: the caller creates the views on elements inside `element`. It returns a `BonsaiRoot<Views>`, also found as `element.bonsai`; declare the views for typed access: `createRoot<{ editor: EditorAPI; preview: PreviewAPI }>(…)`. It throws when the element holds a root already (`root-exists`), for two views of one name (`view-name-duplicate`) and for a view named `root` (`view-name-reserved`).

| member | purpose |
|---|---|
| `element`, `document`, `views` | the root's element, its document scoped like the root, and its views by the names they were created with: `root.views.editor` |
| `commands` | the commands acting on the root, what parts and extensions add; `register`, `run`, `list` |
| `manifest()` | every command of the root and its views as tools `{ target, id, description, args? }`, `target` being `'root'` or the name of a view |
| `run(target, id, args?)` | runs the command `id` of `target` with checked arguments, returns its result; `target-unknown` names the targets |
| `keys.bind(binding, commandId, args?)` | run a command of the root on a key pressed in the page while the root holds focus or was used last |
| `styles.register({ css } \| { href })` | a stylesheet scoped to the root element; an `href` is fetched through the document's resources |
| `grammars` | `register(grammar)`, `list()`: grammars for the code in fences, `{ languages, rules }`, for the highlighter of a host that has one, as bonsai.md does; one per fence language (`grammar-registered`), a wrong one throws `grammar-invalid`; [embedding-bonsai.md](embedding-bonsai.md#95-grammars-for-fenced-code) |
| `extensions` | `list()` of `ExtensionStatus` (`owner`, `from`, `src`, `state`: `loading`, `active`, `failed`, `error`: a `BonsaiError`), `ready`; the root element's `extensions` attribute reflects it |
| `on('extensions' \| 'grammars' \| 'destroy', handler)` | an extension changed state, a grammar was registered or removed, the root is destroyed |
| `use(part)` | install a root part: `(root) => void \| Promise<void>`, the root with its document and views scoped to the part |
| `scope(owner)` | the root for `owner`: the document and every view scoped to it, all disposed with the scope |
| `destroy()` | disposes every part, scope and extension, destroys the views it was given, frees the element; after it every call on the root throws `root-destroyed`, not recoverable, except `destroy`, a scope's `add` and `dispose`, `document`, `views` and `element` |

- Extensions: a `<bonsai-extension>` declared in the root element or in the document loads a module or a stylesheet under an owner of its own, removed with its declaration. A module's default export is a manifest, an `ExtensionManifest`, every key optional, an unknown key an error (`manifest-invalid`):

  | key | what the root does with it, in this order |
  |---|---|
  | `name` | what the extension is called, for people and lists |
  | `syntax` | `Syntax[]`, registered on the document |
  | `grammars` | `Grammar[]`, registered on the root |
  | `styles` | `ScopedStyle[]`, scoped to the root element; a relative `href` resolves against the extension's `src` |
  | `widgets` | `Widget[]`, registered on every view of the root |
  | `commands` | `Command[]`, registered on the root |
  | `views` | `{ <view name>: part }`, each part installed on the root's view of that name; a root without that view leaves it out |
  | `activate(root, attributes)` | called last, with the root scoped to the extension and the declaration's attributes other than `src`; may be async |

  What is declared is registered before `activate` runs: bonsai calls the extension before the extension calls bonsai.
- `applyExtensions(document)` applies the extensions a document declares to a document in no root: it loads each module through `document.resources`, relative to `document.location`, and registers the `syntax` its manifest declares; nothing else of a manifest applies and no code of the extension is called. It reads the declarations once and needs a DOM. It returns `{ list(), ready, on('extensions', handler), dispose() }`.
- Problems in a declaration (an ignored child, a wrong `bonsai:` key in front matter) are reported once each as the document's `error` with owner `user`: `declaration-child-ignored`, `front-matter-invalid`.
- Types: `BonsaiRoot`, `RootOptions`, `RootViews`, `RootEvents`, `RootKeys`, `RootStyles`, `RootGrammars`, `RootTool`, `Grammar`, `GrammarRule`, `GrammarMatch`, `GrammarRange`, `CodeToken`, `ExtensionManifest`, `Extensions`, `ExtensionState`, `ExtensionStatus`, `AppliedExtensions`.

## Examples

- [proofread.ts](../examples/proofread.md): an agent-style editor part with decorations, a command and one `edit` transaction
- references: `@user`, `#123` and commit hashes as one feature in three modules: [syntax](../examples/references/syntax.md), [editor part](../examples/references/editor.md), [preview part](../examples/references/preview.md)
- [security/sanitize.ts](../examples/security/sanitize.md): `sanitize`, a preview transform cleaning untrusted documents
- [compose/compose.ts](../examples/compose/compose.md): a document composed live of excerpts of other documents with `track`, `refuse` and `edit` on behalf of an author, headless

---
description: "Full reference for embedding the packages in a page: setup, theme, CSS contract, document, editor, preview, parts, syntax, widgets."
bonsai:
  extensions:
    - fullscreen
---
# Embedding Bonsai

Bonsai is four small packages that can be used on their own or together:

| package | what it gives you | depends on |
|---|---|---|
| `@bonsai/core` | `createDocument`: the kernel holding markdown text, syntax, AST, undo history, commands and widgets, without DOM; CommonMark + GFM parser, syntax and bundles | |
| `@bonsai/view` | `createViewHost`: what every view is built on, for views of your own; `formatBinding`: key bindings as they read on the keyboard | `@bonsai/core` |
| `@bonsai/editor` | `createEditor`: a markdown editor on a `contenteditable` element that shows styled source | `@bonsai/core`, `@bonsai/view` |
| `@bonsai/preview` | `createPreview`: markdown rendered as read-only HTML through a render tree | `@bonsai/core`, `@bonsai/view` |

Editor and preview are views of a document. They don't depend on each other: both attach to the same document, which holds the text and the syntax, and each follows its changes (see [Quick start](#quick-start)). An app that only embeds the editor never loads preview code. Agents and apps change the document directly, and every attached view follows.

## Contents
1. [Setup](#setup)
2. [Quick start](#quick-start)
3. [@bonsai/core](#bonsaicore)
4. [@bonsai/editor](#bonsaieditor)
5. [@bonsai/preview](#bonsaipreview)
6. [Features across packages](#features-across-packages)
7. [Widgets](#widgets)
8. [Custom views](#custom-views)
9. [Rules that surprise](#rules-that-surprise)

---

## Setup

The packages are npm workspaces of the bonsai repository. They are marked `private`, so they aren't published to npm. Inside the repository, import them by name and declare them as dependencies:

```json
{
  "dependencies": {
    "@bonsai/core": "*",
    "@bonsai/editor": "*",
    "@bonsai/preview": "*"
  }
}
```

Each package's `exports` point at its TypeScript sources, so a bundler that handles TypeScript (the repository uses Vite) compiles them along with your code.

### Stylesheets

Each UI package has one stylesheet. It is scoped to the class that `createEditor` / `createPreview` adds to your element:

```css
@import url('@bonsai/editor/editor.css');   /* styles .bonsai-editor */
@import url('@bonsai/preview/preview.css'); /* styles .bonsai-preview */
```

Both are in the cascade layer `bonsai.view`, ordered `@layer bonsai.view, bonsai.widget, bonsai.document;`: widget styles beat the views' CSS, and your page's unlayered CSS beats both whatever the specificity. To let something beat your page's CSS, put the page's CSS in a layer too, `bonsai.view` to compete by specificity as before.

### Theme

Colors and fonts come from custom properties. The packages define no fallback values, so set the properties in your page:

```css
:root {
    --bonsai-color-text: #222;
    --bonsai-color-dimmed: #888;   /* markdown syntax in the editor */
    --bonsai-color-muted: #999;
    --bonsai-color-border: #ccc;   /* preview tables and rules */
    --bonsai-color-link: #36c;
    --bonsai-font-serif: Georgia, serif;
    --bonsai-font-sans: system-ui, sans-serif;
    --bonsai-font-mono: ui-monospace, monospace;
}
```

The packages don't style page layout (width, padding, scrolling); that is up to your page.

### CSS contract

Page styles, themes and extensions may rely on these, and they change only with a breaking release:
- the `--bonsai-color-*` and `--bonsai-font-*` properties above, set on any ancestor of a view;
- `.bonsai-editor` and `.bonsai-preview`, the classes `createEditor` and `createPreview` add to your element;
- `bonsai-widget[kind]`, the host of a widget in any view, and the widget's elements in its light DOM;
- the cascade layers `bonsai.view`, `bonsai.widget` and `bonsai.document`, in this order;
- `data-source-line` on the preview's block elements;
- `::highlight(<name>)` for the editor's decorations (`api.decorations.set(name, ranges)`).

Everything else is private and changes without notice: class names inside the views (`.md-*`, `.html-inline-*`, `.math-*`), the elements the renderers emit. bonsai.md adds its root to the contract: `.bonsai-root` and its `mode` attribute (`editor`, `split`, `preview`), its children `.paper` (the editor) and `.preview`, their `::after` spacer that lets a pane scroll past the end of its text (half the pane's height, none in print; set its `height` to scroll further or less), and the slug ids of the preview's headings.

### Math, diagrams and code highlighting

The packages have no third-party dependencies and no parts for these. Math renders as its TeX source in `.math-inline` and `.math-block`, fenced code as plain text. A part adds them with a library it loads with a dynamic `import()` the first time it is needed (see [5.2](#52-preview-parts) and [6.4](#64-preview-render-hooks)): preview render hooks on `inline-math`, `math-block` or `code-block:<language>`, and `api.nodes.code` in the editor (see [4.4](#44-writing-a-part)). bonsai.md typesets math with KaTeX, draws Mermaid diagrams and highlights fenced code with highlight.js this way. The pattern, for inline math:

```ts
import type { Part } from '@bonsai/core';
import { isRenderElement, type PreviewAPI } from '@bonsai/preview';

export const math: Part<PreviewAPI> = (api) => {
    let katex: typeof import('katex').default | undefined;
    let loading = false;
    let installed = true;
    api.add(() => { installed = false; });
    api.renderHooks(() => ({
        nodes: {
            'inline-math': (node, context) => {
                const [math] = context.default();
                if (node.type !== 'inline-math' || !math || !isRenderElement(math)) return undefined;
                if (!katex) {
                    if (!loading) {
                        loading = true;
                        import('katex').then((module) => {
                            katex = module.default;
                            if (installed) api.update(); // render again, now with KaTeX
                        });
                    }
                    return undefined; // the TeX source until KaTeX has loaded
                }
                math.children = [{ raw: katex.renderToString(node.value, { throwOnError: false }) }];
                return undefined;
            },
        },
    }));
};
```

Load the library's stylesheet the same way. bonsai.md's part also typesets `math-block` and keeps each formula's HTML while it stays in the document, so an update typesets only new formulas.

### Untrusted documents

The preview inserts a document's raw HTML as written, event handlers included (see [5.5](#55-raw-html-and-sanitizing)). A page showing documents it doesn't trust installs a sanitizing part. With a Content Security Policy, the packages need `style-src 'unsafe-inline'`: the renderers emit `style` attributes, and so does KaTeX.

---

## Quick start

```html
<div id="editor" contenteditable="true" role="textbox"
     aria-label="Markdown source" aria-multiline="true" spellcheck="false"></div>
<section id="preview" aria-label="Rendered markdown"></section>
```

```ts
import { bonsaiSyntax, createDocument } from '@bonsai/core';
import { createEditor, format, softBreak, autoClose, autoIndent, indentOutdent } from '@bonsai/editor';
import { createPreview } from '@bonsai/preview';
import '@bonsai/editor/editor.css';
import '@bonsai/preview/preview.css';

// One document: text, syntax, AST and undo history. Both views attach to it.
// bonsaiSyntax adds $…$ math, footnotes and abbreviations to CommonMark + GFM.
const doc = createDocument({ text: '# Hello\n\nType **markdown** here, math like $e^{i\\pi} = -1$.', syntax: bonsaiSyntax });

createPreview(document.querySelector<HTMLElement>('#preview')!, doc, {
    delay: 200, // render 200 ms after the last change, bonsai.md's typing debounce
});

createEditor(document.querySelector<HTMLElement>('#editor')!, doc, {
    parts: [
        format({ bold: 'cmd b', italic: 'cmd i' }),
        softBreak,
        autoClose,
        autoIndent,
        indentOutdent({ indent: 'tab', outdent: 'shift tab' }),
    ],
});
```

`createEditor` doesn't make the element editable, so put `contenteditable="true"` on it yourself. The preview follows the document by itself: it renders on creation and after every text change. Without a `syntax` option, the document parses CommonMark + GFM (`gfmSyntax`, see [3.5](#35-syntax-and-parsing)); the math shows as its source until a part typesets it (see [Math, diagrams and code highlighting](#math-diagrams-and-code-highlighting)). The document parses each text version once, and both views read that AST.

The full demo, including a proofreading part and `@user` / `#123` references split into syntax, editor and preview parts, is [main.ts](../examples/main.md); every module it imports has its page beside it.

---

## @bonsai/core

Core is the kernel: a **document** holding markdown text, its syntax, the parsed AST, undo history, commands and widgets, without DOM. Views (the editor, the preview, your own) attach to it; agents and apps edit it directly.

Public API is what `@bonsai/core`, `@bonsai/view`, `@bonsai/editor` and `@bonsai/preview` export. `@bonsai/core/internal` and `@bonsai/view/internal` hold helpers shared by bonsai's own packages; they are not public API and change without notice.

### 3.1 `createDocument(options)`

```ts
interface DocumentOptions {
    text?: string;               // markdown, line endings normalized; default ''
    syntax?: readonly Syntax[];  // syntax in order; default gfmSyntax
}
```

It returns a `BonsaiDocument`:

| member | purpose |
|---|---|
| `text` | current markdown |
| `ast` | the parsed text (`MarkdownDocument`), cached per text version |
| `syntax` | `list()`, `register(syntax)`, `parse(source)` (see [3.5](#35-syntax-and-parsing)) |
| `positionAt(offset)` | leaf block, owned line and innermost list item at an offset (see [3.7](#37-queries)) |
| `isVerbatim(offset)` | whether markdown is not interpreted at an offset: code, math, front matter, strictly inside code spans and nodes the syntax declares verbatim |
| `edit(changes, options?)` | the only way to change the text (see [3.2](#32-edits-and-undo)) |
| `history` | `undo()`, `redo()`, `clear()` |
| `commands` | `register`, `run`, `list` (see [3.3](#33-commands)) |
| `widgets` | `register`, `get`, `list`, `fences` (see [Widgets](#widgets)) |
| `on(event, handler)` | `'change'`, `'syntax'`, `'widgets'`, `'error'` |
| `use(part)` | install a document part (see [3.4](#34-parts-scopes-and-errors)) |
| `scope(owner)` | the document for one owner: its registrations and edits (see [3.4](#34-parts-scopes-and-errors)) |
| `views` | attached views, in attach order |
| `attach(view)` | called by a view's factory, returns its `Dispose` |

The events:

```ts
doc.on('change', ({ text, changes, origin, selection }) => {}); // every text or placed-selection change, also undo and redo
doc.on('syntax', () => {});  // the syntax changed: the AST is parsed with it, views render again
doc.on('widgets', () => {}); // a widget kind was added or removed: views render again
doc.on('error', ({ owner, error }) => {}); // code an owner registered threw later; bonsai carried on
```

A `View` (exported type) is what a view's factory attaches: `element`, `document`, an optional `selection.get()`, an optional `lastFocused()` (when the user last focused it, `performance.now()`, 0 if never), `reveal(offset)` (scroll the part showing `offset` to the middle of the view), `visibleRange()` (the text on screen, by the blocks in view), `scrollAnchors()` (source offsets and their pixel position in the element's scroll content, in document order), `use(part)`, `scope(owner)`, `on('destroy', handler)` and `destroy()`. Code that moves between views, such as scroll sync, works on `doc.views` without knowing their kind.

### 3.2 Edits and undo

`edit` applies one change or a list of changes as one transaction. Offsets refer to the text before the edit; the changes must be sorted and must not overlap. Line endings in `insert` are normalized.

```ts
// Insert a heading: one undo step, the user's selection stays where it was.
doc.edit({ from: 0, to: 0, insert: '# Title\n\n' });

// Bold the text [0, 5): two changes, one undo step, select the bold text.
doc.edit(
    [{ from: 0, to: 0, insert: '**' }, { from: 5, to: 5, insert: '**' }],
    { undo: 'format', selection: { from: 2, to: 7 } },
);
```

Options (`EditOptions`):
- `selection`: the selection after the edit, offsets into the new text. Views place it and reveal it. Without it, views keep the user's selection, mapped through the changes, and don't scroll: leave it out for agents and other programmatic writers.
- `undo`: the undo step name, default `'edit'`. Edits of the same name in quick succession undo together; for user edits only while the caret moves at most one character. Give an edit a name that differs from the previous one to make it a step of its own.

Change events carry the edit's `origin`: `'user'` for edits through the document itself, the owner for edits through a scope (`doc.scope('agent').edit(…)`, see [3.4](#34-parts-scopes-and-errors)); undo and redo fire with `'undo'` and `'redo'`. Edit through a scope for everything the user didn't type or trigger.

An edit outside the text, unsorted or overlapping throws. An edit that changes nothing and places no selection is ignored. Undo restores the text with the selection it had, read from the first attached view that has one. `history.clear()` drops the undo and redo steps.

To keep offsets valid across changes, map them through each change event:

```ts
import { mapOffset, mapRanges, diffText } from '@bonsai/core';

let bookmark = 42;
doc.on('change', ({ changes }) => { bookmark = mapOffset(bookmark, changes); });
```

`mapRanges(ranges, changes)` moves ranges and drops those whose text was replaced. `diffText(before, after)` returns the single `TextChange` turning one text into another, for writers that produce a whole new text: `doc.edit(diffText(doc.text, newText))`.

### 3.3 Commands

A command is a capability users trigger by key and agents call by id. Commands live in the document, so every view and agent sees the same set:

```ts
const dispose = doc.commands.register({
    id: 'note.append',
    description: 'Appends a line to the end of the document.',
    args: { type: 'object', properties: { line: { type: 'string' } }, required: ['line'] },
    run: ({ line }) => doc.scope('notes').edit({ from: doc.text.length, to: doc.text.length, insert: `\n${String(line)}` }),
});

doc.commands.run('note.append', { line: 'Done.' });
doc.commands.list(); // [{ id, description, args? }, …] without run: a tool manifest for agents
```

- Ids are dotted camelCase words (`format.bold`, `softBreak`), unique per document. A command that acts on one view names it with `view`; such an id may be registered once per view, and `run` runs the registration whose view had focus last (`lastFocused`), else the latest. `list()` shows each id once. `register` throws for a malformed or taken id.
- `args` is a JSON schema of the arguments object. `run` checks `required` and the primitive `type` of each property, throws with the schema on a mismatch, and returns the command's result.
- Built in: `undo` and `redo`. The editor's built-in parts add `format.bold`, `format.italic`, `code.wrap`, `math.wrap`, `fence.close`, `indent`, `outdent` and `softBreak` (see [4.3](#43-built-in-parts)).
- The editor binds keys to commands with `keys.bind` (see [4.2](#42-editorapi)).

### 3.4 Parts, scopes and errors

Everything is registered at run time and returns a `Dispose` that removes it again; calling it twice does nothing. That holds for `doc.on`, `doc.use`, `doc.commands.register`, `doc.syntax.register` and `doc.widgets.register`, and in the views for `use`, `on`, `keys.bind`, `nodes.attributes`, `nodes.code`, `renderHooks` and `transform`. Views render again when a registration changes their output.

A **scope** is the document, or a view, for one owner (an agent, a plugin): same members, plus `owner`, `add` and `dispose`. Everything registered through it belongs to the owner, and edits through it carry the owner as origin:

```ts
const agent = doc.scope('agent:outline');
agent.commands.register({ id: 'outline.refresh', description: 'Rebuilds the outline.', run: refreshOutline });
agent.on('change', ({ origin }) => { if (origin !== agent.owner) scheduleRefresh(); });
agent.edit({ from: 0, to: 0, insert: '[TOC]\n\n' }); // origin 'agent:outline'
agent.add(() => clearTimeout(refreshTimer));         // a cleanup outside bonsai

agent.dispose(); // removes every registration of the scope, newest first
```

- `add(dispose)` collects a cleanup of something outside bonsai (timer, worker, page listener) and returns a `Dispose` that also removes it from the scope.
- `dispose()` removes the scope's registrations and nested scopes, newest first. Edits stay in the text and the undo history. What is registered through the scope afterwards is removed at once: code still running for the owner, past an `await`, leaves nothing behind.
- `scope(owner)` on a scope starts a nested scope with a new owner, removed with its parent.
- A view's scope (`editor.scope(owner)`) also scopes its `document`: registrations through either belong to the owner.

A **part** is a function installed with `use(part)` into a document or a view: `(host) => void | Promise<void>`, where `host` is the document or view scoped to the part (`Part<Host>`). `use` keeps the owner of the host it is called on: a part installed by an agent edits as the agent, one installed on the document itself edits as `'user'`. Its `Dispose` removes everything registered through `host`, also after an `await`, and what the part registers after its `Dispose` is removed at once; anything else the part sets up goes through `host.add`. A part returning a function throws: cleanups go through `host.add`.

```ts
import type { Part } from '@bonsai/core';

const wordCount = (status: HTMLElement): Part<BonsaiDocument> => (doc) => {
    const show = (): void => { status.textContent = `${doc.text.split(/\s+/).filter(Boolean).length} words`; };
    doc.on('change', show);
    doc.add(() => { status.textContent = ''; });
    show();
};

const dispose = doc.use(wordCount(statusElement));
```

**Errors.** What throws while `use` runs a part throws to the caller, after the part's registrations are removed. Code bonsai calls later — event handlers, key handlers, render hooks, transforms, node attributes, code highlighting, syntax rules, widgets, a part's rejected promise — is isolated: the error goes to `doc.on('error', ({ owner, error }) => …)` with the owner of the scope that registered it, the other handlers keep running, a throwing hook keeps the default rendering, a throwing syntax rule matches nothing, a throwing widget shows nothing. Without an `error` handler bonsai logs it to the console. Commands are not isolated: `commands.run` throws to its caller.

### 3.5 Syntax and parsing

- The parser handles CommonMark + GFM tables, task lists and strikethrough, plus bonsai's block syntax: `$$…$$` math blocks, front matter, and allowlisted inline HTML spans.
- A `Syntax` adds the rest. `gfmSyntax`: extended autolinks (`autolinks`). `bonsaiSyntax`: those plus `math` (`$…$`), `footnotes` and `abbreviations`.
- A document's syntax is `gfmSyntax` by default. `createDocument({ syntax })` replaces it: `createDocument({ syntax: bonsaiSyntax })` reads bonsai's dialect, `createDocument({ syntax: [...bonsaiSyntax, references] })` extends bonsai's dialect.
- `doc.syntax.register(syntax)` adds a syntax after the current ones at run time; its name must be new. Its `Dispose` removes it. Both re-parse the text, fire `'syntax'`, and the views render again. `doc.syntax.list()` returns the syntax in order, as registered.
- `doc.syntax.parse(source)` parses any text with the document's syntax, cached by text.
- The document normalizes `\r\n` and `\r` to `\n` in `text` and in every `insert`. All offsets refer to the normalized text, so normalize text that enters your code from elsewhere before you compute offsets in it.

### 3.6 The AST

- Offsets are absolute and ranges are half-open (`{ start, end }`).
- **Line ownership**: every source line belongs to exactly one leaf block. Blank lines are `blank` leaves, so walking the leaves visits every line exactly once.
- On each line, everything before `line.contentStart` is markup: blockquote markers, list markers, indentation. Within a node, any part of `range` not covered by a content sub-range is also markup (delimiters, brackets).

Block types:
- containers: `blockquote`, `list`, `list-item`
- leaves: `paragraph`, `heading`, `thematic-break`, `code-block`, `math-block`, `front-matter`, `html-block`, `table`, `link-definition`, `footnote-definition`, `abbreviation-definition`, `definition` (a syntax's), `blank`

Inline types: `text`, `escape`, `entity`, `code-span`, `inline-math`, `emphasis` / `strong` / `strikethrough`, `link` / `image`, `autolink`, `raw-html`, `html-span`, `soft-break`, `footnote-reference`, `abbreviation`, `extension` (a syntax's).

`inline-math`, `footnote-reference`, `abbreviation`, their definitions and extended autolinks only appear when their syntax is in the document's syntax.

The AST types are exported from `@bonsai/core`; [markdown.md](markdown.md#ast) describes ranges, line ownership and markup.

### 3.7 Queries

```ts
import { createDocument, isVerbatimLeaf } from '@bonsai/core';

const doc = createDocument({ text: '- one\n- two' });
const { leaf, line, item } = doc.positionAt(7); // leaf block, owned line, innermost list item
isVerbatimLeaf(leaf);                           // code, math, front matter
doc.isVerbatim(7);                              // also strictly inside code spans and the syntax's verbatim nodes
```

`doc.ast.children` are the top-level blocks; containers hold their blocks in `children`.

### 3.8 Key binding strings

Bindings are strings like `'cmd b'` or `'shift tab'`. Modifiers are `cmd` (or `meta`), `ctrl`, `shift` and `alt`, with the key last (`space` means the space bar). `cmd` means ⌘ on a Mac and Ctrl elsewhere. Every modifier must match exactly, so `'cmd b'` doesn't fire for ⇧⌘B. The editor binds them with `keys.bind` (see [4.2](#42-editorapi)). `formatBinding` from `@bonsai/view` shows a binding as it reads on the keyboard.

```ts
import { formatBinding } from '@bonsai/view';

formatBinding('shift cmd p'); // '⇧⌘P' on a Mac
```

---

## @bonsai/editor

The editor turns a `contenteditable` element into a markdown editor that shows **styled source**. The element's `textContent` is always exactly the markdown, so copying from it gives back what was typed. Every keystroke becomes a document edit first, and the DOM is updated from the document.

### 4.1 `createEditor(element, doc, options)`

```ts
interface EditorOptions {
    caret?: number;              // caret offset after the initial render, centered in view when > 0
    parts?: Part<EditorAPI>[];   // installed in order with use, before the first render
}
```

The text, its syntax and the undo history come from the document `doc`. It returns an `EditorAPI`, a `View` attached to `doc`. Parts receive it scoped to themselves (see [3.4](#34-parts-scopes-and-errors)).

### 4.2 `EditorAPI`

| member | purpose |
|---|---|
| `element` | the editor element |
| `document` | the document the editor shows and edits, scoped like the editor |
| `selection` | `get()`, `set(range)` (no scrolling), `reveal()` (caret into view), `center()` (caret to the middle), `restore()` (the last selection made while the editor was editable); ranges are `{ from, to }` |
| `decorations` | `set(name, ranges)`, `get(name)`, `clear(name)`: named ranges styled with `::highlight(name)` (see [4.5](#45-programmatic-edits-and-decorations-agents-proofreaders)) |
| `nodes` | `attributes(name, (node) => attributes)`: attributes on the nodes of the syntax `name`; `code((code, language) => runs)`: spans with classes in fenced code (see [6.3](#63-editor-node-attributes)) |
| `keys` | `bind(binding, commandId, args?)`: run the document's command, with `args`, when the binding is pressed in the editor; the command checks `args` against its schema when the key runs it |
| `use(part)` | install a part at any time, returns its `Dispose` (see [4.4](#44-writing-a-part)) |
| `scope(owner)` | the editor for one owner, its `document` scoped with it (see [3.4](#34-parts-scopes-and-errors)) |
| `on(event, handler)` | `'keydown'`, `'input'`, `'selection'`, `'destroy'` |
| `widgets` | `show(kinds)`, `shows(kind)`, `mount(host)`: none shown by default, the fences stay text; a part mounts hosts outside the element (see [Widgets](#widgets)) |
| `reveal(offset)` | scroll the text at `offset` to the middle of the view; the selection stays |
| `visibleRange()` | the text on screen, by the blocks in view |
| `destroy()` | fire `'destroy'`, dispose the installed parts, scopes and registrations, detach from the document, remove listeners and the `.bonsai-editor` class |

`selection.get()` returns the selection while the user is in the editor, else the last one made there. The events:

```ts
api.on('keydown', (event: KeyboardEvent) => boolean);               // true claims the key: default prevented, later handlers skipped
api.on('input', (event: InputEvent, selection: TextRange) => boolean); // before the editor applies event.inputType at selection; true when handled
api.on('selection', (selection: TextRange) => void);                // after an edit and after the user moved the selection
api.on('destroy', () => void);
```

React to text changes with `api.document.on('change', …)`.

### 4.3 Built-in parts

Without parts, the editor only responds to undo and redo. Add what you need:

| part | commands | behavior |
|---|---|---|
| `format({ bold, italic })` | `format.bold`, `format.italic` | toggle `**bold**` / `_italic_` on the selection |
| `softBreak` | `softBreak`, bound to ⇧↩ | inserts `<br>` inline and `\n` inside code or math |
| `autoClose` | `code.wrap`, `math.wrap`, `fence.close` (unbound) | auto-closes `` ` `` (not before a word, not when it closes a code span) and `(` `[` `{`, types over closers, wraps a selection in code or math on `` ` `` / `$`, completes HTML closing tags and code/math fences that need a closer |
| `autoIndent` | | ↩ continues list and blockquote prefixes; on an empty line it leaves the innermost level |
| `indentOutdent({ indent, outdent })` | `indent`, `outdent` | indents or outdents by 2 spaces; on a list item it nests under the previous item or moves up to the parent list |

The options of `format` and `indentOutdent` are key bindings (see [3.8](#38-key-binding-strings)). Their commands are registered on the document, so agents run them by id too: `doc.commands.run('format.bold')` toggles bold on the editor's selection.

### 4.4 Writing a part

An editor part is a `Part<EditorAPI>`: `(api) => void | Promise<void>`, where `api` is the editor scoped to the part. Parts that take options are written as factories that return one. Install it with the `parts` option or with `api.use(part)` at any time. The `Dispose` of `use` removes everything registered through `api` and `api.document` (`on`, `keys.bind`, `nodes.*`, `commands.register`, `widgets.register`, nested `use`), also after an `await`, and runs the cleanups given to `api.add`.

**Reacting to the caret by reading the AST**:

```ts
import type { Part } from '@bonsai/core';
import type { EditorAPI } from '@bonsai/editor';

export function blockStatus(status: HTMLElement): Part<EditorAPI> {
    return (api) => {
        api.on('selection', ({ from }) => {
            const { leaf, item } = api.document.positionAt(from);
            status.textContent = item ? `${leaf.type} in a list item` : leaf.type;
        });
    };
}
```

**A command with a key**:

```ts
import type { Part } from '@bonsai/core';
import type { EditorAPI } from '@bonsai/editor';

export function insertDate(key: string): Part<EditorAPI> {
    return (api) => {
        api.document.commands.register({
            view: api, // per editor: two editors on one document both install it
            id: 'insert.date',
            description: "Inserts today's date at the caret in the editor.",
            run: () => {
                const { from, to } = api.selection.get();
                const date = new Date().toISOString().slice(0, 10);
                const caret = from + date.length;
                api.document.edit({ from, to, insert: date }, { undo: 'insert-date', selection: { from: caret, to: caret } });
            },
        });
        api.keys.bind(key, 'insert.date');
    };
}
```

Guidelines:
- Change the text only with `api.document.edit`. Never change the element's DOM yourself.
- Get markdown structure from the document (`positionAt`, `ast`). Don't match markdown with your own regexes.
- Skip formatting inside code and math: `if (api.document.isVerbatim(offset)) return;`
- Make what users trigger a command bound with `keys.bind`, so agents can run it by id. Don't bind Alt/Option + letter, because those keys type characters on many keyboard layouts.
- Register DOM listeners on `api.element`, not on `document`, and remove them with `api.add(() => …)`.

### 4.5 Programmatic edits and decorations (agents, proofreaders)

`api.decorations` and edits through a scope without a `selection` let code mark and change the text while the user is typing in it:

```ts
// Mark ranges. The marks follow the user's typing; a range whose text is edited is dropped.
api.decorations.set('proofread', [{ from: 12, to: 15 }]);

// Apply a suggestion to every mark as one undo step, without moving the user's caret.
const changes = api.decorations.get('proofread').map((range) => ({ ...range, insert: 'the' }));
api.document.scope('proofread').edit(changes, { undo: 'proofread' });
```

```css
::highlight(proofread) {
    text-decoration: underline wavy #d33;
}
```

Decorations use the CSS Custom Highlight API and never touch the editor DOM. `get` returns the ranges sorted, after mapping through edits. Browsers without the API still keep and move the ranges, but don't show them. If an async check comes back after the text has changed, its offsets are stale: compare `api.document.text` with the text you checked before applying it. [proofread.ts](../examples/proofread.md) shows the complete pattern, including a command and its key.

### 4.6 Undo

Undo lives in the document (see [3.2](#32-edits-and-undo)). The editor maps ⌘Z / ⇧⌘Z (also with Ctrl) and the browser's undo and redo input to `doc.history`. Edits of the same `undo` name in quick succession are undone together. `autoClose`, for example, records the typed character and the inserted closer as two steps with different names, so a single undo removes only the closer.

---

## @bonsai/preview

The preview renders a document as read-only HTML. It patches the DOM in place, so scroll position, open `<details>` and other node state survive updates. It works without the editor.

### 5.1 `createPreview(element, doc, options)`

```ts
interface PreviewOptions {
    parts?: Part<PreviewAPI>[]; // installed in order with use, before the first render
    delay?: number;             // ms after the last text change before rendering; default 0
}
```

It returns a `PreviewAPI`, a `View` attached to `doc`:

| member | purpose |
|---|---|
| `element` | the preview element |
| `document` | the document the preview shows, scoped like the preview |
| `update()` | render now, also while hidden, also after state a hook or transform reads changed; leaves the DOM alone when the transformed HTML equals the last patch's |
| `renderHooks(factory)` | add render hooks (see [6.4](#64-preview-render-hooks)) |
| `transform(handler)` | change the parsed HTML of every render (see [5.5](#55-raw-html-and-sanitizing)) |
| `use(part)` | install a part at any time, returns its `Dispose` |
| `scope(owner)` | the preview for one owner, its `document` scoped with it (see [3.4](#34-parts-scopes-and-errors)) |
| `on(event, handler)` | `'render'` (after a render changed the DOM), `'destroy'` |
| `widgets` | `show(kinds)`, `shows(kind)`, `mount(host)`: every kind shown by default, `widgets` option to name some (see [Widgets](#widgets)) |
| `reveal(offset)` | scroll the element rendered from `offset`'s line to the middle of the view |
| `visibleRange()` | the source text of the elements on screen |
| `destroy()` | fire `'destroy'`, dispose the installed parts, scopes, registrations and widgets, detach from the document, remove listeners and the `.bonsai-preview` class |

```ts
import { createDocument } from '@bonsai/core';
import { createPreview } from '@bonsai/preview';

const doc = createDocument({ text: '# Hello' });
const preview = createPreview(element, doc);
```

The preview has no built-in parts (see [Math, diagrams and code highlighting](#math-diagrams-and-code-highlighting)).

The preview follows its document: it renders on creation, after every text change (`delay` ms after the last one), and when the syntax, the widget kinds, its hooks or its transforms change. A preview that is in the page but not visible skips rendering; call `update()` when you show it. Transforms run on every render, and a render whose transformed HTML equals the last patch's leaves the DOM alone: changes a script in the page made to the preview stay until the document, the hooks or the transforms' result change. A hook or transform reading state outside the document, such as an answer arriving later, calls `update()` when that state changes.

Copying from the preview puts plain text on the clipboard, not HTML.

The document's raw HTML reaches the page as written (see [5.5](#55-raw-html-and-sanitizing)).

### 5.2 Preview parts

A preview part is a `Part<PreviewAPI>`: `(api) => void | Promise<void>`, where `api` is the preview scoped to the part. What it registers through `api` (`renderHooks`, `transform`, `on`, nested `use`) is removed with it, like in the editor (see [4.4](#44-writing-a-part)). It does three kinds of work:
- **Change what is rendered** (attributes, elements, content): register render hooks with `api.renderHooks` (see [6.4](#64-preview-render-hooks)). Their output survives updates.
- **Change the markup** of every render before it reaches the page (add attributes, wrap, split, move or remove elements): register a transform with `api.transform` (see [5.5](#55-raw-html-and-sanitizing)). Don't change the page after `render` instead: the next render of a changed document undoes it and reports a change across the whole preview.
- **Measure the page**: `api.on('render', …)` runs only after a render that changed the DOM.

A look CSS can give on its own needs no part: a stylesheet styles hovered elements with `:hover` and `:has()`, and elements by their scroll position with scroll-driven animations (`animation-timeline: view()`), without listeners or renders.

Behavior on rendered elements (clicks, hovers) listens on `api.element` and matches `event.target.closest(…)`. Listeners attached in a transform don't last: the patch keeps the live elements and drops the transformed ones that match them.

```ts
import type { Part } from '@bonsai/core';
import type { PreviewAPI } from '@bonsai/preview';

export const externalLinks: Part<PreviewAPI> = (api) => {
    api.transform((content) => {
        for (const link of content.querySelectorAll<HTMLAnchorElement>('a[href^="http"]')) {
            link.rel = 'noopener noreferrer';
        }
    });
};
```

If a part needs a third-party library, load it with a dynamic `import()` the first time it is needed, as the [math part](#math-diagrams-and-code-highlighting) does.

### 5.3 Scroll sync anchors

Rendered elements carry `data-source-line` (0-based source line). The preview's `scrollAnchors()` turns the shown ones into offsets with pixel positions (an element a stylesheet hides has no position), like the editor's for its blocks with text; bonsai.md's scroll sync interpolates between the anchors of any two views. The preview's `reveal(offset)` and `visibleRange()` are built on them too, so code that only needs to show an offset or read what is on screen can use the `View` members of every view in `doc.views`.

### 5.4 Rendering without a live element

`renderPreviewHTML(ast, { hooks }?)` returns the HTML string for a parsed document, with render hook factories (see [6.4](#64-preview-render-hooks)):

```ts
import { createDocument } from '@bonsai/core';
import { renderPreviewHTML } from '@bonsai/preview';

const html = renderPreviewHTML(createDocument({ text: '# Title\n\nBody' }).ast);
```

The default renderer emits no heading IDs: add them with a `heading` render hook that sets `id` on the element of `context.default()`, as bonsai.md does. Widget fences render as code: widgets need a live view.

The string is the spec output, with the document's raw HTML as written.

### 5.5 Raw HTML and sanitizing

A markdown document may contain any HTML, and the preview inserts it as written: event handlers, frames, `<style>` and `javascript:` links reach the page. `<script>` elements stay inert, because the patch parses HTML in a `<template>`.

`api.transform(handler)` changes the parsed HTML (a `DocumentFragment`) of every render, before it is compared with the page. Removed markup never reaches the page and doesn't count as a change. A page showing untrusted documents installs a transform that cleans them; [sanitize.ts](../examples/security/sanitize.md) is one:

```ts
import { sanitize } from './security/sanitize';

const preview = createPreview(element, doc, { parts: [sanitize] });
```

Its rules and reasons are in [security.md](security.md). Code inserting `renderPreviewHTML` output itself cleans it with the example's `cleanHtml`.

---

## Features across packages

A feature such as `@user` mentions has syntax and a look in each view. Each part lives in the package it belongs to:

| part | package | registered with |
|---|---|---|
| syntax: rules, verbatim nodes | `@bonsai/core` | a `Syntax` in the document's syntax: `createDocument({ syntax })` or `doc.syntax.register` |
| look in the editor: attributes on its nodes | `@bonsai/editor` | a `Part<EditorAPI>` calling `api.nodes.attributes` |
| look in the preview: render hooks | `@bonsai/preview` | a `Part<PreviewAPI>` calling `api.renderHooks` |

The syntax belongs to the document, so every view reads the same syntax and the same parse. Give each view its own part:

```ts
import { bonsaiSyntax, createDocument } from '@bonsai/core';

const doc = createDocument({ syntax: [...bonsaiSyntax, references] });
createEditor(editorElement, doc, { parts: [referencesEditor] });
createPreview(previewElement, doc, { parts: [referencesPreview({ resolve })] });
```

A feature can also arrive at run time; add its syntax before its view parts:

```ts
const disposeSyntax = doc.syntax.register(references);
const disposeEditorPart = editor.use(referencesEditor);
const disposePreviewPart = preview.use(referencesPreview({ resolve }));
```

A view without a part still shows the nodes: the editor as a plain span, the preview as source text. A view part whose key the document's syntax can't produce throws when it is registered, so a part without its syntax fails loudly.

A `Syntax` is a plain object; every member except `name` is optional:

```ts
interface Syntax {
    name: string;                 // [a-z][a-z0-9-]*, unique, not a node type
    text?: TextRule;              // inline syntax found in plain text (L1)
    trigger?: TriggerRule;        // inline syntax claimed at a character (L2)
    definition?: DefinitionRule;  // single-line definitions at paragraph start
    verbatim?: readonly string[]; // node types or its own name whose content is not markdown
}
```

The order of the syntax matters: rules of the same kind run in it. The built-in `autolinks`, `math`, `footnotes` and `abbreviations` are written on this API. They convert their matches to typed AST nodes (`inline-math`, `footnote-reference`, …), which both views render themselves.

### 6.1 Inline syntax

Rules work on the **inline text** of a leaf: its content lines joined with `\n`. Their indices are mapped back to source offsets. A match becomes an `extension` node named after the syntax:

```ts
interface InlineMatch {
    start: number; end: number;          // the node, indices into the inline text
    content?: { start: number; end: number }; // the rest of the match is markup
    children?: boolean;                  // parse content as inline markdown
    data?: Record<string, string>;
}
```

- **`TextRule.find(text, from, to, context)`** returns the first match in `[from, to)`, a run of plain text. Text rules run after emphasis, links and code are resolved, so they never see code, links, autolinks or raw HTML. Use them for words: mentions, issue numbers, emoji shortcodes.
- **`TriggerRule { character, parse(text, start, context) }`** claims text where `character` occurs, during the scan, before emphasis and links, like a code span. Return `null` to leave the character to the next rule and to CommonMark. Use it for syntax whose content must not be parsed as markdown, such as `{{var_name}}`.
- `context` gives the document's `definitions` and whether the text is in a table cell.
- **`toNode`** (on either rule) converts the extension node to a built-in inline type; the built-in syntax does this, so its nodes keep types like `inline-math`.
- **`verbatim`** lists node types or the syntax's own name whose content is not markdown: `doc.isVerbatim` is true strictly inside them, so formatting parts leave them alone. `math` declares `inline-math` verbatim.
- A rule that throws matches nothing and is reported as `error` (see [3.4](#34-parts-scopes-and-errors)).
- Keep the parser pure: rules only recognize syntax. Resolve URLs and look up data in the views, so changed data needs no re-parse.

The `references` example ([syntax.ts](../examples/references/syntax.md)) finds `@user`, `#123` and commit hashes with a text rule:

```ts
export const references: Syntax = {
    name: 'references',
    text: {
        find(text, from, to) {
            // …the first whole-word reference in text.slice(from, to)
            return { start, end, content: { start: start + 1, end }, data: { kind, value } };
        },
    },
};
```

### 6.2 Definitions

A **`DefinitionRule`** recognizes single-line definitions at the start of a paragraph, as footnotes (`[^1]: text`) and abbreviations (`*[HTML]: …`) do. `match(line)` gets the line's content and returns the `label` and `content` spans in it, or `null`. Definition rules are tried before link reference definitions. Each match becomes a `definition` leaf owning its line, with `content` parsed as inlines, and is listed in `doc.ast.definitions.extensions.get(name)` by label (first wins). `toBlock` converts it to a built-in leaf type.

There are no block rules: new block syntax would cut into the CommonMark block algorithm. Interactive blocks are [widgets](#widgets) on fenced code blocks instead.

### 6.3 Editor node attributes

The editor shows source, so a part cannot change what it displays, only how it looks:

- An `extension` node renders as `<span data-md="<name>">`, its markup (outside `content`) styled as syntax, its content as text or as its children.
- `api.nodes.attributes(name, (node) => attributes)` adds `class`, `title`, `aria-*` and `data-*` (not `data-md`) to the spans of the syntax `name`; other attributes are skipped, nothing becomes interactive. One function per name. It can be registered at any time, the editor renders again; it throws for a name that is not a syntax of the document.

```ts
import type { Part } from '@bonsai/core';
import type { EditorAPI } from '@bonsai/editor';

export const referencesEditor: Part<EditorAPI> = (api) => {
    api.nodes.attributes('references', (node) => ({ class: `reference reference-${node.data.kind}` }));
};
```

- `api.nodes.code((code, language) => runs)` wraps the text of fenced code in spans: it receives a fenced block's code without its fences and the info string's first word, and returns runs `{ text, classes }` (the class attributes of the tokens the text is nested in, outer first) whose texts join to the code, `undefined` to leave it plain, or a promise while it gets ready (a grammar loading): the editor renders again when the promise settles. The editor reopens a token's spans on every line, so the text stays the source. One function per editor; it throws for runs that don't join to the code. bonsai.md's `codeHighlight` is `api.nodes.code` with highlight.js.

### 6.4 Preview render hooks

The preview renders a **render tree** of element objects (`RenderNode`: `{ tag, attributes, children }`, `{ text }` or `{ raw }`), then serializes it. A preview part registers a factory with `api.renderHooks`, at any time; the preview renders again. The factory is called once per render, so its hooks can keep state across nodes (numbering, unique ids):

```ts
interface PreviewRenderHooks {
    nodes?: Record<string, PreviewNodeHook>;
    finish?: (context: PreviewContext) => RenderNode[]; // appended after the content and the footnotes
}
type PreviewNodeHook = (node: Block | Inline, context: PreviewNodeContext) => RenderNode | RenderNode[] | undefined;
```

- **Keys**: a node type (`'heading'`, `'link'`), a syntax name for its `extension` nodes, `definition:<name>` for its definitions, `code-block:<language>` for fenced code by the info string's first word. Other keys, and syntax names the document lacks, throw.
- **Return** nodes to replace the rendering, or `undefined` to keep the default, including changes made to what `context.default()` returned. `default()` is the previous hook's rendering (registration order), else the built-in one; a `code-block:<language>` hook wraps the `code-block` hooks. It is computed once per hook.
- `context.render(nodes)` renders blocks or inlines through the hooks, `context.plainText(inlines)` gives their text without markup, `context.document` the parsed document.
- `element(tag, attributes, children)` builds an element; `isRenderElement(node)` tells elements from text. Both come from `@bonsai/preview`.
- Without a hook, an `extension` node renders as its escaped source text and a `definition` as nothing.
- A hook that throws keeps the default rendering and is reported as `error`.
- Hook output passes through the transforms like everything else (see [5.5](#55-raw-html-and-sanitizing)).

Linking references ([preview.ts](../examples/references/preview.md)):

```ts
import type { Part } from '@bonsai/core';
import { element, type PreviewAPI } from '@bonsai/preview';

export function referencesPreview(options: ReferencesPreviewOptions): Part<PreviewAPI> {
    return (api) => {
        api.renderHooks(() => ({
            nodes: {
                references: (node, context) => {
                    if (node.type !== 'extension') return undefined;
                    const href = options.resolve(node.data.kind as ReferenceKind, node.data.value);
                    if (href === undefined) return undefined; // the default: the source text
                    const text = context.document.source.slice(node.range.start, node.range.end);
                    return element('a', { href, class: 'reference' }, [{ text }]);
                },
            },
        }));
    };
}
```

Adding ids to headings:

```ts
import type { Part } from '@bonsai/core';
import { isRenderElement, type PreviewAPI } from '@bonsai/preview';

export const headingIds: Part<PreviewAPI> = (api) => {
    api.renderHooks(() => {
        const used = new Map<string, number>(); // ids unique per render
        return {
            nodes: {
                heading: (node, context) => {
                    const [heading] = context.default();
                    if (node.type !== 'heading' || !heading || !isRenderElement(heading)) return undefined;
                    const slug = context.plainText(node.inlines).trim().toLowerCase().replace(/[^\p{L}\p{N}]+/gu, '-');
                    const count = used.get(slug) ?? 0;
                    used.set(slug, count + 1);
                    heading.attributes.id = count === 0 ? slug : `${slug}-${count}`;
                    return undefined;
                },
            },
        };
    });
};
```

### 6.5 One feature, one module per package

Ship a feature's parts as separate modules, as the `references` example does with [syntax.ts](../examples/references/syntax.md), [editor.ts](../examples/references/editor.md) and [preview.ts](../examples/references/preview.md). An app that only embeds the editor imports the syntax and the editor part and never loads preview code; a new view adds its own part without touching the others. Options belong to the part that uses them: `resolve` is an option of `referencesPreview`, not of the syntax.

---

## Widgets

A widget is interactive UI for a fenced code block: a chart, a form, a control. The fence's info string's first word is the widget's kind, and the fence's content is its state, so the state lives in the document, undoes with it and travels with it:

````markdown
```counter
3
```
````

Register a kind on the document; both views render it, or only those its `views` name:

```ts
import type { Widget } from '@bonsai/core';

const counter: Widget = {
    kind: 'counter',
    mount(root, { source, write }) {
        let count = Number(source) || 0;
        const button = document.createElement('button');
        const show = (): void => { button.textContent = `Clicked ${count} times`; };
        button.addEventListener('click', () => write(String(count + 1)));
        show();
        root.append(button);
        return {
            update(next) { count = Number(next) || 0; show(); },
            dispose() { button.remove(); },
        };
    },
};

const disposeCounter = doc.widgets.register(counter);
```

- **Kinds** match `[a-z][a-z0-9-]*` and are unique per document; `widgets.register` throws otherwise. Adding or removing a kind fires `'widgets'`, and the views render again. `widgets.get(kind)` returns the widget as registered, `widgets.list()` the registered kinds.
- **`widgets.fences()`** lists the fences of registered kinds in document order as `{ key, kind, range }`. A fence keeps its key through every edit that keeps the start of its opening line and its kind: typing around or inside it, other fences added or removed, a replacement of the whole text that changes other parts only. A new fence, a changed kind word or a fence brought back by undo gets a new key; keys are never reused.
- **Errors**: a `mount`, `update` or `dispose` that throws is reported as `error`; a widget whose `mount` throws shows nothing, the others keep running.
- **`mount(root, context)`** gets `root`, an empty element in the light DOM of the view's `<bonsai-widget>` host, owned by bonsai: fill it. It inherits the view's font and colors and page CSS reaches it, as any element on the page; ARIA references, focus, forms and selection work as everywhere. `context` holds `source` (the fence's content), `document`, `key` (the fence's key), `id(name)`, `write` and `shared`.
- **`styles`** is the widget's CSS, scoped to its host (`:scope`) and what is inside, in the layer `bonsai.widget`: it beats the view's CSS whatever the specificity, and the page's CSS beats it. A property the widget doesn't set inherits from the view, so a widget blends in by default; `* { all: revert; }` first drops the view's styles inside it. Custom properties the widget documents (`--poll-accent`) let a page restyle it. A look or state CSS can express (`:hover`, `:checked`, `:has()`, an open `<details>`) belongs here, not in listeners: nothing to keep in sync, nothing to remove in `dispose`.
- **Events** bubble from the widget through the view to your page, as on any page; a widget tells the page something with a bubbling `CustomEvent`. A widget that handles an event calls `preventDefault()`: bonsai's listeners on the way (bonsai.md's page keys, the preview's `copy`) skip an event whose `defaultPrevented` is set, and your page still sees it. `stopPropagation()` hides it from everyone above.
- **`context.shared`** holds state the instances of one fence share across views but that isn't content: the open tab, a playback position. `shared.get()` returns the value last set (`undefined` before), so an instance mounted later starts from it; `shared.set(value)` calls the `shared.on('change', handler)` handlers of every instance, the caller's included, and changes nothing for an equal value. The document holds it in memory: it is never written to the text, never saved, and goes with the fence. Handlers are removed with their instance.
- **`context.id(name)`** returns an element id unique to the instance in its view and the same when it mounts again: use it for `<label for>`, `aria-labelledby` and other references, never a fixed id, which would repeat in every view showing the widget.
- **The instance** `mount` returns has `dispose()`, which removes listeners, timers and workers, and an optional `update(source)`, called when the fence's content changes. Without `update`, a changed fence mounts the widget again.
- **`write(source)`** replaces the fence's content as one undo step with origin `widget:<kind>`; every view's instance then gets `update`. It throws when the fence is inside a list or a blockquote, or is gone.
- **Each view mounts its own instance**: keep the state in the fence, not in the instance.
- **Views choose the kinds they show.** The preview shows every registered kind, the editor and custom views none; a view not showing a kind shows its fence as if no widget were registered. Pass `widgets: ['chart']` (or `'*'`) to `createPreview`, `createEditor` or `createViewHost`, and add kinds at run time with `view.widgets.show(['chart'])`, which returns a `Dispose`.
- **In the preview**, a `<bonsai-widget kind="…" key="…">` host replaces the fence, with the fence's `data-source-line`. Text typed around the fence keeps the host and the widget's DOM: focus, a playing video, a running computation stay.
- **In the editor**, the fence stays editable text. A part hosting widgets shows their kinds and mounts hosts of its own outside the editor element, such as a layer beside the fence:

```ts
editor.use((part) => {
    part.widgets.show(['counter']);
    for (const { kind, key } of part.document.widgets.fences()) {
        const host = document.createElement('bonsai-widget');
        host.setAttribute('kind', kind);
        host.setAttribute('key', key);
        layer.append(host);
        part.widgets.mount(host);
    }
});
```

- **In your own view**, `view.widgets.mount(host)` does the same for any host with a fence's `kind` and `key`: an outline, a toolbar, a side panel. The mount follows the fence through edits and is disposed with the part or the view; it throws when the view doesn't show the kind or no fence has the key.

Pages can also register custom elements and let documents use their tags in raw HTML, such as `<bonsai-chart src="sales.csv"></bonsai-chart>`: the code comes from the page, the data from the document. An HTML block ends at a blank line, so keep the tag's content free of blank lines. Give such an element an `id` to keep it, and its state, when content before it changes, and render into a shadow root: the preview patches the light DOM, so children the element adds there are removed on the next render. The example's sanitizing keeps custom elements and their attributes but removes handlers.

---

## Custom views

A view shows a document in an element: the editor, the preview, or one of your own, such as an outline or a presenter view. `createViewHost` from `@bonsai/view` builds what every view has, the editor and the preview included: `element`, the `document` scoped like the view, `use`, `scope`, `on('destroy')`, `destroy()`, an owner behind every registration and errors reported with it. You add what your view shows:

```ts
import type { BonsaiDocument, View } from '@bonsai/core';
import { createViewHost } from '@bonsai/view';

export function createWordCount(element: HTMLElement, document: BonsaiDocument): View {
    const render = (): void => {
        element.textContent = `${document.text.split(/\s+/).filter(Boolean).length} words`;
    };
    const host = createViewHost<View>(element, document, {
        members: () => ({
            reveal: () => {},
            visibleRange: () => ({ from: 0, to: document.text.length }),
            scrollAnchors: () => [],
        }),
    });
    host.add(document.on('change', render));
    render();
    return host.view;
}
```

- **`members(owner)`** returns the view's own members, a new object per call: the host calls it for the view and for each of its scopes. Besides what `View` requires (`reveal`, `visibleRange`, `scrollAnchors`), add your own; getters stay getters.
- **`owner`** is a `ViewOwner`: a member registering something returns `owner.add(dispose)`, so it goes with the scope, the part or the view that registered it; a member calling code of an owner later wraps it in `owner.guard(handler, fallback)`, so a throw is reported as that owner's `error` and the view carries on.
- **Events**: `members(owner).on(event, handler)` handles the view's own events, the host handles `'destroy'`.
- **`parts`** run in order once the view exists, then the view attaches to `document.views`.
- **`host.add(cleanup)`** collects the view's own teardown (listeners, timers, DOM it added), run at `destroy()` after the parts and scopes are disposed; the view then detaches from the document.
- **No layout to report**: `visibleRange()` returns the whole text and `scrollAnchors()` returns `[]`; scroll sync then has nothing to follow.
- **Widgets**: `widgets: ['chart']` or `'*'` sets the kinds the view shows by default, `widgetsChanged()` is called when the shown kinds change; the view mounts a `<bonsai-widget kind key>` host per fence with `view.widgets.mount(host)` (see [Widgets](#widgets)).
- **Slots**: `slots: { start, end }` offers elements of the view to fence-free items, by name in this order (see [View items](#view-items)).

### View items

Not everything a view shows comes from the document. A toolbar button, a navigation entry or a question an agent asks has no fence, and its state isn't content. A view offers **slots** for such items, and parts and agents add them through `view.items` on any view:

```ts
const dispose = toolbar.items.add({
    slot: 'main',
    order: 10,
    styles: 'button { font: inherit; }',
    mount(root, { document }) {
        const button = root.appendChild(window.document.createElement('button'));
        button.textContent = 'Bold';
        button.addEventListener('click', () => document.commands.run('format.bold'));
        return { dispose: () => {} };
    },
});
```

- **`items.slots()`** lists the slots the view offers; the editor and the preview offer none. `items.add` throws for a slot the view doesn't offer.
- **`mount(root, context)`** fills `root`, a fresh element in a `<bonsai-item>` host the view places in the slot: after the items of the same or a lower `order` (default 0), before those of a higher one. The item's markup is in the light DOM like a widget's, `styles` scoped to its host in the layer `bonsai.widget`. `context` holds `document`, scoped to the owner that added the item, and `id(name)`, element ids unique to the item.
- **Actions are commands**: an item that does something runs a command, so agents and key bindings reach the same capability.
- **Lifetime**: the `Dispose` of `add` removes the item; so does disposing the scope or part that added it, and destroying the view. An agent's question added through `view.scope('agent')` goes away with the agent. A `mount` that throws is reported as `error` with the owner, and the item shows nothing.

[outline.ts](../examples/outline/outline.md) is a complete view: the document's headings as links, a click reveals the heading in the other views through `document.views`. [toolbar.ts](../examples/toolbar/toolbar.md) offers a slot for items that run commands.

---

## Rules that surprise

- **No default key bindings.** A bare editor only does undo and redo.
- **The editor shows source, not formatted output.** Links don't navigate and raw HTML is displayed as source text. Only safe attributes are copied onto allowlisted inline tags.
- **No hard line breaks.** Trailing spaces and a trailing `\` stay literal. Use ⇧↩ (`softBreak`) to insert an explicit `<br>`. A line ending inside a paragraph renders as a space, as in CommonMark; for line breaks as in GitHub comments, add a `soft-break` render hook returning `<br>`, as bonsai.md does.
- **Markdown inside HTML blocks needs blank lines around it**, for example inside `<details>`.
- **Entities are left as written.** The renderers emit `&amp;` and similar unchanged, and the browser decodes them.
- **Font metrics.** The editor measures the theme fonts and sets `--mono-ch-px`, `--space-px` and `--serif-ch-px` on its element for list hanging indents. Set the `--bonsai-font-*` properties before calling `createEditor`.
- **The document is the only source.** Views hold no text and no syntax of their own: change the text with `doc.edit`, the syntax with `doc.syntax.register`, and every attached view follows.
- **Command ids are unique per document, or per view.** `commands.register` throws for a taken id unless every registration of it names a different `view`; the built-in editor parts register per view, so two editors on one document both install them, and a command runs in the editor focused last.
- **View parts need their syntax.** `api.nodes.attributes` and `api.renderHooks` throw for keys the document's syntax can't produce, so add the syntax first.
- **A hidden preview doesn't render.** While its element is in the page but not visible, text changes don't render it; call `update()` when you show it.
- **The preview inserts raw HTML as written.** Event handlers, frames, forms, `<style>` and `javascript:` links from a document reach the page; install a sanitizing transform for untrusted documents (see [5.5](#55-raw-html-and-sanitizing)).
- **`destroy()` doesn't remove content.** It fires `'destroy'`, disposes the installed parts, the view's scopes and everything registered through the view and its `document`, detaches the view from the document, removes listeners and the root class. Registrations made on the document directly stay. Clearing the element is up to you.
- **A part returns nothing.** Its registrations through the host it receives are removed with it; anything else goes through `host.add`. A part returning a function throws.
- **Errors in your hooks don't break bonsai.** Handlers, hooks, transforms, rules and widgets that throw are reported with `doc.on('error')` (the console when nobody listens), and bonsai carries on. `commands.run` throws to its caller.

## Further reading
- [architecture.md](architecture.md): the concepts, wiring, information flow and lifecycle, from the top down
- [api.md](api.md): overview of the core, view, editor and preview API
- [markdown.md](markdown.md): syntax and AST details
- [url-api.md](url-api.md): bonsai.md's URL hash, query parameters and session
- [security.md](security.md): how the views render user content, the sanitizing part, how bonsai.md loads documents and extensions
- [proofread.ts](../examples/proofread.md): an agent-style part built only on the public API
- references: `@user`, `#123` and commit hashes as [syntax](../examples/references/syntax.md), [editor](../examples/references/editor.md) and [preview](../examples/references/preview.md) parts
- [sanitize.ts](../examples/security/sanitize.md): a preview transform cleaning untrusted documents
- [/llms.txt](/llms.txt): every doc and skill bonsai.md serves

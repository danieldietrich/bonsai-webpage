---
description: Full reference for embedding the packages in a page: setup, theme, CSS contract, document, resources, errors, domain events, read-only and composed documents, editor, preview, parts, syntax, widgets, custom views, the root and extensions.
---
# Embedding Bonsai

Bonsai is five small packages that can be used on their own or together:

| package | what it gives you | depends on |
|---|---|---|
| `@bonsai/core` | `createDocument`: the kernel, the model holding markdown text, syntax, AST and undo history, without DOM; CommonMark + GFM parser, syntax and bundles; resources, shorthand URLs, structured errors | |
| `@bonsai/view` | `createViewHost`: what every view is built on, for views of your own; `formatBinding`: key bindings as they read on the keyboard | `@bonsai/core` |
| `@bonsai/extension` | `createRoot`: a document and the views you give it as one root on one element, commands as tools, page keys, scoped styles, extensions; `applyExtensions` | `@bonsai/core`, `@bonsai/view` |
| `@bonsai/editor` | `createEditor`: a markdown editor on a `contenteditable` element that shows styled source | `@bonsai/core`, `@bonsai/view` |
| `@bonsai/preview` | `createPreview`: markdown rendered as read-only HTML through a render tree | `@bonsai/core`, `@bonsai/view` |

Core, view and extension are the framework; editor and preview are the concrete views. Editor and preview are views of a document. They don't depend on each other: both are created on the same document, which holds the text and the syntax, and each follows its changes (see [Quick start](#quick-start)). An app that only embeds the editor never loads preview code. Agents and apps change the document directly, and every view follows. A root makes the document and the views you created one thing that extensions and agents talk to (see [@bonsai/extension](#bonsaiextension)); an embedder without extensions holds its instances directly.

## Contents
1. [Setup](#setup)
2. [Quick start](#quick-start)
3. [@bonsai/core](#bonsaicore)
4. [@bonsai/editor](#bonsaieditor)
5. [@bonsai/preview](#bonsaipreview)
6. [Features across packages](#features-across-packages)
7. [Widgets](#widgets)
8. [Custom views](#custom-views)
9. [@bonsai/extension](#bonsaiextension)
10. [Rules that surprise](#rules-that-surprise)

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

A host that highlights code also defines a color per token, `--bonsai-color-code-keyword`, `-string`, `-number`, `-title`, `-type` and `-comment`, as bonsai.md does (see [9.5](#95-grammars-for-fenced-code)).

The packages don't style page layout (width, padding, scrolling); that is up to your page.

### CSS contract

Page styles, themes and extensions may rely on these, and they change only with a breaking release:
- the `--bonsai-color-*` and `--bonsai-font-*` properties above, `--bonsai-color-code-*` among them, set on any ancestor of a view;
- `.bonsai-editor` and `.bonsai-preview`, the classes `createEditor` and `createPreview` add to your element;
- `bonsai-widget[kind]`, the host of a widget in any view, and the widget's elements in its light DOM;
- the cascade layers `bonsai.view`, `bonsai.widget` and `bonsai.document`, in this order;
- `data-source-line` on the preview's block elements;
- `::highlight(<name>)` for the editor's decorations (`api.decorations.set(name, ranges)`).

Everything else is private and changes without notice: class names inside the views (`.md-*`, `.html-inline-*`, `.math-*`), the elements the renderers emit. A root (`@bonsai/extension`) adds the `extensions` attribute of its element (`loading`, `failed`, `active`; absent without extensions); it adds no class and lays out nothing. bonsai.md adds its own layout to the contract: `.bonsai-root` and its `mode` attribute (`editor`, `split`, `preview`), its children `.paper` (the editor) and `.preview`, their `::after` spacer that lets a pane scroll past the end of its text (half the pane's height, none in print; set its `height` to scroll further or less), and the slug ids of the preview's headings.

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

// One document: text, syntax, AST and undo history. Both views follow it.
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

Core is the kernel: a **document**, the model holding markdown text, its syntax, the parsed AST and undo history, without DOM. Views (the editor, the preview, your own) follow it; agents and apps edit it directly. It knows no view: commands and widgets are registered on the views, and nothing lists a document's views.

Public API is what `@bonsai/core`, `@bonsai/view`, `@bonsai/extension`, `@bonsai/editor` and `@bonsai/preview` export. `@bonsai/core/internal` and `@bonsai/view/internal` hold helpers shared by bonsai's own packages; they are not public API and change without notice.

### 3.1 `createDocument(options)`

```ts
interface DocumentOptions {
    text?: string;               // markdown, line endings normalized; default ''
    syntax?: readonly Syntax[];  // syntax in order; default gfmSyntax
    location?: string;           // the absolute URL the text was loaded from (see 3.9)
    resources?: Resources;       // where the document gets what it refers to; default platformResources (see 3.9)
    events?: EventFilter;        // which domain events `observe` delivers; default all of them (see 3.11)
}
```

It returns a `BonsaiDocument`:

| member | purpose |
|---|---|
| `text` | current markdown |
| `ast` | the parsed text (`MarkdownDocument`), cached per text version |
| `location` | the absolute URL the text was loaded from, `undefined` for text written here (see [3.9](#39-location-and-resources)) |
| `resources` | where the document gets what it refers to (see [3.9](#39-location-and-resources)) |
| `load(content)` | replace the text and the location with other content (see [3.9](#39-location-and-resources)) |
| `syntax` | `list()`, `register(syntax)`, `parse(source)` (see [3.5](#35-syntax-and-parsing)) |
| `positionAt(offset)` | leaf block, owned line and innermost list item at an offset (see [3.7](#37-queries)) |
| `isVerbatim(offset)` | whether markdown is not interpreted at an offset: code, math, front matter, strictly inside code spans and nodes the syntax declares verbatim |
| `edit(changes, options?)` | the only way to change the text (see [3.2](#32-edits-and-undo)) |
| `history` | `undo()`, `redo()`, `clear()` |
| `refuse(check)` | refuse edits, undos, redos and loads before they apply (see [3.2](#32-edits-and-undo)) |
| `track(range, options?)` | follow a range through every edit (see [3.2](#32-edits-and-undo)) |
| `on(event, handler)` | `'change'`, `'syntax'`, `'error'` |
| `observe(handler, filter?)` | hear every domain event of the document, its views and its root (see [3.11](#311-domain-events)) |
| `publish(type, detail?)` | publish a domain event of your own to the observers (see [3.11](#311-domain-events)) |
| `use(part)` | install a document part (see [3.4](#34-parts-scopes-and-errors)) |
| `scope(owner)` | the document for one owner: its registrations and edits (see [3.4](#34-parts-scopes-and-errors)) |

The events:

```ts
doc.on('change', ({ text, changes, author, owner, kind, selection }) => {}); // every text or placed-selection change, also undo, redo and load
doc.on('syntax', () => {});  // the syntax changed: the AST is parsed with it, views render again
doc.on('error', ({ owner, error }) => {}); // code an owner registered threw later; bonsai carried on; error is a BonsaiError (see 3.10)
```

A `View` (exported type) is what a view's factory returns: `name` (given when it is created: the `source` of its domain events, its key and target in a root), `element`, `document`, an optional `selection.get()`, `reveal(offset)` (scroll the part showing `offset` to the middle of the view), `visibleRange()` (the text on screen, by the blocks in view), `scrollAnchors()` (source offsets and their pixel position in the element's scroll content, in document order), `commands` (see [3.3](#33-commands)), `widgets` (see [Widgets](#widgets)), `items` (see [View items](#view-items)), `use(part)`, `scope(owner)`, `on('destroy', handler)` and `destroy()`. A view follows its document through the document's events; the document lists no views. Code that moves between views, such as scroll sync, is given the views and works on them without knowing their kind; a root holds its views (see [@bonsai/extension](#bonsaiextension)).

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

Change events say who made the change and what kind it was. `owner` is whose code made it: `'user'` for edits through the document itself, the owner for edits through a scope (`doc.scope('agent').edit(…)`, see [3.4](#34-parts-scopes-and-errors)). `author` is who it was made for: the owner, unless the edit names another with `edit(changes, { author })`, as a sync adapter does for a remote user. `kind` is `'edit'`, `'undo'`, `'redo'` or `'load'` (`ChangeKind`). Edit through a scope for everything the user didn't type or trigger.

An edit made inside a `change` handler changes the text at once; its event reaches the handlers after the current one, so every handler sees the changes in order.

`doc.refuse(check)` keeps text from being changed. The check gets every edit, undo, redo and load before it applies, as `{ changes, author, owner, kind }`, and returns a reason to refuse it. The refused call throws an error with the code `edit-refused`, the reason and the `owner` that refused, and the text stays as it was:

```ts
const unlock = doc.refuse(({ changes }) => changes.some(change => change.from < headerEnd) ? 'the header is generated' : undefined);
```

**A read-only document** is a check that returns a reason for everything. Let one owner through, and the document is that owner's alone:

```ts
const unlock = doc.scope('read-only').refuse(edit => edit.owner === 'sync' ? undefined : 'the document is read-only');

doc.scope('sync').edit({ from: 0, to: 0, insert: '# Title\n\n' }); // passes
doc.edit({ from: 0, to: 0, insert: 'x' });                          // throws edit-refused, error.owner 'read-only'
doc.load({ text: doc.text, location: 'https://example.com/b.md' }); // throws too: text and location stay
```

- A load asks the checks always, also when it changes only the location: the pending edit then has `kind: 'load'` and no `changes`. A check that looks only at `changes` lets such a load pass; one that protects the document as a whole returns its reason for `kind === 'load'` too.
- The check sees `owner`, whose code edits, and `author`, who the edit is made for, and can decide by either.
- Every refusal is also a domain event, `document.refused`, naming who tried, who refused and why (see [3.11](#311-domain-events)).
- A read-only document still reads, tracks ranges and takes an edit that only places a selection: the checks are asked about changes of text and location.
- In an editor, what the user types into a read-only document is refused like any edit: the editor keeps showing the document's text and takes back what the browser already typed. It reports no error; the refusal is the `document.refused` event. An edit made by code, a part or a command, still throws `edit-refused`.
- A check that throws refuses the edit: the throw is reported as its owner's `error` (`owner-code-threw`), `document.refused` says `reason: 'its check threw'`, and the call throws `edit-refused` with the thrown value in `cause`.
- `unlock()` makes the document editable again; a check registered through a scope goes with the scope.

An edit outside the text (`range-invalid`), unsorted or overlapping (`changes-unsorted`) throws. An edit that changes nothing and places no selection is ignored. Undo restores the text with the selection of the view the edit was made through: the edit goes through that view's `document` (`view.document.edit(…)`), as every part of a view does. Redo restores the selection the undoing view had. An edit through a document that is no view's (`doc.edit` on the plain document) records no selection: views keep theirs, mapped through the change. `history.clear()` drops the undo and redo steps.

An edit trims each change to the text it really replaces, so a writer that rewrites a paragraph with nearly the same text reports only what differs.

To keep a place in the text valid while others edit, let the document track it:

```ts
const sentence = doc.track({ from: 120, to: 164 });
const better = await rephrase(doc.text.slice(120, 164)); // the user keeps typing meanwhile
if (sentence.range) doc.edit({ ...sentence.range, insert: better });
sentence.dispose();
```

A tracked range is current inside the edit, before any `change` handler runs. Edits inside it keep it, and text inserted exactly at its edges stays outside unless you pass `{ grow: true }`. Once all its text was deleted, `range` is `undefined` for good: undo brings the text back, not the range. An empty range is a position that never goes; text inserted at it lands behind it.

A mark on text that means nothing once the text changed, such as a spelling mark, passes `{ dropOnEdit: true }`: an edit touching the text of the range drops it instead of the range following the edit. Text inserted at its edges stays outside and keeps it. The editor's decorations are tracked this way.

```ts
const mark = doc.track({ from: 12, to: 15 }, { dropOnEdit: true });
doc.on('change', () => { if (!mark.range) { /* the marked text was edited */ } });
```

`track` is the one way to keep a place through edits. To map a single offset yourself, for example against the changes of one event, use `mapOffset`:

```ts
import { mapOffset, diffText } from '@bonsai/core';

let bookmark = 42;
doc.on('change', ({ changes }) => { bookmark = mapOffset(bookmark, changes); });
```

`mapOffset(offset, changes, { bias, deleted })` takes two choices. `bias` is the side the offset sticks to when text is inserted exactly at it: `'before'` (the default) stays before the insertion, `'after'` moves behind it. `deleted` says what happens when the character it sticks to is replaced: `'collapse'` (the default) moves it to the end of the replacement, `'drop'` returns `undefined`.

`diffText(before, after)` returns the single `TextChange` turning one text into another, for writers that produce a whole new text: `doc.edit(diffText(doc.text, newText))`.

### 3.3 Commands

A command is a capability users trigger by key and agents call by id. It is registered on its target, the view or root it acts on: every view has `commands` (`Commands`: `register`, `run`, `list`), and so has a root. Whoever runs a command names the target by where it calls:

```ts
const dispose = editor.commands.register({
    id: 'note.append',
    description: 'Appends a line to the end of the document.',
    args: { type: 'object', properties: { line: { type: 'string' } }, required: ['line'] },
    run: ({ line }) => {
        const { text } = editor.document;
        editor.document.edit({ from: text.length, to: text.length, insert: `\n${String(line)}` });
    },
});

editor.commands.run('note.append', { line: 'Done.' });
editor.commands.list(); // [{ id, description, args? }, …] without run: a tool manifest for agents
```

- **Every action a user can trigger is a command.** A key, a button and an agent run the same one, and each run is a domain event: `command.ran` with the id, the arguments and the result, `command.failed` with the error when it threw (see [3.11](#311-domain-events)). An action needs no event of its own.
- Ids are dotted camelCase words (`format.bold`, `softBreak`), unique per target. `register` throws for a malformed id (`command-id-invalid`) and for a taken one (`command-registered`). Two editors on one document each have their own commands, and a command runs in the editor it is called on.
- `run` of an id the target lacks throws `command-unknown`, its fixes naming the target's commands.
- `args` is a JSON schema of the arguments object. `run` checks `required` and the primitive `type` of each property, throws `argument-missing` with the schema or `argument-invalid` with the expected type, and returns the command's result.
- The editor has `undo` and `redo` built in. Its built-in parts add `format.bold`, `format.italic`, `code.wrap`, `math.wrap`, `fence.close`, `indent`, `outdent` and `softBreak` (see [4.3](#43-built-in-parts)).
- The editor binds keys to its commands with `keys.bind` (see [4.2](#42-editorapi)).
- A root lists the commands of all its views with `root.manifest()` and runs one with `root.run(target, id, args)` (see [@bonsai/extension](#bonsaiextension)).

### 3.4 Parts, scopes and errors

Everything is registered at run time and returns a `Dispose` that removes it again; calling it twice does nothing. That holds for `doc.on`, `doc.use`, `doc.refuse`, `doc.track` (its `dispose`) and `doc.syntax.register`, and in the views for `use`, `on`, `commands.register`, `widgets.register`, `items.add`, `keys.bind`, `nodes.attributes`, `nodes.code`, `renderHooks` and `transform`. Views render again when a registration changes their output.

A **scope** is the document, a view or a root for one owner (an agent, a plugin): same members, plus `owner`, `add` and `dispose`. Everything registered through it belongs to the owner, and edits through it carry the owner:

```ts
const agent = editor.scope('agent:outline');
agent.commands.register({ id: 'outline.refresh', description: 'Rebuilds the outline.', run: refreshOutline });
agent.document.on('change', ({ owner }) => { if (owner !== agent.owner) scheduleRefresh(); });
agent.document.edit({ from: 0, to: 0, insert: '[TOC]\n\n' }); // owner 'agent:outline'
agent.add(() => clearTimeout(refreshTimer));                  // a cleanup outside bonsai

agent.dispose(); // removes every registration of the scope, newest first
```

- `add(dispose)` collects a cleanup of something outside bonsai (timer, worker, page listener) and returns a `Dispose` that also removes it from the scope.
- `dispose()` removes the scope's registrations and nested scopes, newest first. Edits stay in the text and the undo history. What is registered through the scope afterwards is removed at once: code still running for the owner, past an `await`, leaves nothing behind.
- `scope(owner)` on a scope starts a nested scope with a new owner, removed with its parent.
- A view's scope (`editor.scope(owner)`) also scopes its `document`: registrations through either belong to the owner. `doc.scope(owner)` scopes the document alone, for an agent that only reads and edits the text.

A **part** is a function installed with `use(part)` into a document, a view or a root: `(host) => void | Promise<void>`, where `host` is the document, view or root scoped to the part (`Part<Host>`). `use` keeps the owner of the host it is called on: a part installed by an agent edits as the agent, one installed on the document itself edits as `'user'`. Its `Dispose` removes everything registered through `host`, also after an `await`, and what the part registers after its `Dispose` is removed at once; anything else the part sets up goes through `host.add`. A part returning a function throws (`part-returned-function`): cleanups go through `host.add`.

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

**Destroyed and disposed.** A destroyed view or root throws on use; a disposed scope stays silent.

- After `view.destroy()`, every call on the view, on its members (`commands`, `widgets`, `items`, `selection`, …) and on its scopes throws `view-destroyed`. After `root.destroy()`, every call on the root and its scopes throws `root-destroyed`. Both are not recoverable: let go of the view or root.
- Still working then: `destroy()` (it does nothing the second time), a scope's `add` and `dispose`, properties that are read (`element`, a scope's `owner`), `view.document` and `root.document`, `root.views` and `root.element`.
- A document outlives its views and its root: create a new view or root on it. The `document` of a destroyed view or root still reads and edits; what is registered through it is removed at once, since it is scoped like the view or root. Hold the document you created to go on listening.
- A disposed scope whose view or root lives on doesn't throw: what is registered through it is removed at once, and its other calls work. Code of a removed owner still running past an `await` is told nothing and leaves nothing behind.

**Errors.** What throws while `use` runs a part throws to the caller, after the part's registrations are removed. Code bonsai calls later — event handlers, key handlers, render hooks, transforms, node attributes, code highlighting, syntax rules, widgets, a part's rejected promise — is isolated: the error goes to `doc.on('error', ({ owner, error }) => …)` with the owner of the scope that registered it, as a `BonsaiError` (see [3.10](#310-errors)); the other handlers keep running, a throwing hook keeps the default rendering, a throwing syntax rule matches nothing, a throwing widget shows nothing. Without an `error` handler bonsai logs it to the console. Commands are not isolated: `commands.run` throws to its caller.

### 3.5 Syntax and parsing

- The parser handles CommonMark + GFM tables, task lists and strikethrough, plus bonsai's block syntax: `$$…$$` math blocks, front matter (its YAML parsed into nodes, see [3.6](#36-the-ast)), and allowlisted inline HTML spans.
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

**Front matter** is the `front-matter` leaf, always the first block. Its YAML is parsed into the AST: `yaml` is a `YamlNode`, and every node, and every key of a mapping, has a `range` into the document text, so code can locate a key and edit its value in place.

| node | members |
|---|---|
| `scalar` | `value` (`string`, `number`, `boolean` or `null`, by YAML 1.2's core schema), `range`: the value as written, with its quotes |
| `sequence` | `items`: nodes, `range` |
| `mapping` | `entries` in source order, each `{ key, keyRange, value, range }`: `keyRange` the key as written without its `:`, `range` from the key to the end of the value |

Malformed YAML gives no `yaml` but a `problem`: `{ message, range }`, the range the line the problem is on. `yamlValue(node)` returns a node's plain value, a mapping as an object and a sequence as an array. Core knows YAML, not what a key means: `bonsai: extensions:` is read by `@bonsai/extension`.

```ts
import { createDocument, yamlValue } from '@bonsai/core';

const doc = createDocument({ text: '---\ntitle: Notes\ntags: [a, b]\n---\n# Notes' });
const [first] = doc.ast.children;
if (first?.type === 'front-matter' && first.yaml?.type === 'mapping') {
    const title = first.yaml.entries.find(entry => entry.key === 'title');
    if (title) {
        const { start, end } = title.value.range;
        doc.edit({ from: start, to: end, insert: 'Daily notes' }); // only the value changes
    }
    yamlValue(first.yaml); // { title: 'Notes', tags: ['a', 'b'] }
} else if (first?.type === 'front-matter' && first.problem) {
    const { message, range } = first.problem; // what is malformed, and the line it is on
    console.warn(message, doc.text.slice(range.start, range.end));
}
```

The AST types are exported from `@bonsai/core`; [markdown.md](markdown.md#ast) describes ranges, line ownership and markup, and the YAML subset.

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

### 3.9 Location and resources

A document refers to things outside its text: the modules of its extensions, stylesheets, the targets of relative links. It knows where it came from and how to fetch.

**`doc.location`** is the absolute URL the text was loaded from, `undefined` for text written here. It is the one base of the document's relative URLs: its extensions' `src`, its stylesheets' `href`, and whatever a part resolves (`preview.document.location`). Without a location they resolve against the page.

**`doc.load({ text, location? })`** replaces the text and the location with other content in one step, so the two can't get out of step. It is one change of kind `'load'` made by the scope's owner; views render the new text, the undo history starts again, and a root reads the extensions the loaded content declares at once. It throws when a check of `refuse` refuses it: text and location stay. The checks are asked also when only the location changes (see [3.2](#32-edits-and-undo)). Leaving `location` out drops it: `doc.load({ text: '' })` clears a document.

**`doc.resources`** is a `Resources`, where the document gets what it refers to. Everything following the document uses the same one: a root's extension loader, `styles.register({ href })`, the preview's `documentStyles`, a headless `applyExtensions(doc)`.

```ts
interface Resources {
    fetchText(url: string, options?: { signal?: AbortSignal; timeoutMs?: number; maxBytes?: number }): Promise<{ text: string; url: string }>;
    importModule(url: string): Promise<unknown>; // an import() cannot be aborted
    importCode(code: string): Promise<unknown>;  // code as a module, without relative imports
}
```

- `fetchText` resolves to `{ text, url }`, not a string: `url` is where the text came from after redirects, what its relative URLs resolve against. It rejects when the response is not ok (`fetch-failed`) or larger than `maxBytes` (`fetch-too-large`).
- `timeoutMs` limits the whole fetch, headers and body, in milliseconds; there is no limit without it. When it runs out, `fetchText` rejects with `fetch-timeout`, a recoverable `BonsaiError`: load it again, or raise `timeoutMs`. The resources own the timer, so a headless agent gets the same timeout as a page. An abort through `signal` is the caller's own and rejects with what the platform throws for it, not with an error of bonsai.
- Resources of your own implement `timeoutMs` themselves, like `maxBytes` and `signal`: pass the options on to `platformResources.fetchText`, as below, or reject with `bonsaiError({ code: 'fetch-timeout', … })` from your own timer.
- What is requested through `doc.resources` is observable: the document wraps the resources it is given, yours too, and publishes `resource.requested`, `resource.loaded` and `resource.failed` with the URL (see [3.11](#311-domain-events)).
- URLs passed in are absolute, shorthands already expanded. `resolveUrl(url, base?)` from `@bonsai/core` does both and returns a `URL`: it expands a shorthand (`gist:…`, `jsdelivr:…`, see [url-api.md](url-api.md#shorthand-urls)), resolves a relative URL against `base`, and throws `url-unresolved` for a relative URL without one, `shorthand-malformed` for a malformed shorthand. `expandShorthand(url)` only expands.
- The default is `platformResources`: the platform's `fetch` and `import()`, without side effects. Pass your own to cache, restrict or fake; a test fakes loading in this one place:

```ts
import { createDocument, platformResources, type Resources } from '@bonsai/core';

const allowed = (url: string): boolean => new URL(url).origin === 'https://example.com';
const resources: Resources = {
    fetchText: (url, options) => allowed(url) ? platformResources.fetchText(url, options) : Promise.reject(new Error(`${url} is not allowed`)),
    importModule: url => allowed(url) ? platformResources.importModule(url) : Promise.reject(new Error(`${url} is not allowed`)),
    importCode: () => Promise.reject(new Error('inline extensions are not allowed')),
};
const doc = createDocument({ text, resources });
```

**Loading content headless.** An agent or a server without a view loads a document in three steps: resolve the URL, fetch the text, create the document with its location. Applying the extensions it declares is the explicit fourth (see [9.4](#94-extensions-without-a-root)).

```ts
import { createDocument, platformResources, resolveUrl } from '@bonsai/core';
import { applyExtensions } from '@bonsai/extension';

const url = resolveUrl('gist:0123456789abcdef/notes.md').href;
const fetched = await platformResources.fetchText(url, { timeoutMs: 10_000, maxBytes: 1_048_576 });
const doc = createDocument({ text: fetched.text, location: fetched.url });
const extensions = applyExtensions(doc);
```

Other content into a document that exists goes through the document's own resources and `load`:

```ts
const fetched = await doc.resources.fetchText(resolveUrl('other.md', doc.location).href);
doc.load({ text: fetched.text, location: fetched.url });
```

### 3.10 Errors

Every error bonsai throws or reports is a `BonsaiError`: an `Error` whose `name` is `'BonsaiError'`, written for an agent to act on.

| field | meaning |
|---|---|
| `code` | a stable kebab-case name of the failure, the same whatever the message says: `edit-refused`, `command-unknown` |
| `reason` | what happened, starting with where: `commands.run: the editor has no command 'format.bild'` |
| `fixes` | what to do, each a complete instruction; any one of them is enough. Empty when not recoverable and nothing helps |
| `recoverable` | whether one of `fixes` makes the same intent succeed |
| `owner` | whose code failed, when bonsai called code of an owner: `'extension:<src>'`, `'user'` |
| `cause` | what was thrown underneath |

- **Recoverable** means: do one of `fixes`, and what you wanted succeeds. Not recoverable are the use of something that is gone (a widget instance whose fence left the text, a destroyed view or root: `view-destroyed`, `root-destroyed`), a broken invariant of bonsai and a missing platform feature.
- **`message`** is put together from the fields, `<reason>.`, then ` Not recoverable.` when it is not, then ` Fix: <fix> Or: <fix>`. Read the fields; branch on `code`, never on the wording.
- **`isBonsaiError(value)`** tells an error of bonsai from anything else, also across copies of the module.
- **The `error` event always carries one.** What an owner's code threw is wrapped: `code: 'owner-code-threw'`, the thrown value in `cause`. A `BonsaiError` passes through with `owner` set.

```ts
import { isBonsaiError } from '@bonsai/core';

doc.on('error', ({ owner, error }) => {
    console.warn(owner, error.code, error.reason, error.fixes, error.cause);
});

try {
    doc.edit({ from: 0, to: 0, insert: '# Title\n\n' });
} catch (error) {
    if (!isBonsaiError(error)) throw error;
    if (error.code === 'edit-refused') { /* that text is protected: edit elsewhere */ }
    else if (error.recoverable) { /* follow one of error.fixes, try again */ }
    else throw error;
}
```

`bonsaiError({ code, reason, fixes?, recoverable?, owner?, cause? })` builds one for your own parts and views, `recoverable` true by default.

### 3.11 Domain events

`doc.observe(handler)` hears every domain event of the document and of what is built on it, its views and its root, one at a time as it happens. A domain event is something that happened at application level and may have had side effects, so each one can be a trigger for an agent. It returns a `Dispose`; through a scope, the observer goes with the scope.

```ts
interface DomainEvent {
    type: string;    // dotted lowercase, the area first: 'document.change', 'command.ran'
    source: string;  // where it happened: 'document', 'root', or the name of the view
    owner?: string;  // whose code caused it, where that is known
    detail: Readonly<Record<string, unknown>>; // what happened, by type
}
```

An agent observes and reacts:

```ts
const agent = doc.scope('agent:reviewer');
agent.observe((event) => {
    if (event.owner === agent.owner) return; // what the agent did itself
    switch (event.type) {
        case 'document.change':
            if (event.detail.kind !== 'load') review(agent);
            break;
        case 'command.ran':
            if (event.source === 'root' && event.detail.id === 'share') console.log('shared');
            break;
        case 'resource.failed':
            if (typeof event.detail.url === 'string') retry(event.detail.url);
            break;
    }
});
```

The types bonsai publishes:

| type | source | owner | detail |
|---|---|---|---|
| `document.change` | `'document'` | whose code made the change | `{ kind, author, changes, location }` |
| `document.refused` | `'document'` | who tried | `{ kind, author, by, reason }`: `by` is the owner of the check that refused |
| `syntax.registered`, `syntax.removed` | `'document'` | who registered it | `{ name }` |
| `error` | `'document'` | whose code failed | `{ error }`, a `BonsaiError`: what the `error` event carries |
| `resource.requested`, `resource.loaded`, `resource.failed` | `'document'` | | `{ as, url?, error? }`: `as` is `'text'`, `'module'` or `'code'`; no `url` for code; `error` what the request rejected with |
| `command.registered`, `command.removed` | the target | | `{ id }` |
| `command.ran` | the target | | `{ id, args, result }` |
| `command.failed` | the target | | `{ id, args, error }` |
| `view.created`, `view.destroyed` | the view | | `{}` |
| `view.selection` | the view | | `{ from, to }`: the editor's selection changed |
| `widget.registered`, `widget.removed` | the view | who registered the kind | `{ kind }` |
| `widget.mounted` | the view | | `{ kind, range }`: the fence's range |
| `widget.disposed` | the view | | `{ kind }` |
| `widget.shared` | the view | | `{ kind, value }`: a fence's shared state was set |
| `item.added`, `item.removed` | the view | who added it | `{ slot }` |
| `grammar.registered`, `grammar.removed` | `'root'` | who registered it | `{ languages }`: its fence languages |
| `root.created` | `'root'` | | `{ views }`: the names of its views |
| `root.destroyed` | `'root'` | | `{}` |
| `extension.loading`, `extension.active`, `extension.failed`, `extension.removed` | `'root'`, or `'document'` for `applyExtensions` | `extension:<src>` or `extension:inline` | `{ from, src?, error? }`: `from` is `'page'` or `'document'` |

- **`source`** is `'document'`, `'root'`, or for a view and its commands the name it was created with, in a root or not, from `view.created` on: `'editor'` and `'preview'` by default, `'view'` for a view of your own without a `name`.
- **Not published**: rendering, DOM patching, key dispatch, DOM queries. A preview's `render` and an editor's `keydown` stay events of the view (`view.on`).
- **bonsai.md adds `mode.changed`**, source `'root'`, detail `{ mode }`, whenever its view mode changes. Its actions (share, clear, view mode, scroll sync) are commands and arrive as `command.ran`.
- **Changes arrive after the `change` handlers.** `document.change` is published once every `on('change')` handler saw the change; its detail carries the changes, not the text: read `doc.text`.
- **An observer that throws is logged** with `console.error`, not reported as `error`: it would hear its own failure. The other observers still hear the event.
- **Nothing is kept.** An event reaches the observers there are when it happens; there is no replay for one that comes later.

**The filter.** `createDocument({ events: { allow, deny } })` decides what can be observed at all, for every observer of the document. An entry is a type (`'view.selection'`) or an area (`'resource.*'`). A type passes when `allow` is absent or matches it, and `deny` doesn't match it.

```ts
const quiet = createDocument({ text, events: { deny: ['view.selection', 'resource.*'] } });
const narrow = createDocument({ text, events: { allow: ['document.*', 'command.ran'] } });
```

By default everything is observable, selection changes and the URLs of fetched resources included; see [security.md](security.md#what-the-event-stream-exposes) for what that exposes. The filter is fixed at creation.

An observer narrows what it hears itself with a filter of the same shape as second argument. The document's filter applies first: an observer's filter never widens it.

```ts
doc.observe(handler, { allow: ['document.*'], deny: ['document.refused'] });
```

**Events of your own.** `doc.publish(type, detail?)` publishes a domain event to the observers. A part, an extension and an embedder reach it through the document they hold: `api.document.publish` in a view part, `root.document.publish` in a root part or an extension's `activate`, `doc.publish` headless. That host is the event's `source`.

```ts
doc.scope('proofread').publish('proofread.done', { issues: 2 });
// { type: 'proofread.done', source: 'document', owner: 'proofread', detail: { issues: 2 } }
```

- **`type`** is dotted lowercase with an area of your own first (`proofread.done`); anything else throws `event-type-invalid`. The areas of bonsai's own events are reserved, `document`, `syntax`, `command`, `resource`, `view`, `widget`, `item`, `root`, `grammar` and `extension`: a type in one of them throws `event-type-reserved`.
- **`detail`** is plain data, `{}` by default.
- **`source`** is the host the document was reached through: the view's name through a view's document (`api.document`, `view.document`), `'root'` through the root's (`root.document`), `'document'` on a document reached directly (`createDocument()`, `doc.scope(…)`).
- **`owner`** is the owner of the scope it was published through: the part's or extension's name, `'user'` for the unscoped document.
- What a part does through commands, edits, widgets and items is in the stream already; publish what none of them says.

A view of your own publishes its events with `host.publish` (see [Custom views](#custom-views)).

### 3.12 A document composed of others

Documents, tracked ranges, `refuse` and edits on behalf of an author are enough to build a document that is a live projection of others, without any further primitive. The [compose example](../examples/compose/compose.md) does it headless: one document per day of an agent's memories, and a composed one showing the memories tagged `#decision` in date order.

```ts
import { createDocument } from '@bonsai/core';
import { blocksTagged, compose } from './compose/compose';

const monday = createDocument({ text: '# Monday\n\nUse tabs. #decision\n\nLunch was late.\n' });
const tuesday = createDocument({ text: '# Tuesday\n\nShip on Friday. #decision\n' });
const decisions = createDocument();

const stop = compose(decisions, {
    sources: [{ title: '2026-12-14', document: monday }, { title: '2026-12-15', document: tuesday }],
    select: blocksTagged('#decision'),
});
decisions.text; // '## 2026-12-14\n\nUse tabs. #decision\n\n## 2026-12-15\n\nShip on Friday. #decision\n\n'

const from = decisions.text.indexOf('Friday');
decisions.scope('agent:planner').edit({ from, to: from + 6, insert: 'Thursday' });
tuesday.text; // '# Tuesday\n\nShip on Thursday. #decision\n'
```

How it works, in the order of the code:

1. **It writes as an owner of its own.** `target.scope('compose')` and a scope of every source: its edits are told from everyone else's by `owner`, and `stop()` disposes the scopes with everything registered through them.
2. **It composes on every change of a source.** `select(document)` returns the ranges of a source to show, read from its AST; the composed text is a `## <title>` heading per source that has excerpts, the excerpts below it, written with `edit(diffText(old, new))` as one change.
3. **It follows each excerpt with a tracked range.** The document moves the range with every edit of the composed text, so the excerpt an edit belongs to is found again afterwards:

   ```ts
   composed: composed.track({ from: at, to: at + range.to - range.from }, { grow: true }),
   ```

   `grow` counts text typed at an edge of an excerpt as the excerpt's.
4. **It refuses what has no source.** Headings and the space between excerpts are generated, an edit there would be lost with the next change of a source:

   ```ts
   composed.refuse((edit) => {
       if (edit.owner === OWNER) return undefined;
       if (edit.kind === 'load') return 'the document is composed of others, load into one of them';
       return edit.changes.every(change => excerptAt(change.from, change.to))
           ? undefined
           : 'only the excerpts can be edited, headings and the space between excerpts are generated';
   });
   ```

5. **It carries an edit of an excerpt back to its source, for whoever made it.** After a change of the composed text by anyone else, every excerpt whose text differs from its source is written there, all changes of one source as one edit:

   ```ts
   for (const [source, sourceChanges] of edits) source.edit(sourceChanges, { author });
   ```

   The source's change event says `owner: 'compose'` and `author: 'agent:planner'`: whose code edited, and for whom. Then it composes again, so an excerpt that no longer is one (its tag was removed) leaves the composed text.

The composed document is a document like any other: an editor or a preview shows it, an agent reads and edits it, an undo in it is carried back to the source like any edit.

What it doesn't solve:

- **Undo doesn't span documents.** Each document has its own history. An undo in the composed document reaches the source as a new edit, and an undo in a source shows in the composed text as a new change.
- **An edit across two excerpts is refused**, and so is an edit in generated text. One `edit` may hold several changes, each inside an excerpt of its own, also of different sources.
- **Other content can't be loaded into it**: load into one of the sources.

---

## @bonsai/editor

The editor turns a `contenteditable` element into a markdown editor that shows **styled source**. The element's `textContent` is always exactly the markdown, so copying from it gives back what was typed. Every keystroke becomes a document edit first, and the DOM is updated from the document.

### 4.1 `createEditor(element, doc, options)`

```ts
interface EditorOptions {
    caret?: number;              // caret offset after the initial render, centered in view when > 0
    parts?: Part<EditorAPI>[];   // installed in order with use, before the first render
    name?: string;               // the view's name; default 'editor'
}
```

The text, its syntax and the undo history come from the document `doc`. It returns an `EditorAPI`, a `View` of `doc`. Parts receive it scoped to themselves (see [3.4](#34-parts-scopes-and-errors)).

### 4.2 `EditorAPI`

| member | purpose |
|---|---|
| `name` | the view's name: `'editor'`, or the `name` option |
| `element` | the editor element |
| `document` | the document the editor shows and edits, scoped like the editor |
| `selection` | `get()`, `set(range)` (no scrolling), `reveal()` (caret into view), `center()` (caret to the middle), `restore()` (the last selection made while the editor was editable); ranges are `{ from, to }` |
| `decorations` | `set(name, ranges)`, `get(name)`, `clear(name)`: named ranges styled with `::highlight(name)` (see [4.5](#45-programmatic-edits-and-decorations-agents-proofreaders)) |
| `nodes` | `attributes(name, (node) => attributes)`: attributes on the nodes of the syntax `name`; `code((code, language) => runs)`: spans with classes in fenced code (see [6.3](#63-editor-node-attributes)) |
| `commands` | `register`, `run`, `list`: the commands acting on this editor (see [3.3](#33-commands)) |
| `keys` | `bind(binding, commandId, args?)`: run the editor's command, with `args`, when the binding is pressed in the editor; the command checks `args` against its schema when the key runs it |
| `use(part)` | install a part at any time, returns its `Dispose` (see [4.4](#44-writing-a-part)) |
| `scope(owner)` | the editor for one owner, its `document` scoped with it (see [3.4](#34-parts-scopes-and-errors)) |
| `on(event, handler)` | `'keydown'`, `'input'`, `'selection'`, `'destroy'` |
| `widgets` | `register(widget)`, `list()`, `fences()`, `mount(host, fence)`: the fences stay text; a part mounts hosts outside the element (see [Widgets](#widgets)) |
| `reveal(offset)` | scroll the text at `offset` to the middle of the view; the selection stays |
| `visibleRange()` | the text on screen, by the blocks in view |
| `destroy()` | fire `'destroy'`, dispose the installed parts, scopes and registrations, stop following the document, remove listeners and the `.bonsai-editor` class |

`selection.get()` returns the selection while the user is in the editor, else the last one made there. When the editor element is resized, a caret that was in view is scrolled back into view. The events:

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

The options of `format` and `indentOutdent` are key bindings (see [3.8](#38-key-binding-strings)). Their commands are registered on the editor, so agents run them by id too: `editor.commands.run('format.bold')` toggles bold on that editor's selection. Two editors on one document each have their own.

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
        api.commands.register({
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

Decorations use the CSS Custom Highlight API and never touch the editor DOM. `get` returns the ranges sorted, where they are after the edits: each is a tracked range with `dropOnEdit` (see [3.2](#32-edits-and-undo)). Browsers without the API still keep and move the ranges, but don't show them. If an async check comes back after the text has changed, its offsets are stale: compare `api.document.text` with the text you checked before applying it. [proofread.ts](../examples/proofread.md) shows the complete pattern, including a command and its key.

### 4.6 Undo

Undo lives in the document (see [3.2](#32-edits-and-undo)). The editor maps ⌘Z / ⇧⌘Z (also with Ctrl) and the browser's undo and redo input to `doc.history`, only while the editor has focus: elsewhere in the page the keys leave the document alone, a button runs the editor's commands `undo` and `redo`. Edits of the same `undo` name in quick succession are undone together. `autoClose`, for example, records the typed character and the inserted closer as two steps with different names, so a single undo removes only the closer.

---

## @bonsai/preview

The preview renders a document as read-only HTML. It patches the DOM in place, so scroll position, open `<details>` and other node state survive updates. It works without the editor.

### 5.1 `createPreview(element, doc, options)`

```ts
interface PreviewOptions {
    parts?: Part<PreviewAPI>[]; // installed in order with use, before the first render
    delay?: number;             // ms after the last text change before rendering; default 0
    name?: string;              // the view's name; default 'preview'
}
```

It returns a `PreviewAPI`, a `View` of `doc`:

| member | purpose |
|---|---|
| `name` | the view's name: `'preview'`, or the `name` option |
| `element` | the preview element |
| `document` | the document the preview shows, scoped like the preview |
| `update()` | render now, also while hidden, also after state a hook or transform reads changed; leaves the DOM alone when the transformed HTML equals the last patch's |
| `renderHooks(factory)` | add render hooks (see [6.4](#64-preview-render-hooks)) |
| `transform(handler)` | change the parsed HTML of every render (see [5.5](#55-raw-html-and-sanitizing)) |
| `use(part)` | install a part at any time, returns its `Dispose` |
| `scope(owner)` | the preview for one owner, its `document` scoped with it (see [3.4](#34-parts-scopes-and-errors)) |
| `on(event, handler)` | `'render'` (after a render changed the DOM), `'destroy'` |
| `commands` | `register`, `run`, `list`: the commands acting on this preview (see [3.3](#33-commands)) |
| `widgets` | `register(widget)`, `list()`, `fences()`, `mount(host, fence)`: a host replaces each fence of a kind registered on the preview (see [Widgets](#widgets)) |
| `reveal(offset)` | scroll the element rendered from `offset`'s line to the middle of the view |
| `visibleRange()` | the source text of the elements on screen |
| `destroy()` | fire `'destroy'`, dispose the installed parts, scopes, registrations and widgets, stop following the document, remove listeners and the `.bonsai-preview` class |

```ts
import { createDocument } from '@bonsai/core';
import { createPreview } from '@bonsai/preview';

const doc = createDocument({ text: '# Hello' });
const preview = createPreview(element, doc);
```

The preview installs no parts by itself (see [Math, diagrams and code highlighting](#math-diagrams-and-code-highlighting)). It exports one to opt into, `documentStyles` (see [5.6](#56-document-styles)).

The preview follows its document: it renders on creation, after every text change (`delay` ms after the last one), and when the syntax, the widget kinds registered on it, its hooks or its transforms change. A preview that is in the page but not visible skips rendering; call `update()` when you show it. Transforms run on every render, and a render whose transformed HTML equals the last patch's leaves the DOM alone: changes a script in the page made to the preview stay until the document, the hooks or the transforms' result change. A hook or transform reading state outside the document, such as an answer arriving later, calls `update()` when that state changes.

Copying from the preview puts plain text on the clipboard, not HTML.

The document's raw HTML reaches the page as written (see [5.5](#55-raw-html-and-sanitizing)), except `<bonsai-extension>` elements: they declare extensions, are no content, and the preview always leaves them out.

### 5.2 Preview parts

A preview part is a `Part<PreviewAPI>`: `(api) => void | Promise<void>`, where `api` is the preview scoped to the part. What it registers through `api` (`renderHooks`, `transform`, `on`, `commands.register`, `widgets.register`, nested `use`) is removed with it, like in the editor (see [4.4](#44-writing-a-part)). It does three kinds of work:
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

Rendered elements carry `data-source-line` (0-based source line). The preview's `scrollAnchors()` turns the shown ones into offsets with pixel positions (an element a stylesheet hides has no position), like the editor's for its blocks with text; bonsai.md's scroll sync interpolates between the anchors of any two views. The preview's `reveal(offset)` and `visibleRange()` are built on them too, so code that only needs to show an offset or read what is on screen can use the `View` members of every view it is given.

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

### 5.6 Document styles

A document may bring its own look: `<style>` elements and `<link rel="stylesheet">` in its raw HTML. Without a part they reach the page as written and style the whole page. `documentStyles` is the part that makes them the preview's alone; add it to the preview's `parts`:

```ts
import { createPreview, documentStyles } from '@bonsai/preview';

const preview = createPreview(element, doc, { parts: [documentStyles] });
```

- Every `<style>` of the rendered HTML is scoped to the preview with `@scope`, in the cascade layer `bonsai.document`: it beats the views' and the widgets' CSS whatever the specificity. Selectors match within the preview (`h1`, `:scope` for the preview itself); `:root` and `body` match nothing, `@import` doesn't work. A `<style>` inside an SVG stays the SVG's.
- A `<link rel="stylesheet" href>` never reaches the page as a link: its stylesheet is fetched through `doc.resources.fetchText` and inlined, scoped the same way, its `url()`s resolved against it. A relative `href` resolves against `doc.location`, the page without one; shorthands expand.
- A stylesheet that can't be resolved or fetched is left out and reported once as the document's `error`, `stylesheet-not-loaded`.
- The sanitizing transform of [5.5](#55-raw-html-and-sanitizing) removes `<style>` and `<link>`: with it, a document's styles don't apply.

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

Register a widget on the view that shows it. The preview then renders it in place of the fence:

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

const disposeCounter = preview.widgets.register(counter);
```

- **Kinds** match `[a-z][a-z0-9-]*` and are unique per view; `widgets.register` throws otherwise (`widget-kind-invalid`, `widget-kind-registered`). Registering or removing a kind renders the view again. `widgets.list()` returns the kinds registered on the view.
- **Registering is showing.** A view shows the fences of the kinds registered on it; a fence of a kind the view lacks shows as a code block. Register the widget on every view that should show it: this is the one programmatic way. An extension declares `widgets` in its manifest and the root registers them on every one of its views (see [9.3](#93-extensions)).
- **`widgets.fences()`** lists the fences of the kinds registered on the view in document order as `WidgetFence` objects, `{ kind, range }`. **The object is the fence's identity**: every view of the document hands out the same object for a fence as long as it lives, so compare fences with `===` and key a `Map` by them. The document follows each fence with a tracked range: `fence.range` is live, where the fence is now with its fence lines included, and `undefined` once the fence is gone. A fence stays the same object through every edit that keeps the start of its opening line and its kind: typing around or inside it, other fences added or removed, a replacement of the whole text that changes other parts only. Its range never drops because its text was edited: the state in a fence is there to be edited, by people and agents, also at the same time. A new fence, a changed kind word or a fence brought back by undo is a new object.
- **Errors**: a `mount`, `update` or `dispose` that throws is reported as `error`; a widget whose `mount` throws shows nothing, the others keep running.
- **`mount(root, context)`** gets `root`, an empty element in the light DOM of the view's `<bonsai-widget>` host, owned by bonsai: fill it. It inherits the view's font and colors and page CSS reaches it, as any element on the page; ARIA references, focus, forms and selection work as everywhere. `context` holds `source` (the fence's content), `fence`, `document`, `id(name)`, `write` and `shared`.
- **`context.fence` and `context.document`** tell a widget where it is. `fence` is the object `widgets.fences()` hands out, its `range` live, so two fences with the same content are told apart; `document` gives the whole text and its AST. The AST is flat for HTML: a tag on a line of its own is an `html-block` beside the fence, not its parent, so compare ranges. `update` is called for the fence's content only; a widget showing something from around its fence listens to the document:

  ```ts
  const section: Widget = {
      kind: 'section',
      mount(root, { document: doc, fence }) {
          const show = (): void => {
              const from = fence.range?.from ?? 0;
              const heading = doc.ast.children.filter(block => block.type === 'heading' && block.range.start < from).at(-1);
              root.textContent = heading ? doc.text.slice(heading.range.start, heading.range.end) : 'No section';
          };
          doc.on('change', show);
          show();
          return { update: show, dispose() {} };
      },
  };
  ```

  The document is scoped to the instance: what is registered through it (`on`, `track`, `observe`) is removed when the instance is disposed, and its edits carry the owner that registered the widget. Change the widget's own fence with `write`.
- **`styles`** is the widget's CSS, scoped to its host (`:scope`) and what is inside, in the layer `bonsai.widget`: it beats the view's CSS whatever the specificity, and the page's CSS beats it. A property the widget doesn't set inherits from the view, so a widget blends in by default; `* { all: revert; }` first drops the view's styles inside it. Custom properties the widget documents (`--poll-accent`) let a page restyle it. A look or state CSS can express (`:hover`, `:checked`, `:has()`, an open `<details>`) belongs here, not in listeners: nothing to keep in sync, nothing to remove in `dispose`.
- **Events** bubble from the widget through the view to your page, as on any page; a widget tells the page something with a bubbling `CustomEvent`. A widget that handles an event calls `preventDefault()`: bonsai's listeners on the way (bonsai.md's page keys, the preview's `copy`) skip an event whose `defaultPrevented` is set, and your page still sees it. `stopPropagation()` hides it from everyone above.
- **`context.shared`** holds state the instances of one fence share across the views of the document but that isn't content: the open tab, a playback position. `shared.get()` returns the value last set (`undefined` before), so an instance mounted later starts from it; `shared.set(value)` calls the `shared.on('change', handler)` handlers of every instance, the caller's included, and changes nothing for an equal value. It is held in memory: it is never written to the text, never saved, and goes with the fence. Handlers are removed with their instance.
- **`context.id(name)`** returns an element id unique to the instance in its view and the same when it mounts again: use it for `<label for>`, `aria-labelledby` and other references, never a fixed id, which would repeat in every view showing the widget.
- **The instance** `mount` returns has `dispose()`, which removes timers, workers and listeners outside bonsai, and an optional `update(source)`, called when the fence's content changes. Without `update`, a changed fence mounts the widget again.
- **`write(source)`** replaces the fence's content as one undo step with owner `widget:<kind>`; every view's instance then gets `update`. It throws when the fence is inside a list or a blockquote (`fence-nested`), or is gone (`fence-gone`, not recoverable: the instance is disposed).
- **Each view mounts its own instance**: keep the state in the fence, not in the instance.
- **Actions are commands.** The widget context has no commands: a widget that offers an action runs a command of the view or root it was registered on, reached from the closure of the code that registered it (`preview.commands.run(id)`, with a root `root.run(target, id, args)`).
- **In the preview**, a `<bonsai-widget kind="…">` host replaces the fence, with the fence's `data-source-line`. Text typed around the fence keeps the host and the widget's DOM: focus, a playing video, a running computation stay. The host also carries a `key` attribute: it is internal to the preview, which matches hosts by it when it patches its DOM; its value and its presence may change, so don't read or set it, identify a fence by its object.
- **In the editor**, the fence stays editable text, also for a kind registered on it. A part hosting widgets registers their kinds on the editor and mounts hosts of its own outside the editor element, such as a layer beside the fence:

```ts
editor.use((part) => {
    part.widgets.register(counter);
    for (const fence of part.widgets.fences()) {
        const host = layer.appendChild(document.createElement('bonsai-widget'));
        part.widgets.mount(host, fence);
    }
});
```

- **In your own view**, render a host per fence of `view.widgets.fences()` and mount it: `view.widgets.mount(host, fence)` fills any element with the fence's widget, in an outline, a toolbar, a side panel. The host needs no attributes; a `<bonsai-widget kind>` element gets the widget's and the page's styles for hosts. The mount follows the fence through edits and is disposed with the part or the view; it throws when the fence is gone or of another document (`fence-unknown`), the host holds a widget already (`host-mounted`) or the kind isn't registered on the view (`widget-kind-unknown`). Keep a host per fence object while rendering again. [widget-panel.ts](../examples/widget-panel/widget-panel.md) is such a view.

Pages can also register custom elements and let documents use their tags in raw HTML, such as `<bonsai-chart src="sales.csv"></bonsai-chart>`: the code comes from the page, the data from the document. An HTML block ends at a blank line, so keep the tag's content free of blank lines. Give such an element an `id` to keep it, and its state, when content before it changes, and render into a shadow root: the preview patches the light DOM, so children the element adds there are removed on the next render. The example's sanitizing keeps custom elements and their attributes but removes handlers.

---

## Custom views

A view shows a document in an element: the editor, the preview, or one of your own, such as an outline or a presenter view. `createViewHost` from `@bonsai/view` returns `{ view, add, publish }` and builds what every view has, the editor and the preview included: `name`, `element`, the `document` scoped like the view, `commands`, `widgets`, `items`, `use`, `scope`, `on('destroy')`, `destroy()`, an owner behind every registration and errors reported with it. You add what your view shows:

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
- **`parts`** run in order once the view exists.
- **`host.publish(type, detail, owner?)`** publishes a domain event of the view to the observers of its document (see [3.11](#311-domain-events)); its `source` is the view's name. Publish what happened in the view at application level, an entry chosen or a slide shown, never rendering or DOM detail: `host.publish('outline.chosen', { offset })`. Name the type dotted lowercase with the area first, and keep plain data in `detail`.
- **`host.add(cleanup)`** collects the view's own teardown (listeners, timers, DOM it added), run at `destroy()` after the parts and scopes are disposed. Following the document is such a cleanup: `host.add(document.on('change', render))`.
- **No layout to report**: `visibleRange()` returns the whole text and `scrollAnchors()` returns `[]`; scroll sync then has nothing to follow.
- **Widgets**: `widgetsChanged()` is called when a kind was registered on the view or removed; the view renders a `<bonsai-widget kind>` host per fence of `view.widgets.fences()` and mounts it with `view.widgets.mount(host, fence)` (see [Widgets](#widgets)).
- **`name`** is the view's name, `'view'` by default: the `source` of its domain events, its key in `root.views`, its target in `root.manifest()` and `root.run`, and what an extension's `views` names.
- **`title`** is what the view is called in messages about its commands (`'the outline'`), `'the view'` by default.
- **Slots**: `slots: { start, end }` offers elements of the view to fence-free items, by name in this order (see [View items](#view-items)).

### View items

Not everything a view shows comes from the document. A toolbar button, a navigation entry or a question an agent asks has no fence, and its state isn't content. A view offers **slots** for such items, and parts and agents add them through `view.items` on any view:

```ts
const dispose = toolbar.items.add({
    slot: 'main',
    order: 10,
    styles: 'button { font: inherit; }',
    mount(root) {
        const button = root.appendChild(document.createElement('button'));
        button.textContent = 'Bold';
        button.addEventListener('click', () => editor.commands.run('format.bold'));
        return { dispose: () => {} };
    },
});
```

- **`items.slots()`** lists the slots the view offers; the editor and the preview offer none. `items.add` throws for a slot the view doesn't offer (`slot-unknown`).
- **`mount(root, context)`** fills `root`, a fresh element in a `<bonsai-item>` host the view places in the slot: after the items of the same or a lower `order` (default 0), before those of a higher one. The item's markup is in the light DOM like a widget's, `styles` scoped to its host in the layer `bonsai.widget`. `context` holds `document`, scoped to the owner that added the item, and `id(name)`, element ids unique to the item.
- **Actions are commands**: an item that does something runs a command of the view or root it acts on, held by the code that adds the item (`editor` above), so agents and key bindings reach the same capability. The item context has no commands.
- **Lifetime**: the `Dispose` of `add` removes the item; so does disposing the scope or part that added it, and destroying the view. An agent's question added through `view.scope('agent')` goes away with the agent. A `mount` that throws is reported as `error` with the owner, and the item shows nothing.

[outline.ts](../examples/outline/outline.md) is a complete view: the document's headings as links, a click reveals the heading in the views it is given (`reveal: [editor, preview]`). [toolbar.ts](../examples/toolbar/toolbar.md) offers a slot for items that run commands of a target they are given: `commandButton({ label, target, command, args?, order? })`, `target` anything with `commands`, a view or a root.

---

## @bonsai/extension

A root makes one document and the views showing it one thing on one element. It is the hub: the one place that holds every view, and what agents and extensions talk to: commands as tools, page keys, scoped styles, the extensions a page or a document declares. An embedder without extensions and agents needs none and holds its instances directly.

The root creates neither the document nor the views, and lays out nothing: you do, and pass them in. That keeps it free of the editor and the preview; it takes any views, each under the name it was created with. bonsai.md is such a root, with an editor and a preview named `editor` and `preview`, and its own features as root parts (view mode, URL, session, sharing, math, diagrams, code highlighting).

### 9.1 `createRoot(element, options)`

```html
<main id="bonsai"></main>
```

```ts
import { bonsaiSyntax, createDocument } from '@bonsai/core';
import { createEditor, format, softBreak, autoClose, autoIndent, indentOutdent, type EditorAPI } from '@bonsai/editor';
import { createPreview, documentStyles, type PreviewAPI } from '@bonsai/preview';
import { createRoot } from '@bonsai/extension';
import '@bonsai/editor/editor.css';
import '@bonsai/preview/preview.css';

// The elements of the views, inside the root element: the layout is yours.
const element = document.querySelector<HTMLElement>('#bonsai')!;
const paper = element.appendChild(document.createElement('div'));
paper.contentEditable = 'true';
paper.setAttribute('role', 'textbox');
paper.setAttribute('aria-label', 'Markdown source');
paper.setAttribute('aria-multiline', 'true');
const pane = element.appendChild(document.createElement('section'));
pane.setAttribute('aria-label', 'Rendered markdown');

// The document, with where its text came from.
const doc = createDocument({ text: '# Hello', syntax: bonsaiSyntax, location: 'https://example.com/notes/hello.md' });

// The views, named 'preview' and 'editor' by default.
const preview = createPreview(pane, doc, { delay: 200, parts: [documentStyles] });
const editor = createEditor(paper, doc, {
    parts: [format({ bold: 'cmd b', italic: 'cmd i' }), softBreak, autoClose, autoIndent, indentOutdent({ indent: 'tab', outdent: 'shift tab' })],
});

// The root: the document and the views, then root parts. The type argument types `root.views`.
const root = createRoot<{ editor: EditorAPI; preview: PreviewAPI }>(element, {
    document: doc,
    views: [editor, preview],
    parts: [(host) => {
        host.commands.register({
            id: 'preview.toggle',
            description: 'Shows or hides the preview.',
            run: () => {
                pane.hidden = !pane.hidden;
                if (!pane.hidden) host.views.preview.update();
            },
        });
        host.keys.bind('cmd e', 'preview.toggle');
    }],
});

root.views.editor.selection.get(); // typed by the type argument
root.on('destroy', () => { paper.remove(); pane.remove(); });
```

This is how bonsai.md assembles its root: a document, a preview with `documentStyles`, an editor with the built-in parts, then `createRoot` with `[editor, preview]` and the app's features as root parts.

```ts
interface RootOptions<Views extends Readonly<Record<string, View>>> {
    document: BonsaiDocument;            // the document every view of `views` shows
    views: Views[keyof Views][];         // the views, created on elements inside the root element, each known by its name
    parts?: Part<BonsaiRoot<Views>>[];   // installed in order; the extensions after them
}
```

- A view's name, given when it is created, is its key in `root.views`, its target in `manifest()` and `run`, and what an extension's manifest names under `views`. Keep the defaults `editor` and `preview`, as bonsai.md does, and extensions written for bonsai.md find them.
- `root.views` is a record of `View`s by name; for typed access declare it: `createRoot<{ editor: EditorAPI; preview: PreviewAPI }>(…)`.
- Two views of one name throw `view-name-duplicate`: create one with another name, `createPreview(element, doc, { name: 'second' })`.
- `root` is no name of a view: it is the target of the root's own commands. `createRoot` throws `view-name-reserved` for it, and `root-exists` when the element holds a root already.
- The root adds no class and no element. The base of relative URLs is `doc.location`, loading goes through `doc.resources` (see [3.9](#39-location-and-resources)): the root has no options for either.

It returns a `BonsaiRoot<Views>`, also found as `element.bonsai`:

| member | purpose |
|---|---|
| `element` | the root element; its `extensions` attribute reflects the extensions' states |
| `document` | the document, scoped like the root |
| `views` | the views by the names they were created with |
| `commands` | `register`, `run`, `list`: the commands acting on the root (see [9.2](#92-commands-across-views)) |
| `manifest()` | every command of the root and its views as tools |
| `run(target, id, args?)` | run the command `id` of `target`, returns its result |
| `keys` | `bind(binding, commandId, args?)`: run the root's command when the binding is pressed in the page |
| `styles` | `register({ css })` or `register({ href })`: a stylesheet scoped to the root element with `@scope` |
| `grammars` | `register(grammar)`, `list()`: grammars for the root's code highlighter (see [9.5](#95-grammars-for-fenced-code)) |
| `extensions` | `list()`, `ready` (see [9.3](#93-extensions)) |
| `on(event, handler)` | `'extensions'`, `'grammars'`, `'destroy'` |
| `use(part)` | install a root part, returns its `Dispose` |
| `scope(owner)` | the root for one owner: the document and every view scoped to it, all disposed with the scope |
| `destroy()` | fire `'destroy'`, dispose every part, scope and extension, destroy the views it was given, free the element; after it every call on the root throws `root-destroyed` (see [3.4](#34-parts-scopes-and-errors)) |

A root part is a `Part<BonsaiRoot<Views>>`: it receives the root scoped to the part, with its `document` and `views` scoped the same way, so one part reaches every view and everything it registers on any of them is removed with it.

`keys.bind` runs while the root holds focus, or no root holds it and this one was used last; unmodified keys only outside editable elements. Several roots share a page.

`styles.register` adds a stylesheet scoped to the root element, in the cascade layer `bonsai.document`, after the ones before it. An `href` is fetched through the document's resources and its `url()`s resolve against it; a relative `href` resolves against the page, in an extension against the extension's `src`; a failed fetch is reported as the owner's `error`. Styles are the root's: a view has none of its own.

`destroy()` destroys the views. Their elements are yours: remove them on `'destroy'`, as above. The document lives on: `root.document` still reads and edits, listeners added through it are undone at once, and a new root with new views can be built on it and the element.

What happens in the root is observable on its document (see [3.11](#311-domain-events)): `root.created` and `root.destroyed`, its commands with source `'root'`, its extensions as `extension.loading`, `extension.active`, `extension.failed` and `extension.removed`, and every event of its views under their names.

### 9.2 Commands across views

A command is registered on what it acts on (see [3.3](#33-commands)). The root gathers them:

```ts
root.manifest();
// [{ target: 'root', id: 'preview.toggle', description },
//  { target: 'editor', id: 'undo', description }, { target: 'editor', id: 'redo', description }, …]

root.run('editor', 'format.bold');
root.run('root', 'preview.toggle');
root.commands.run('preview.toggle'); // a command of the root itself
```

- `target` is `'root'` or the name of a view. `run` throws `target-unknown` for an unknown target, naming the targets, and `command-unknown` for an unknown id, naming the target's commands.
- A command acting on the root is registered with `root.commands.register` and bound with `root.keys.bind`; one acting on the editor with `root.views.editor.commands.register` and `root.views.editor.keys.bind`.
- The root has no commands of its own. A view mode is the assembler's: bonsai.md registers `view.mode` and `view.cycle` on its root.
- An agent in a page finds the root on its element and has the whole system as tools: in bonsai.md, `document.querySelector('bonsai-root').bonsai.manifest()`.

### 9.3 Extensions

An extension is a module or a stylesheet declared with `<bonsai-extension>`, in the page as a child of the root element or in the document: in its raw HTML, or as a `src` under `bonsai: extensions:` in its front matter. The root loads each under an owner of its own, `extension:<src>` or `extension:inline`, and removes everything it registered when its declaration goes or changes.

```html
<bonsai-extension src="https://example.com/deck.js" theme="dark"></bonsai-extension>
```

A module's default export is a **manifest**: a plain object that declares what the extension contributes. Every key is optional.

```ts
import type { EditorAPI } from '@bonsai/editor';
import type { ExtensionManifest } from '@bonsai/extension';
import type { PreviewAPI } from '@bonsai/preview';

const manifest: ExtensionManifest<{ editor: EditorAPI; preview: PreviewAPI }> = {
    name: 'Deck',
    syntax: [references],
    styles: [{ href: 'deck.css' }, { css: '.bonsai-preview hr { break-after: page; }' }],
    widgets: [counter],
    commands: [{
        id: 'deck.print',
        description: 'Prints the deck.',
        run: () => window.print(),
    }],
    views: {
        editor: (editor) => {
            editor.commands.register({
                id: 'deck.insertSlide',
                description: 'Inserts a slide break at the caret.',
                run: () => {
                    const { from, to } = editor.selection.get();
                    editor.document.edit({ from, to, insert: '\n\n---\n\n' });
                },
            });
            editor.keys.bind('cmd shift enter', 'deck.insertSlide');
        },
        preview: (preview) => {
            preview.transform((content) => {
                for (const rule of content.querySelectorAll('hr')) rule.classList.add('slide-break');
            });
        },
    },
    activate(root, attributes) {
        root.styles.register({ css: `.bonsai-preview { color-scheme: ${attributes.theme ?? 'light'}; }` });
        root.keys.bind('cmd shift p', 'deck.print');
    },
};
export default manifest;
```

| key | type | what the root does with it |
|---|---|---|
| `name` | `string` | what the extension is called, for people and lists |
| `syntax` | `Syntax[]` | registered on the document, in order; the only key that applies to a document without a root (see [9.4](#94-extensions-without-a-root)) |
| `grammars` | `Grammar[]` | registered on the root for its code highlighter (see [9.5](#95-grammars-for-fenced-code)) |
| `styles` | `ScopedStyle[]`: `{ css }` or `{ href }` | stylesheets scoped to the root element; a relative `href` resolves against the extension's `src` |
| `widgets` | `Widget[]` | registered on every view of the root |
| `commands` | `Command[]` | registered on the root, target `'root'`. A view's command is registered by the view's part |
| `views` | `{ <view name>: Part }` | each part installed on the root's view of that name, with the view scoped to the extension; a root without a view of that name leaves the part out |
| `activate` | `(root, attributes) => void \| Promise<void>` | called last, with the root scoped to the extension and the declaration's attributes other than `src`, as strings: for what cannot be declared |

**Bonsai calls the extension before the extension calls bonsai.** The root reads the manifest, registers what it declares in the order of the table, and only then calls `activate`. What an extension contributes can be read and interpreted before any of its functions runs, and `activate` counts on everything declared being in place.

- **Parts per view are part of the contract.** One extension ships parts for several views, and works in a root that has only some of them. In bonsai.md the names are `editor` and `preview`.
- **Everything is the extension's.** What the manifest declares and what `activate` and the view parts register goes through the extension's scope, and is removed with the declaration.
- **A wrong manifest fails the extension** with `manifest-invalid`, naming the fix: a default export that is a function (export an object and move the function to `activate`), no object as default export, a key the manifest doesn't know, a list that is no array, `views` that is no object of functions. A named export `syntax` is not read.
- **Inline**: without `src`, one `<script type="module">` child is the module. In the page, a declaration's children go in one `<template>`: the browser runs and applies anything outside it.
- **Styles**: the declaration's `<style>` and `<link rel="stylesheet" href>` children, and a `src` holding CSS, apply scoped to the root element, before what the manifest declares.
- **Served as text**: a `src` the browser refuses to import, such as a gist served as `text/plain`, is fetched as text. Text with a default export is imported as code, without relative imports; other text is a stylesheet if it has a rule, else the extension fails with `extension-not-loadable`.
- **State**: `root.extensions.list()` returns an `ExtensionStatus` per declaration: `owner`, `from` (`'page'` or `'document'`), `src`, `state` and `error`, a `BonsaiError`. `loading` until it is fetched and started; `active` once what its manifest declares is registered and `activate` ran up to its first `await`, or its stylesheet applies; `failed` when it contributed nothing. An `active` extension whose `activate` rejects later keeps what it registered and carries the `error`. Nothing runs an extension again: remove its declaration and add it again.
- **`root.extensions.ready`** is true while no extension is `loading`; it changes with `root.on('extensions', handler)`, and the root element's `extensions` attribute reflects it (`loading`, `failed`, `active`; absent without extensions).
- **Errors** are reported as the document's `error` with the extension's owner: `extension-failed` (it contributed nothing), `extension-failed-late` (it rejected after it started), `extension-slow` (still loading after 10 s, reported once, and it goes on). Their `fixes` include those of the cause.
- **Problems in a declaration** are reported once each as the document's `error` with owner `user`: `declaration-child-ignored` for a child that is none of `<script type="module">`, `<style>`, `<link rel="stylesheet" href>`, or in the page sits outside a `<template>`; `front-matter-invalid` for a `bonsai:` value of the wrong type or an unknown key under it.
- **When declarations are read**: at creation, when the page's declarations change, 1 s after the last edit of the document, and at once after `doc.load`.
- **Removed while loading**: a fetch is aborted. An `import()` can't be: the module still arrives, its result is dropped, and nothing of it is read or called.
- **Where it loads from**: a document's declarations resolve against `doc.location`, the page's against the page; modules and stylesheets come through `doc.resources`. An embedder restricts what loads there (see [3.9](#39-location-and-resources) and [security.md](security.md)).

### 9.4 Extensions without a root

A document that is in no root gets the syntax its extensions declare with `applyExtensions`:

```ts
import { createDocument } from '@bonsai/core';
import { applyExtensions } from '@bonsai/extension';

const doc = createDocument({ text, location: 'https://example.com/docs/page.md' });
const extensions = applyExtensions(doc);
const use = (): void => {
    if (extensions.ready) render(doc.ast); // parsed with the declared syntax
};
extensions.on('extensions', use);
use(); // ready at once for a document declaring none

extensions.dispose(); // removes the syntax, stops what still loads
```

- It loads each module the document declares and registers the `syntax` of its manifest. Nothing else of the manifest applies, no code of the extension is called and no styles are fetched: they are the root's.
- It takes no options: a relative `src` resolves against `doc.location` (the page without one), and modules come through `doc.resources`.
- Creating a document loads nothing; this is the explicit step. It reads the declarations once and doesn't follow later edits.
- It returns `{ list(), ready, on('extensions', handler), dispose() }`, with the same `ExtensionStatus` entries as `root.extensions`.
- It needs a DOM to read the declarations written as HTML. A document in a root needs none of it: the root applies its extensions and follows the declarations.

---

### 9.5 Grammars for fenced code

An extension teaches a root the language of a fence by declaring its grammar: plain data, no library, no CSS and no part per view. bonsai.md highlights the fences of its languages in the editor and in the preview, before a grammar of its own for the same language.

```ts
import type { ExtensionManifest, GrammarRule } from '@bonsai/extension';

const comment: GrammarRule = { token: 'comment', match: /#.*/ };
const setting: GrammarRule = { token: 'type', match: /\w+(?=\s*=)/ };

const manifest: ExtensionManifest = {
    name: 'Recipe',
    grammars: [{
        languages: ['recipe'], // ```recipe, in any case
        rules: [
            comment,
            { token: 'string', begin: /"/, end: /"|$/, rules: [{ match: /\\./ }] }, // an escaped quote ends nothing
            { begin: /\{/, end: /\}/, rules: [comment, setting] },                  // settings only in braces
            { token: 'keyword', match: /(?:bake|mix)(?!\w)/ },
            { match: /\w+/ },                                                       // other words stay plain, `remix` whole
            { token: 'number', match: /[½¼¾]/ },
        ],
    }],
};
export default manifest;
```

```ts
interface Grammar {
    languages: string[];  // the fence languages: the info string's first word, in any case
    rules: GrammarRule[];
}

type GrammarRule =
    | { token?: CodeToken; match: RegExp }
    | { token?: CodeToken; begin: RegExp; end: RegExp; rules?: GrammarRule[] };

type CodeToken = 'keyword' | 'string' | 'number' | 'title' | 'type' | 'comment';
```

- **The leftmost match wins, at one position the first rule.** Put the special rule before the general one.
- **A `token` is a color** of the theme, `--bonsai-color-code-<token>`: `title` for the names of functions and classes, `type` for types, attributes and variables. A rule without a `token` leaves its text plain and keeps later rules out of it. Operators and punctuation are plain text.
- **A range** runs from `begin` to `end`, both included, over lines, to the end of the code when `end` never comes. Only its own `rules` match inside, before its `end` at the same position; their tokens lie over the range's.
- **Expressions run with the flags `m` and `u`**, written or not: `^` and `$` are the ends of a line, `\p{L}` works. Any other flag would be dropped, so it is refused: write `[sS]elect` for `i`. A `match` or `begin` matching the empty text is refused as well.
- **Not covered**: rules that contain themselves, a language inside another, case-insensitive grammars.
- **One grammar per language and root.** A second one throws `grammar-registered`, a wrong one `grammar-invalid`, naming the rule; either fails the extension.
- **A host highlights, the root doesn't.** `root.grammars` holds what is registered, also at run time with `root.grammars.register(grammar)`. In a root without a highlighter fenced code stays plain. To build one, look the fence's language up in `root.grammars.list()` from `editor.nodes.code` and a `code-block` render hook, and render again on `root.on('grammars', handler)`.

## Rules that surprise

- **No default key bindings.** A bare editor only does undo and redo.
- **The editor shows source, not formatted output.** Links don't navigate and raw HTML is displayed as source text. Only safe attributes are copied onto allowlisted inline tags.
- **No hard line breaks.** Trailing spaces and a trailing `\` stay literal. Use ⇧↩ (`softBreak`) to insert an explicit `<br>`. A line ending inside a paragraph renders as a space, as in CommonMark; for line breaks as in GitHub comments, add a `soft-break` render hook returning `<br>`, as bonsai.md does.
- **Markdown inside HTML blocks needs blank lines around it**, for example inside `<details>`.
- **Entities are left as written.** The renderers emit `&amp;` and similar unchanged, and the browser decodes them.
- **Font metrics.** The editor measures the theme fonts and sets `--mono-ch-px`, `--space-px` and `--serif-ch-px` on its element for list hanging indents. Set the `--bonsai-font-*` properties before calling `createEditor`.
- **The document is the only source.** Views hold no text and no syntax of their own: change the text with `doc.edit`, the syntax with `doc.syntax.register`, and every view follows.
- **Commands live on their target, not on the document.** An id is unique per view or root, and `commands.register` throws for a taken one. The built-in editor parts register on their editor, so two editors on one document both install them, and a command runs in the editor it is called on.
- **A widget shows only where it is registered.** `preview.widgets.register(widget)` shows it in that preview alone; an extension's manifest declares `widgets` for every view of its root.
- **Creating a document loads nothing.** The extensions a document declares load in a root, or with `applyExtensions` for a document without one.
- **A root creates nothing.** It takes the document and the views you created and laid out; it has no editor, no preview and no view mode of its own.
- **An extension exports an object, not a function.** Its default export is a manifest; code that must run goes in `activate`.
- **A document's styles need a part.** Without `documentStyles` on the preview, a document's `<style>` styles the whole page.
- **`fetchText` resolves to `{ text, url }`**, not a string.
- **View parts need their syntax.** `api.nodes.attributes` and `api.renderHooks` throw for keys the document's syntax can't produce, so add the syntax first.
- **A hidden preview doesn't render.** While its element is in the page but not visible, text changes don't render it; call `update()` when you show it.
- **The preview inserts raw HTML as written.** Event handlers, frames, forms, `<style>` and `javascript:` links from a document reach the page; install a sanitizing transform for untrusted documents (see [5.5](#55-raw-html-and-sanitizing)).
- **`destroy()` doesn't remove content.** It fires `'destroy'`, disposes the installed parts, the view's scopes and everything registered through the view and its `document`, stops following the document, removes listeners and the root class. Registrations made on the document directly stay. Clearing the element is up to you.
- **A destroyed view or root throws, a disposed scope doesn't.** Calls on a destroyed view or root throw `view-destroyed` / `root-destroyed`, not recoverable; a scope that was disposed while its host lives stays silent and undoes at once what is registered through it. The document outlives both.
- **A load can be refused without changing the text.** `refuse` checks are asked for a load that changes only the location, with `kind: 'load'` and no `changes`.
- **`fetchText` has no time limit unless you pass `timeoutMs`.** Resources of your own implement it themselves.
- **Observers hear everything by default**, selection changes and resource URLs included; restrict it with `createDocument({ events })`. An observer that throws is logged, not reported as `error`.
- **A `refuse` check that throws refuses the edit**, and is reported as its owner's `error`.
- **A part returns nothing.** Its registrations through the host it receives are removed with it; anything else goes through `host.add`. A part returning a function throws.
- **Errors in your hooks don't break bonsai.** Handlers, hooks, transforms, rules and widgets that throw are reported with `doc.on('error')` (the console when nobody listens), and bonsai carries on. `commands.run` throws to its caller.
- **Errors are data.** Branch on `error.code`, act on `error.fixes`; the message's wording is not a contract.

## Further reading
- [architecture.md](architecture.md): the concepts, wiring, information flow and lifecycle, from the top down
- [api.md](api.md): overview of the core, view, extension, editor and preview API
- [markdown.md](markdown.md): syntax and AST details
- [url-api.md](url-api.md): bonsai.md's URL hash, query parameters and session
- [security.md](security.md): how the views render user content, the sanitizing part, how bonsai.md loads documents and extensions
- [proofread.ts](../examples/proofread.md): an agent-style part built only on the public API
- [compose.ts](../examples/compose/compose.md): a document composed live of excerpts of other documents, headless
- references: `@user`, `#123` and commit hashes as [syntax](../examples/references/syntax.md), [editor](../examples/references/editor.md) and [preview](../examples/references/preview.md) parts
- [sanitize.ts](../examples/security/sanitize.md): a preview transform cleaning untrusted documents
- [/llms.txt](/llms.txt): every doc and skill bonsai.md serves

---
description: The concepts bonsai is built on (document, views, root, parts, scopes, commands, domain events, widgets, extensions, resources, errors), how they are wired, how information flows, how they live and die, and a document composed of others as a worked example.
---
# How bonsai works

Bonsai is a small platform for editing one text together: people type, programs and AI agents edit, and several views show the result. This page explains the ideas it is built on, from the top down. It leaves out the editor, the preview and markdown. They are specific uses of the ideas described here.

Read it in order. Each section builds on the one before.

1. [The big picture](#the-big-picture)
2. [The primitives](#the-primitives)
3. [Layers](#layers)
4. [Wiring a system](#wiring-a-system)
5. [How information flows](#how-information-flows)
6. [Lifecycle](#lifecycle)
7. [A worked example: a composed document](#a-worked-example-a-composed-document)
8. [Design rules](#design-rules)

## The big picture

**One document, many views, many owners.**

```plaintext
        owners: the user · parts · agents · extensions
                            │
                            │  edit, load, register syntax
                            ▼
   ┌───────────────────────── document ─────────────────────────┐
   │  text   tree   history   syntax   location   resources     │
   └────────────────────────────────────────────────────────────┘
                            │
                            │  events: change, syntax, error
                            │  observe: one stream of domain events
              ┌─────────────┼─────────────┐
              ▼             ▼             ▼
            view          view          view         each with its
          (editor)     (preview)    (your own)       commands, widgets, items
              └─────────────┼─────────────┘
                            │
                          root    the document and its views as one thing:
                                  one manifest of commands, page keys,
                                  scoped styles, extensions
```

Three ideas carry everything else:

1. **The text is the only source of truth.** Views don't hold content. They show the document's text and send changes back to it.
2. **Everything plugs in and out at any time.** Commands, widgets, syntax, key bindings, event handlers and whole views can be added while the user writes, and each one can be removed.
3. **Everything has an owner.** Each registration belongs to someone (the user, a part, an agent or an extension). Removing the owner removes everything it registered, and errors in its code are reported under its name.

## The primitives

| primitive | in one sentence |
|---|---|
| **Document** | the model: holds the text and everything that interprets it; has no DOM and knows no view |
| **View** | shows a document in an element and follows its changes |
| **Dispose** | the function that undoes a registration |
| **Scope** | a document, a view or a root as seen by one owner |
| **Part** | a function that installs a feature into a document, a view or a root |
| **Root** | the hub: one document with its views on one element, what agents and extensions talk to |
| **Command** | a named action of a view or a root that people trigger by key and agents call by id |
| **Domain event** | something that happened at application level to the document, a view or the root, on one stream per document |
| **Widget** | interactive UI for a fenced block of a given kind; the block holds its state |
| **View item** | interactive UI that isn't part of the content, placed in a slot a view offers |
| **Syntax** | rules that turn text into a tree |
| **Extension** | a module exporting a manifest, or a stylesheet, that a page or a document declares, loaded into a root |
| **Resources** | where a document gets what it refers to: text, modules, stylesheets |
| **Error** | every failure as data: a code, a reason, fixes, an owner |

### Document

The kernel, and the model only. It holds:

- `text`: the content, a plain string
- `ast`: the text parsed into a tree, computed when read and cached per text version
- `history`: undo and redo
- `syntax`: a registry that others fill
- `location`: the URL the text was loaded from, `undefined` for text written here
- `resources`: where it gets what it refers to (see [Resources and location](#resources-and-location))

`edit(changes)` is the way to change the text. One call is one transaction, and every resulting change event says who made it and what kind of change it was (`author`, `owner`, `kind`). `load({ text, location })` replaces the text and the location with other content in one step: one change of kind `'load'`, after which the undo history starts again.

`observe(handler)` hears everything that happens to the document and to what is built on it, its views and its root, as one stream of [domain events](#domain-events). `publish(type, detail)` adds an event of your own to it.

The document doesn't touch the DOM. It runs the same in a browser, a worker or a test. It knows no view: nothing lists the views showing it, and what acts on a view (commands, widgets) is registered on that view.

### View

A view shows a document in an HTML element and follows it through its events. Every view has the same basic shape:

| member | purpose |
|---|---|
| `name` | what it is called: the `source` of its events, its key and target in a root; given when it is created |
| `element`, `document` | where it renders and what it shows |
| `reveal(offset)`, `visibleRange()`, `scrollAnchors()` | where the text is on screen, used for scroll sync and by agents |
| `commands` | the actions on this view |
| `widgets`, `items` | the interactive UI it hosts |
| `use`, `scope`, `on('destroy')`, `destroy()` | the extension and lifecycle members shared by all views |

Each view adds its own members on top: an editor has a selection and key bindings, and a preview has render hooks. Views don't know about each other. They only know the document; code that needs another view is given it.

### Dispose, Scope, Part: the extension model

These three primitives make bonsai extensible. Everything else is built on them.

**Dispose.** Every registration returns a `Dispose`, a function that undoes it. Calling it twice does nothing.

```ts
const off = doc.on('change', handler);
off();
```

**Scope.** `doc.scope(owner)`, `view.scope(owner)` and `root.scope(owner)` return the same API, bound to one owner:

- Whatever you register through it belongs to `owner`.
- Edits through it carry `owner`.
- `add(dispose)` adds cleanups for things outside bonsai, such as timers, workers or page listeners.
- `dispose()` removes everything at once, newest first, and completes even when a cleanup throws. It's final: anything registered later through the same scope is removed immediately.

**Part.** A part is a function `(host) => void | Promise<void>` installed with `use(part)`. The host it receives is a fresh scope, so everything the part registers is removed when the part is removed, including registrations made after an `await`.

```ts
import type { Part, View } from '@bonsai/core';

const today: Part<View> = (view) => {
    view.commands.register({
        id: 'insert.date',
        description: "Inserts today's date at the start.",
        run: () => view.document.edit({ from: 0, to: 0, insert: new Date().toISOString().slice(0, 10) }),
    });
};

const uninstall = view.use(today);
```

A feature is a part. A plugin is a part. An extension loaded from a URL is a part. An agent session is a scope.

### Root

A root makes one document and the views showing it one thing on one element. It is the framework's hub, `createRoot` from `@bonsai/extension`, and it is assembled from instances: whoever builds a system creates the document and the views, lays the views out inside the element, and passes them in, the views as a list.

- **It holds its views.** `root.document` and `root.views` are the one place that knows them all. A view is named when it is created: `root.views.editor` exists because a view was created with the name `editor`, the editor's default.
- **It creates nothing and lays out nothing.** It knows no editor and no preview, only `View`. Which views exist, where they sit and whether one is hidden are the assembler's choices.
- **It is itself a host.** Root parts receive the document and every view, scoped to them.
- **It speaks for all its views.** One manifest of every command, page-wide keys, stylesheets scoped to its element.
- **It loads extensions**, declared in the page or in the document.
- **Agents find it as `element.bonsai`.** Several roots share a page.

A document with views needs no root: an embedder without extensions holds its instances directly. A root is what extensions and agents talk to.

### Command

A command is a capability with an id, a one-line description and a JSON schema for its arguments. It is registered on its target, the view or root it acts on: `view.commands`, `root.commands`.

- **People** trigger it through a key bound to its id on that target.
- **Agents** call it with `commands.run(id, args)` on the target, and `commands.list()` gives them a ready-made tool manifest.
- **UI** (buttons, menus) runs commands rather than doing the work itself.

**Every action a user can trigger is a command.** Sharing, clearing and changing the view mode in bonsai.md are commands like `format.bold`, so whatever a user did shows up the same way: as the command that ran (see [Domain events](#domain-events)).

An id is unique per target. Two editors on one document each have their own `format.bold`, and a command runs in the editor it is called on. The editor has `undo` and `redo` built in.

A root gathers the commands of all its targets: `root.manifest()` lists each as a tool with its `target` (`'root'` or the name of a view), and `root.run(target, id, args)` runs one.

### Widget

A widget turns a fenced block of a given kind (```` ```chart ````) into live UI.

- **The fence's content is the widget's state.** It is saved, shared and undone with the document. `write(source)` replaces the content in one undo step.
- **A fence is an object, and the object is its identity.** `view.widgets.fences()` hands out one `{ kind, range }` per fence, the same object in every view of the document for as long as the fence lives. The document follows the fence with a tracked range, so `range` is where it is now, through every edit around and inside it, and `undefined` once it is gone. The widget's DOM, focus and running work survive as text is typed around it, and several agents sharing the document mean the same fence by holding the same object.
- **A widget knows its place in the document.** Its context holds its `fence` and the `document`, so it can read what is around it, such as the section it is in. `update` tells it about its own content only; for the rest it listens to the document, through a scope that ends with the instance.
- **`shared` holds per-fence state that isn't content**, such as an open tab or a playback position. It is kept in memory, shared across the views of the document and never saved.
- **A kind is registered per view.** `view.widgets.register(widget)` is what makes that view show the kind. An extension declares `widgets` in its manifest for every view of its root.

### View item

UI that isn't content, such as a toolbar button, a navigation entry or an agent's question. A view offers named slots, and an item is added to a slot, ordered among the others. Its state is never written to the text, and it goes away with the owner that added it.

**Rule of thumb:** if it should be saved with the document, it is a widget. If not, it is a view item.

### Syntax

Syntax tells the document how its text becomes a tree. Rules are registered on the document. Views read the tree and never parse text themselves. How a node looks is decided by each view, not by the syntax.

### Extension

An extension is a module or a stylesheet that a page or a document declares with `<bonsai-extension>`. A root loads it under an owner of its own and removes everything it registered when the declaration goes.

A module's default export is a **manifest**: a plain object saying what the extension contributes, every key optional.

```ts
export default {
    name: 'Deck',
    syntax: [slideNotes],                          // registered on the document
    grammars: [deckLanguage],                      // code in fences, for the root's highlighter
    styles: [{ href: 'deck.css' }],                // scoped to the root element
    widgets: [poll],                               // registered on every view of the root
    commands: [printDeck],                         // commands of the root
    views: { preview: slides, editor: slideKeys }, // a part per view, by the view's name
    activate(root, attributes) { /* what cannot be declared */ },
};
```

**Bonsai calls the extension before the extension calls bonsai.** The root reads the manifest and registers what it declares, in the order above: syntax, grammars, styles, widgets, commands, then each view's part on the root's view of that name. Only then does it call `activate`, with the root scoped to the extension and the attributes of its declaration. What is declared can be read and interpreted before any function of the extension runs, and `activate` can count on all of it being in place.

- **`views` is part of the contract.** An extension ships parts for several views, and a root without a view of a name leaves that part out: one extension works in hosts with different views.
- **`syntax` is the document's.** It changes what the text means, so it belongs to the document wherever it is shown; everything else changes one running system. A document that is in no root gets the syntax with `applyExtensions(document)` from `@bonsai/extension`: it loads the modules the document declares at that moment and registers the syntax their manifests declare. Nothing else of a manifest applies and no code of the extension is called. Creating a document loads nothing.

### Resources and location

A document refers to things outside its text: the modules of its extensions, stylesheets, the targets of its relative links. Two members of the document answer where they are and how they are fetched.

- **`location`** is the URL the text was loaded from. Relative links, stylesheets and extensions resolve against it; text written here has none, and they resolve against the page. `load({ text, location })` replaces both in one step, so they can't get out of step.
- **`resources`** is how the document gets what it refers to: `fetchText(url)`, `importModule(url)`, `importCode(code)`. `fetchText` takes a time limit, `timeoutMs`: the resources own the timer and fail with the structured error `fetch-timeout`, so a headless agent gets the same timeout as a page. The default, `platformResources`, is the platform's `fetch` and `import()`. Everything following the document uses the same one: the root's extension loader, the preview's stylesheets, a headless `applyExtensions(document)`. A host or a test replaces it in one place, `createDocument({ resources })`, to cache, restrict or fake.

Shorthand URLs (`gist:…`, `jsdelivr:…`) are core's: `resolveUrl(url, base)` expands one and resolves a relative URL, wherever bonsai loads a URL.

## Layers

The packages form three groups. Dependencies only point downward.

```plaintext
  ┌──────────────────────────────────────────────────────────┐
  │ app        bonsai.md, the bracket: creates the document, │
  │            an editor and a preview, lays them out (view  │
  │            mode), assembles the root; URL, session,      │
  │            sharing, math, diagrams, code highlighting    │
  ├────────────────────────────┬─────────────────────────────┤
  │ @bonsai/editor             │ @bonsai/preview             │  the concrete views,
  │                            │                             │  unaware of each other
  ╞════════════════════════════╧═════════════════════════════╡
  │ @bonsai/extension   createRoot, the extension manifest   │
  │                     and loader, applyExtensions          │
  ├──────────────────────────────────────────────────────────┤  the framework
  │ @bonsai/view        createViewHost: what every view      │
  │                     shares                               │
  ├──────────────────────────────────────────────────────────┤
  │ @bonsai/core        createDocument, parser, syntax,      │  no DOM
  │                     ownership, resources, errors         │
  └──────────────────────────────────────────────────────────┘
```

- **core**, **view** and **extension** are the framework: the document, what every view is built on, and the root with its extensions. None of them knows the editor or the preview.
  - **core** has no DOM, so documents run headless: on a server, in tests or in an agent.
  - **view** provides `createViewHost`. Every view is built on it, the built-in ones and yours, so ownership and lifecycle behave the same everywhere.
  - **extension** provides `createRoot` and loads extensions. It depends on core and view only: a root takes any views.
- **editor** and **preview** are the concrete views, two among many. Neither depends on the other or on the root.
- **app** is the bracket around them, bonsai.md: it creates the document, an editor and a preview, lays them out, and passes them to a root with its own features as root parts. The view mode (editor, split, preview) and its layout are the app's, not the framework's. It owns no content logic.

## Wiring a system

Building a system takes three steps: create a document, create views on it and install parts.

```ts
import { createDocument, type BonsaiDocument, type View } from '@bonsai/core';
import { createViewHost } from '@bonsai/view';

// 1. the document
const doc = createDocument({ text: '# Hello' });

// 2. a view: render from the document, re-render on change
function createWordCount(element: HTMLElement, source: BonsaiDocument): View {
    const render = () => { element.textContent = `${source.text.split(/\s+/).filter(Boolean).length} words`; };
    const host = createViewHost<View>(element, source, {
        name: 'words',
        members: () => ({
            reveal: () => {},
            visibleRange: () => ({ from: 0, to: source.text.length }),
            scrollAnchors: () => [],
        }),
    });
    host.add(source.on('change', render));
    render();
    return host.view;
}
const counter = createWordCount(document.querySelector<HTMLElement>('#word-count')!, doc);

// 3. parts: features, installed and removed at any time
const uninstall = counter.use(today);
```

An agent uses the same API through a scope of its own:

```ts
const agent = counter.scope('agent:proofreader');
agent.commands.list();                                      // what it can do in this view
agent.document.edit({ from: 2, to: 7, insert: 'Bonsai' });  // owner: 'agent:proofreader'
agent.dispose();                                            // everything it added is gone
```

A **root** takes what you built and makes it one thing on one element: the document, the views, each known by its name, root parts, then the extensions.

```ts
import { createRoot } from '@bonsai/extension';

const element = document.querySelector<HTMLElement>('#bonsai')!;
const words = createWordCount(element.appendChild(document.createElement('output')), doc);

const root = createRoot(element, {
    document: doc,
    views: [words],
    parts: [(host) => {
        host.commands.register({ id: 'text.clear', description: 'Empties the document.', run: () => host.document.load({ text: '' }) });
        host.keys.bind('cmd shift backspace', 'text.clear');
    }],
});

root.manifest();                  // [{ target: 'root', id: 'text.clear', … }]
root.run('root', 'text.clear');   // a command of the root
root.views.words.use(today);
root.run('words', 'insert.date'); // a command of a view, by the view's name
```

Extensions declared in the page or in the document are loaded after the root parts, each with its own scope. Agents find a root as `element.bonsai`. **bonsai.md** is such a root: its views are named `editor` and `preview`, and its own features, the view mode among them, are root parts. In its page, `document.querySelector('bonsai-root').bonsai`.

## How information flows

### The edit loop

All changes take the same path, whoever makes them.

```plaintext
  user typing ───┐
  agent ─────────┤
  part ──────────┼──▶ document.edit(changes, { selection?, undo? })
  widget.write ──┤         │
  undo / redo ───┤         │
  load ──────────┘         ├─ ask the checks of `refuse`: a reason refuses the edit
                           ├─ record an undo step (or merge with the last one)
                           ├─ move the tracked ranges with the text
                           ├─ replace the text
                           ▼
            'change' { text, changes, author, owner, kind, selection? }
                           │
          ┌────────────────┼────────────────┐
          ▼                ▼                ▼
     each view       parts, agents    widgets, extensions
  re-renders from    react, can skip   follow their fence
  text and tree      their own edits
```

- **Edits go in, events come out.** No one patches a view directly. A view's own DOM is a rendering target and is rebuilt from the document.
- **Every change says who and what kind.** `owner` is whose code made it: the owner of the scope that edited, `'user'` unscoped. `author` is who it was made for, the owner unless the edit names another (`edit(changes, { author })`): a sync adapter edits for the remote user. `kind` is `'edit'`, `'undo'`, `'redo'` or `'load'`. An agent can ignore its own changes, and a view can tell typing from programmatic edits.
- **An edit can be refused.** `refuse(check)` registers a check that runs before an edit, an undo, a redo or a load applies. When it returns a reason, the call throws an error with the code `edit-refused` carrying that reason, and the text stays as it was. A check that throws refuses the edit too, and is reported as its owner's `error`.
- **A document is read-only through `refuse`.** A load asks the checks also when it changes only the location, as a pending edit of kind `'load'` without changes. So a check that returns a reason for everything keeps text and location as they are, and one that lets a single owner through leaves the document to that owner.
- **Places follow the text.** `track(range)` is the one way to keep a place through edits: the document moves the range with every change, and the range can ask to be dropped instead once its text is edited (`dropOnEdit`), as a spelling mark does.
- **Events arrive in order.** An edit made inside a `change` handler changes the text at once, and its event waits until the current one has reached every handler.
- **`selection` is a request.** An edit that passes one asks views to place and reveal it. An edit without one leaves the user's caret where it was, so an agent doesn't steal the cursor.
- **The tree is parsed lazily, once per text version**, and shared by every view that reads it.

### Commands

```plaintext
  key ──▶ binding ──┐
  agent ────────────┼──▶ target.commands.run(id, args) ──▶ check args ──▶ run ──▶ usually document.edit
  button ───────────┘
```

Keys, agents and UI are just entry points. The capability lives in the command, so each action has exactly one implementation. The target is the view or root the command is registered on; whoever runs it names the target by where it calls, through a root with `root.run(target, id, args)`. A widget or view item that offers an action runs a command of the view or root it was registered on.

### Registry changes

Registering or removing syntax fires `syntax`, and every view renders again. Registering or removing a widget kind on a view renders that view again. No restart, no reload.

### Domain events

A domain event says that something happened at application level and may have had side effects: the text changed, an edit was refused, a command ran, an extension became active, a resource was fetched, the selection moved. Every such event can be a trigger for an agent.

```plaintext
  document ── change, refused edit, syntax, error, resources ──┐
  each view ── commands, widgets, items, selection, lifetime ──┼──▶ document.observe(handler)
  root ─────── commands, extensions, lifetime ─────────────────┘      { type, source, owner?, detail }
```

- **One stream per document.** `document.observe(handler)` hears the events of the document and of everything built on it. The views and the root publish into the stream of their document, so an agent holding only the document hears what happens in a view it never saw. A headless document has the same stream: the events of the document, and of the extensions `applyExtensions` loads for it.
- **An event is data.** `type` is dotted lowercase with the area first (`document.change`, `command.ran`, `extension.active`), `source` says where it happened (`'document'`, `'root'`, or the name the view was created with), `owner` whose code caused it where that is known, and `detail` what happened.
- **Not emitted: anything low-level.** Rendering, DOM patching, key dispatch and DOM queries are no events. The stream says what happened, not how a view showed it.
- **Commands need no events of their own.** Every action a user can trigger is a command, so `command.ran` covers sharing, clearing, the view mode and whatever an extension adds.
- **A filter decides what can be observed at all.** `createDocument({ events: { allow, deny } })` names types (`'view.selection'`) or whole areas (`'resource.*'`). Selection changes are part of the stream, and resource events carry URLs; a host that doesn't want them observed excludes them there. An observer narrows what it hears itself with a filter of its own, `observe(handler, { allow, deny })`, never beyond the document's.
- **Parts and extensions publish their own.** `document.publish(type, detail)` publishes an event with the owner of the scope it is called through, a part through the document it is given; its `source` is the host that document belongs to: the view's name, `'root'`, or `'document'` for a document reached directly. The type starts with an area of its own (`proofread.done`); the areas of bonsai's events (`document`, `command`, `view`, …) are reserved.

The `on` events of the document, the views and the root stay what code wires itself to: a view follows `change`, a part listens to `error`. `observe` is the one place to hear everything. The types and their details are listed in [embedding-bonsai.md](embedding-bonsai.md#311-domain-events).

### Errors

Every error bonsai throws or reports has the same shape, written for an agent to act on. It is an `Error` named `BonsaiError` with:

| field | meaning |
|---|---|
| `code` | a stable kebab-case name of the failure (`command-unknown`, `edit-refused`), the same whatever the wording |
| `reason` | what happened, starting with where |
| `fixes` | what to do about it, each a complete instruction; any one is enough |
| `recoverable` | whether one of `fixes` makes the same intent succeed |
| `owner` | whose code failed, when bonsai called code of an owner |
| `cause` | what was thrown underneath |

Not recoverable are the use of something that is gone, a broken invariant of bonsai and a missing platform feature: no fix makes the same call succeed. Everything else is recoverable, and its `fixes` say how.

Errors reach you on two paths. A call you made that can't do what you asked throws to you. Code of an owner that bonsai called later is isolated:

```plaintext
  owner's code throws (handler, hook, rule, widget, cleanup, async part)
        ──▶ document 'error' { owner, error }   (console if no one listens)
        ──▶ bonsai carries on with a safe fallback
```

The `error` event always carries a `BonsaiError`. What the owner's code threw is wrapped as `owner-code-threw` with the thrown value in `cause`; an error of bonsai passes through with the owner set. A faulty extension can't take the document down, and every error names whose code failed. A cleanup that throws while a scope is disposed or a view destroyed is reported the same way, and the cleanups after it still run.

A part that fails is handled by when it fails:

- **It throws synchronously while `use` installs it:** the error goes straight back to the caller, and the part's registrations are undone.
- **Its promise rejects later:** the error is reported and the part keeps what it registered. Its failure may be recoverable, such as a download that can be retried, so whoever installed it decides whether to run it again or remove it with the `Dispose` from `use`.

## Lifecycle

### Startup

```plaintext
  createDocument
      │
      ▼
  create each view ──▶ its parts run ──▶ the view follows the document
      │
      ▼
  createRoot(element, { document, views })
      │
      ▼
  root parts run (with every view available)
      │
      ▼
  extensions load (async): per extension, what its manifest
  declares is registered, then its `activate` is called
```

A view's parts see their own view and the document, no other view. Root parts and extensions see them all. A manifest's `views` parts are view parts: each sees the view it is installed on.

`document.load` at run time is one change like any other: views render the new text, and the root reads the declarations of the loaded content at once. Declarations a user types install after a pause.

### Running

Nothing is frozen after startup. Parts, scopes, commands, widgets, syntax and views can be added and removed at any moment, in any order. Async parts are safe: if a part is removed while it is still awaiting, whatever it registers afterwards is undone right away.

### Teardown

```plaintext
  scope.dispose()  ──▶ the owner's registrations, newest first; the scope stays dead
  view.destroy()   ──▶ 'destroy' handlers ──▶ its parts and scopes ──▶ its own cleanups ──▶ stops following
  root.destroy()   ──▶ 'destroy' handlers ──▶ root parts and extensions ──▶ every view ──▶ the element is freed
```

A root destroys the views it was given. Their elements stay: whoever created them removes them.

**A destroyed view or root throws on use.** After `view.destroy()` every call on the view, on its members (`commands`, `widgets`, `items`, …) and on its scopes throws `view-destroyed`; after `root.destroy()` every call on the root throws `root-destroyed`. Neither is recoverable: let go of it. What still works:

- `destroy()` itself, which does nothing the second time;
- `view.document` and `root.document`: a document outlives its views and its root, and a new view or root is built on it. Listen through the document you created: the `document` of a view or root is scoped like it, so it still reads and edits, and what is registered through it is removed at once;
- `root.views` and `root.element`;
- a scope's `add` and `dispose`: code cleaning up after itself never fails.

**A disposed scope stays silent.** Disposing a scope is not destroying its host: the view or root lives on, so a call through the disposed scope doesn't throw, and what it registers is removed at once. An extension that was removed and still runs past an `await` leaves nothing behind and is told nothing.

The document has no `destroy`. Its owners and views come and go, and it is collected once no one holds it. `applyExtensions` returns its own `dispose()`, which removes the syntax it registered.

An extension whose declaration goes while its module is still loading contributes nothing: an `import()` can't be aborted, so its result is dropped, and nothing of the module is read or called.

## A worked example: a composed document

An agent keeps one document per day with what it learned. It wants a second document showing only the memories tagged `#decision`, in date order, and it wants that document to be live in both directions: a change of a day shows up in it, and an edit of a decision there lands in the day it came from.

```plaintext
  2026-12-14 ─┐  on('change')                       ┌─ track: each excerpt followed in the composed text
  2026-12-15 ─┼──────────────▶  decisions  ─────────┼─ refuse: headings and gaps between excerpts
  2026-12-16 ─┘  ◀──────────────────────────────────┘
                 edit(changes, { author }) into the source of the excerpt
```

This needs no new primitive. The composed document is a normal document, and the [compose example](../examples/compose/compose.md) keeps it composed with four things every document has:

| what the composition needs | what gives it |
|---|---|
| compose again when a source changes | `on('change')` of every source |
| find the excerpt an edit of the composed text belongs to | `track`: one tracked range per excerpt, growing at its edges, moved by the document with every edit |
| make that edit in the source, for whoever made it | `edit(changes, { author })` through a scope: the source's change says `owner: 'compose'`, `author: 'agent:planner'` |
| keep text that has no source from being edited | `refuse`: an edit outside the excerpts and a load are refused with a reason, the composition's own edits pass |

Because the result is a document, everything else comes for free: any view shows it, an agent reads and edits it, its changes carry owner and author, a refused edit is a structured error naming who refused and why. It runs headless, without a view and without a DOM.

What it doesn't solve:

- **Undo doesn't span documents.** Each document has its own history. Undoing in the composed document restores its text, and the composition carries that back to the source as a new edit there; the source's history knows nothing of the composed one's.
- **An edit across two excerpts is refused**, and so is an edit in generated text, a heading or the space between excerpts: every change must lie inside one excerpt. One edit may hold several changes, each in an excerpt of its own, also of different sources.

## Design rules

| rule | why |
|---|---|
| The text is the single source of truth | Saving, sharing, undo and agents only need a string; views can't drift from it |
| Every change of the text is one event | One path for undo, authorship, tracked ranges and views, whoever edits or loads |
| Every registration returns `Dispose` and belongs to an owner | Features and agents can be removed cleanly at any time, and errors name their source |
| A disposed scope stays disposed | Async code that outlives its owner can't leave anything behind |
| Actions are commands | People, agents and buttons share one implementation, and agents get a manifest |
| What happens at application level is a domain event on one stream | Every event can be a trigger for an agent, also on a headless document |
| A command is registered on what it acts on | Whoever runs it names the target; two editors never compete for an id |
| The document knows no view | The model runs alone; views, roots and agents come and go around it |
| A root takes its document and views as instances | The framework stays free of the editor and the preview; an embedder without extensions needs no root |
| An extension declares before it runs | What it contributes can be read and registered before any of its functions is called |
| The document knows where it came from and how to fetch | One base for relative URLs and one place to replace loading, for views, extensions and headless use |
| Every error is structured | An agent reads a code and fixes, not a sentence |
| Interpretation lives in the document, presentation in the views | Views never re-parse; a new view doesn't change the kernel |
| Content state goes in the text; other state stays out | Widgets save in their fence; tabs, playback positions and view items don't add undo steps |
| The kernel has no DOM | Documents run headless for agents, servers and tests |
| Web platform first | Plain functions and objects, light DOM, CSS cascade layers, no framework |
| When in doubt, leave it out | A small, stable core that parts extend |

## Further reading

- [API overview](api.md): the public exports, grouped by task
- [Embedding bonsai](embedding-bonsai.md): the full reference with examples and pitfalls
- [Security](security.md): rendering untrusted documents

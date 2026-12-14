---
description: "The concepts bonsai is built on (document, views, parts, scopes, commands, widgets), how they are wired, how information flows and how they live and die."
bonsai:
  extensions:
    - fullscreen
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
7. [Design rules](#design-rules)

## The big picture

**One document, many views, many owners.**

```plaintext
        owners: the user · parts · agents · extensions
                            │
                            │  edit, register, run commands
                            ▼
   ┌───────────────────────── document ─────────────────────────┐
   │  text   tree   history   commands   widgets   syntax       │
   └────────────────────────────────────────────────────────────┘
                            │
                            │  events: change, syntax, widgets, error
              ┌─────────────┼─────────────┐
              ▼             ▼             ▼
            view          view          view
          (editor)     (preview)    (your own)
```

Three ideas carry everything else:

1. **The text is the only source of truth.** Views don't hold content. They show the document's text and send changes back to it.
2. **Everything plugs in and out at any time.** Commands, widgets, syntax, key bindings, event handlers and whole views can be added while the user writes, and each one can be removed.
3. **Everything has an owner.** Each registration belongs to someone (the user, a part, an agent or an extension). Removing the owner removes everything it registered, and errors in its code are reported under its name.

## The primitives

| primitive | in one sentence |
|---|---|
| **Document** | holds the text and everything that interprets it; has no DOM |
| **View** | shows a document in an element |
| **Dispose** | the function that undoes a registration |
| **Scope** | a document or a view as seen by one owner |
| **Part** | a function that installs a feature into a document or a view |
| **Command** | a named action that people trigger by key and agents call by id |
| **Widget** | interactive UI for a fenced block of a given kind; the block holds its state |
| **View item** | interactive UI that isn't part of the content, placed in a slot a view offers |
| **Syntax** | rules that turn text into a tree |

### Document

The kernel. It holds:

- `text`: the content, a plain string
- `ast`: the text parsed into a tree, computed when read and cached per text version
- `history`: undo and redo
- `commands`, `widgets`, `syntax`: registries that others fill
- `views`: the views attached to it

`edit(changes)` is the only way to change the text. One call is one transaction, and every resulting change event says who made it (its `origin`).

The document doesn't touch the DOM. It runs the same in a browser, a worker or a test.

### View

A view shows a document in an HTML element. Every view has the same basic shape:

| member | purpose |
|---|---|
| `element`, `document` | where it renders and what it shows |
| `reveal(offset)`, `visibleRange()`, `scrollAnchors()` | where the text is on screen, used for scroll sync and by agents |
| `widgets`, `items` | the interactive UI it hosts |
| `use`, `scope`, `on('destroy')`, `destroy()` | the extension and lifecycle members shared by all views |

Each view adds its own members on top: an editor has a selection and key bindings, and a preview has render hooks. Views don't know about each other. They only know the document.

### Dispose, Scope, Part: the extension model

These three primitives make bonsai extensible. Everything else is built on them.

**Dispose.** Every registration returns a `Dispose`, a function that undoes it. Calling it twice does nothing.

```ts
const off = doc.on('change', handler);
off();
```

**Scope.** `doc.scope(owner)` and `view.scope(owner)` return the same API, bound to one owner:

- Whatever you register through it belongs to `owner`.
- Edits through it carry `owner` as their origin.
- `add(dispose)` adds cleanups for things outside bonsai, such as timers, workers or page listeners.
- `dispose()` removes everything at once, newest first. It's final: anything registered later through the same scope is removed immediately.

**Part.** A part is a function `(host) => void | Promise<void>` installed with `use(part)`. The host it receives is a fresh scope, so everything the part registers is removed when the part is removed, including registrations made after an `await`.

```ts
import type { BonsaiDocument, Part } from '@bonsai/core';

const today: Part<BonsaiDocument> = (doc) => {
    doc.commands.register({
        id: 'insert.date',
        description: "Inserts today's date at the start.",
        run: () => doc.edit({ from: 0, to: 0, insert: new Date().toISOString().slice(0, 10) }),
    });
};

const uninstall = doc.use(today);
```

A feature is a part. A plugin is a part. An extension loaded from a URL is a part. An agent session is a scope.

### Command

A command is a capability with an id, a one-line description and a JSON schema for its arguments.

- **People** trigger it through a key bound to its id.
- **Agents** call it with `commands.run(id, args)`, and `commands.list()` gives them a ready-made tool manifest.
- **UI** (buttons, menus) runs commands rather than doing the work itself.

A command can be registered once per view. `run` then picks the view the user focused last. `undo` and `redo` are built in.

### Widget

A widget turns a fenced block of a given kind (```` ```chart ````) into live UI.

- **The fence's content is the widget's state.** It is saved, shared and undone with the document. `write(source)` replaces the content in one undo step.
- **A key keeps the widget's identity through edits.** Its DOM, focus and running work survive as text is typed around it.
- **`shared` holds per-fence state that isn't content**, such as an open tab or a playback position. It is kept in memory, shared across views and never saved.
- **Each view decides which kinds it shows.** A registered kind appears in every view that has opted in to it.

### View item

UI that isn't content, such as a toolbar button, a navigation entry or an agent's question. A view offers named slots, and an item is added to a slot, ordered among the others. Its state is never written to the text, and it goes away with the owner that added it.

**Rule of thumb:** if it should be saved with the document, it is a widget. If not, it is a view item.

### Syntax

Syntax tells the document how its text becomes a tree. Rules are registered on the document. Views read the tree and never parse text themselves. How a node looks is decided by each view, not by the syntax.

## Layers

The packages form a stack. Dependencies only point downward.

```plaintext
  ┌──────────────────────────────────────────────────────────┐
  │ app        composes a system: document, views, parts,    │
  │            page keys, extensions                         │
  ├────────────────────────────┬─────────────────────────────┤
  │ @bonsai/editor             │ @bonsai/preview             │  concrete views,
  │                            │                             │  unaware of each other
  ├────────────────────────────┴─────────────────────────────┤
  │ @bonsai/view    createViewHost: what every view shares   │  DOM
  ├──────────────────────────────────────────────────────────┤
  │ @bonsai/core    createDocument, parser, commands,        │  no DOM
  │                 widgets, ownership                       │
  └──────────────────────────────────────────────────────────┘
```

- **core** has no DOM, so documents run headless: on a server, in tests or in an agent.
- **view** provides `createViewHost`. Every view is built on it, the built-in ones and yours, so ownership and lifecycle behave the same everywhere.
- **editor** and **preview** are two views among many.
- **app** composes the lower layers. It owns no content logic.

## Wiring a system

Building a system takes three steps: create a document, attach views and install parts.

```ts
import { createDocument, type BonsaiDocument, type View } from '@bonsai/core';
import { createViewHost } from '@bonsai/view';

// 1. the document
const doc = createDocument({ text: '# Hello' });

// 2. a view: render from the document, re-render on change
function createWordCount(element: HTMLElement, source: BonsaiDocument): View {
    const render = () => { element.textContent = `${source.text.split(/\s+/).filter(Boolean).length} words`; };
    const host = createViewHost<View>(element, source, {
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
const uninstall = doc.use(today);
```

An agent uses the same API through a scope of its own:

```ts
const agent = doc.scope('agent:proofreader');
agent.commands.list();                             // what it can do
agent.edit({ from: 2, to: 7, insert: 'Bonsai' });  // origin: 'agent:proofreader'
agent.dispose();                                   // everything it added is gone
```

**bonsai.md** wires the same pieces into a *root*: one document, an editor, a preview, a view mode and page-wide keys on one page element. A root is itself a host: root parts receive the document and every view, scoped to them. Extensions declared in the page or in the document are loaded as root parts, each with its own scope. Agents find a root as `element.bonsai`.

## How information flows

### The edit loop

All changes take the same path, whoever makes them.

```plaintext
  user typing ───┐
  agent ─────────┤
  part ──────────┼──▶ document.edit(changes, { selection?, undo? })
  widget.write ──┤         │
  undo / redo ───┘         ├─ record an undo step (or merge with the last one)
                           ├─ keep widget keys aligned with the moved text
                           ├─ replace the text
                           ▼
                  'change' { text, changes, origin, selection? }
                           │
          ┌────────────────┼────────────────┐
          ▼                ▼                ▼
     each view       parts, agents    widgets, extensions
  re-renders from    react, can skip   follow their fence
  text and tree      their own origin
```

- **Edits go in, events come out.** No one patches a view directly. A view's own DOM is a rendering target and is rebuilt from the document.
- **`origin` says who made the edit.** It is `'user'`, `'undo'`, `'redo'` or the owner of the scope that edited. An agent can ignore its own changes, and a view can tell typing from programmatic edits.
- **`selection` is a request.** An edit that passes one asks views to place and reveal it. An edit without one leaves the user's caret where it was, so an agent doesn't steal the cursor.
- **The tree is parsed lazily, once per text version**, and shared by every view that reads it.

### Commands

```plaintext
  key ──▶ binding ──┐
  agent ────────────┼──▶ commands.run(id, args) ──▶ check args ──▶ run ──▶ usually document.edit
  button ───────────┘
```

Keys, agents and UI are just entry points. The capability lives in the command, so each action has exactly one implementation.

### Registry changes

Registering or removing syntax or a widget kind fires `syntax` or `widgets`, and views render again. No restart, no reload.

### Errors

```plaintext
  owner's code throws (handler, hook, rule, widget, async part)
        ──▶ document 'error' { owner, error }   (console if no one listens)
        ──▶ bonsai carries on with a safe fallback
```

A faulty extension can't take the document down, and every error names whose code failed. An error thrown synchronously while `use` installs a part is different: it goes straight back to the caller, and the part's registrations are undone.

## Lifecycle

### Startup

```plaintext
  createDocument
      │
      ▼
  create each view ──▶ its parts run ──▶ the view attaches to the document
      │
      ▼
  app parts run (with every view available)
      │
      ▼
  extensions load (async)
```

A view's parts run before the view attaches, so a part sees the other views already attached but not its own.

### Running

Nothing is frozen after startup. Parts, scopes, commands, widgets, syntax and views can be added and removed at any moment, in any order. Async parts are safe: if a part is removed while it is still awaiting, whatever it registers afterwards is undone right away.

### Teardown

```plaintext
  scope.dispose()  ──▶ the owner's registrations, newest first; the scope stays dead
  view.destroy()   ──▶ 'destroy' handlers ──▶ its parts and scopes ──▶ its own cleanups ──▶ detach
  root.destroy()   ──▶ root parts and extensions ──▶ every view ──▶ the element is freed
```

The document has no `destroy`. Its owners and views come and go, and it is collected once no one holds it.

## Design rules

| rule | why |
|---|---|
| The text is the single source of truth | Saving, sharing, undo and agents only need a string; views can't drift from it |
| `edit` is the only way to change the text | One path for undo, origin, widget keys and events, whoever edits |
| Every registration returns `Dispose` and belongs to an owner | Features and agents can be removed cleanly at any time, and errors name their source |
| A disposed scope stays disposed | Async code that outlives its owner can't leave anything behind |
| Actions are commands | People, agents and buttons share one implementation, and agents get a manifest |
| Interpretation lives in the document, presentation in the views | Views never re-parse; a new view doesn't change the kernel |
| Content state goes in the text; other state stays out | Widgets save in their fence; tabs, playback positions and view items don't add undo steps |
| The kernel has no DOM | Documents run headless for agents, servers and tests |
| Web platform first | Plain functions and objects, light DOM, CSS cascade layers, no framework |
| When in doubt, leave it out | A small, stable core that parts extend |

## Further reading

- [API overview](api.md): the public exports, grouped by task
- [Embedding bonsai](embedding-bonsai.md): the full reference with examples and pitfalls
- [Security](security.md): rendering untrusted documents

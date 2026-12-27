---
name: write-extension
description: Write a bonsai extension: a module exporting a manifest, a stylesheet or a document snippet that changes a running root, its views, styles or commands, as in bonsai.md. Triggers: extend bonsai.md, slide deck, theme, `<bonsai-extension>`, extension manifest, front matter extensions.
---

## Declare
- in a document → `<bonsai-extension src="https://…/extension.js"></bonsai-extension>`, or inline: `<bonsai-extension>` with one `<script type="module">`, `<style>`, `<link rel="stylesheet" href>` children
- in a document's front matter → only `src`, same resolving and shorthands (`gist:`, `jsdelivr:`); attributes, inline code, inline styles → `<bonsai-extension>`; YAML subset: https://bonsai.md/docs/markdown.md
  ```yaml
  ---
  bonsai:
    extensions:
    - https://…/extension.js
  ---
  ```
- `src` → a module default-exporting a manifest, or a stylesheet: text without a default export is CSS, `url()` against the `src`
- in the page → `<bonsai-extension>` as a child of the root element (bonsai.md: `<bonsai-root>`), with `src` or its children wrapped in one `<template>`: the browser runs and applies anything outside it
- in a document → the `<template>` is optional, the same declaration works in both
- no blank line inside a declaration: markdown ends the HTML there; longer code → `src`
- relative `src` and `<link href>` → resolve against the document's location (`document.location`, the URL it was loaded from), without one and in the page against the page's
- gist → `src="gist:[<user>/]<id>[@<revision>]/<file>"`, the file required, pinned with the full 40-character revision hash; also in `href`: https://bonsai.md/docs/url-api.md#shorthand-urls
- npm package → `src="jsdelivr:[@<scope>/]<package>[@<version>]"`, its default file (`jsdelivr` in `package.json`, else `main` or `exports`): one self-contained ES module, `@bonsai/*` left as imports, CSS inline as `{ css }`, no relative imports or `href`; several files → with `/<path>`; `/+esm` → never with `@bonsai/*` imports; GitHub repository → `jsdelivr:gh/<user>/<repo>[@<version>]/<path>`; name a version, the latest is cached for days
- imports inside an inline script → absolute URLs: it runs from a blob URL
- attributes other than `src` → `attributes` of `activate`, strings
- a child that is none of the three, a child outside the `<template>` in the page, a wrong or unknown key under `bonsai:` → left out, reported once as `document.on('error')` with owner `user`: `declaration-child-ignored`, `front-matter-invalid`

## Manifest
```js
export default {
    name: 'Deck',
    syntax: [/* each a `Syntax`: write-part skill */],
    grammars: [/* each a `Grammar`: Grammar below */],
    styles: [{ href: 'deck.css' }, { css: '.bonsai-preview hr { break-after: page; }' }],
    widgets: [/* each a `Widget`: write-widget skill */],
    commands: [{ id: 'deck.next', description: 'Shows the next slide.', run: () => {} }],
    views: {
        editor: (editor) => {
            editor.commands.register({ id: 'deck.insertSlide', description: 'Inserts a slide break at the caret.', run: () => {} });
            editor.keys.bind('cmd shift enter', 'deck.insertSlide');
        },
        preview: (preview) => { preview.transform((fragment) => { /* change the parsed HTML of every render */ }); },
    },
    activate(root, attributes) {
        root.keys.bind('cmd shift j', 'deck.next');
        root.add(() => { /* undo what bonsai doesn't own */ });
    },
};
```
- the module's default export = a manifest, a plain object; every key optional, an unknown key fails the extension
- bonsai calls the extension before the extension calls bonsai: what the manifest declares is registered first, in the order below, then `activate` runs and can count on all of it

| key | value | bonsai does |
|---|---|---|
| `name` | string | what the extension is called, for people and lists |
| `syntax` | `Syntax[]` | registers each on the document; the only key applied to a document without a root: `applyExtensions`, embed-bonsai skill |
| `grammars` | `Grammar[]` | registers each on the root: bonsai.md highlights the fences of its languages in both views |
| `styles` | `{ css }` or `{ href }`, each | scopes each to the root element; relative `href` → against the extension's `src` |
| `widgets` | `Widget[]` | registers each on every view of the root |
| `commands` | `Command[]` | registers each on the root, target `'root'` |
| `views` | `{ <view name>: part }` | installs each part on the root's view of that name, the view scoped to the extension; no view of that name → the part is left out |
| `activate` | `(root, attributes) => void \| Promise<void>` | calls it last: `root` the root scoped to the extension, `attributes` the declaration's |

- declare what can be declared; `activate` only for the rest: page keys (`root.keys.bind(binding, id, args?)`), styles computed from `attributes`, listeners, work across views
- a view's command, key, transform, render hook → that view's part under `views`, write-part skill; bonsai.md's views: `editor`, `preview`; a part for a view another host has and this one lacks costs nothing
- tell observers something happened that no command says → `root.document.publish('deck.shown', { slide })` in `activate`, `view.document.publish` in a view part: `type` dotted lowercase, the extension's own area first (`event-type-invalid`), never one of bonsai's (`document`, `syntax`, `command`, `resource`, `view`, `widget`, `item`, `root`, `grammar`, `extension`: `event-type-reserved`); `detail` plain data; the event carries the extension's owner, its `source` is `'root'` through `root.document`, the view's name through `view.document`; heard with `root.document.observe(handler, { allow: ['deck.*'] })`
- in `activate`, views by name → `root.views.editor`, `root.views.preview`; never assume one exists in a host other than bonsai.md
- everything declared and everything registered through `root` and the view parts goes away when the declaration does; anything outside bonsai → `root.add(dispose)`, in a view part `view.add(dispose)`
- a default export that is a function, a named export `syntax` → no longer an extension: `manifest-invalid`, move the function to `activate` and the syntax to the manifest's `syntax`
- register first, load libraries lazily afterwards: the extension is `active` once the declared is registered and `activate` ran up to its first `await`
- async work → `activate` returns the promise; when it rejects, the extension stays `active` with the `error` and keeps what it registered; handle what the extension can recover from itself
- nothing runs an extension again: to retry, remove its declaration and add it again
- declaration removed while the extension still runs (past an `await` in `activate` or a view part, in a timer) → its scope is disposed and stays silent: calls on its `root` and views don't throw, what they register is removed at once; nothing tells the extension, so collect timers and workers with `root.add(dispose)`
- root destroyed → calls on `root` throw `root-destroyed`, on its views `view-destroyed`, both not recoverable: stop; `root.add`, `root.dispose` and `root.document` don't throw, what is registered through `root.document` then is undone at once
- declaration removed while the module loads → the module still arrives (an `import()` can't be aborted), nothing of it is read or called: no side effects at the module's top level
- a host serving code as text (gists) → imported from its text: no relative imports, `import.meta.url` is `blob:`; one file, or absolute imports
- packages → `import { formatBinding } from '@bonsai/view'`, also `@bonsai/core`, `@bonsai/editor`, `@bonsai/preview`, `@bonsai/extension`: the instances the page runs
- never keep state on `window` against reloading: a changed declaration uninstalls, then installs again
- preview markup → `preview.transform` in the preview's part, behavior → listeners on `preview.element` with `preview.add`, never DOM changes after `render`: write-part skill
- transform reads state that changes later (async answer, setting) → `preview.update()` when it changes

## Grammar
- highlight a fence language → `grammars: [{ languages: ['recipe'], rules }]`, data only: no library, no CSS, no part per view, never `editor.nodes.code` in bonsai.md (`highlight-registered`)
- rule → `{ token?, match }` or a range `{ token?, begin, end, rules? }`, expressions `RegExp`; the leftmost match wins, at one position the first rule: special before general
- `token` → `keyword`, `string`, `number`, `title` (function, class), `type` (type, attribute, variable), `comment`: the theme's color; operators, punctuation, names → no `token`
- word that only looks like a keyword inside a longer name → `{ token: 'keyword', match: /is(?!\w)/ }`, then `{ match: /\w+/ }` without a token taking whole names
- range → over lines, unclosed to the end of the code, only its `rules` match inside, before its `end`: escaped quote → `rules: [{ match: /\\./ }]`; string ending with its line → `end: /"|$/`
- flags → `m` and `u` always apply, any other is refused: `[sS]elect` for `i`, `[^]` for `.` over lines; valid under `u`: no needless escapes (`\-`)
- `match`, `begin` → at least one character or a lookahead, `\w+` not `\w*`
- no cycles in `rules`, no embedded languages
- language bonsai.md highlights already → the extension's grammar wins; one another extension has → `grammar-registered`, the extension fails
- complete example: https://bonsai.md/docs/embedding-bonsai.md#95-grammars-for-fenced-code

## Style
- CSS can express it (`:hover`, `:has()`, transitions, scroll-driven animations) → styles only, no module: `src` of a CSS file, or a declaration with `<style>` children
- the extension's own stylesheet → `styles: [{ href: 'extension.css' }]` in the manifest, relative to its `src`, the declaration stays one `src`; CSS text → `{ css }`; computed at run time → `root.styles.register` in `activate`
- `<style>` and `<link rel="stylesheet">` children → a styles-only extension, or a document restyling an extension
- every style → scoped to the root with `@scope`, in the cascade layer `bonsai.document`: beats the views' and the widgets' CSS whatever the specificity, in registration order, removed with the extension; a failed `href` → `document.on('error')`
- a widget's look → `styles` of the widget, write-widget skill
- inside `@scope` selectors match within the root: `.bonsai-preview h1`, `:scope` for the root itself; never `:root`, `body`, `@import`
- contract of every root → `--bonsai-*` properties, `.bonsai-editor`, `.bonsai-preview`, the root's `extensions` attribute, `bonsai-widget[kind]`, `data-source-line`, `::highlight(name)`; bonsai.md adds `.paper`, `.preview`, their `::after` scroll-past-end spacer (`height`), the root's `mode` attribute (`:scope[mode="split"]`), heading ids; everything else is private
- a `<link>` host sends CORS headers, `url()` inside resolves against the stylesheet

## Check
- `root.extensions.list()`: `owner`, `from`, `src`, `state`, `error`; `loading` → being fetched, `active` → started, `failed` → contributed nothing (didn't load, wrong manifest, threw while starting)
- `root.extensions.ready` → no extension is `loading`; changes with `root.on('extensions')`, never await it: race it with a timeout, the text is usable at once
- the root element's `extensions` attribute → `loading`, else `failed` when one failed or rejected, else `active`; absent without extensions
- every failure → `document.on('error')` with owner `extension:<src or inline>`, a structured error: read `error.code` and `error.fixes`, not the message

| `code` | what happened |
|---|---|
| `manifest-invalid` | the default export is no manifest: a function, no object, an unknown key, a key of the wrong type |
| `grammar-invalid`, `grammar-registered` | cause of `extension-failed`: a wrong grammar, `reason` names the rule (`rules[1].match`); another grammar of the root has the language |
| `extension-not-loadable` | the `src` is neither a module with a default export nor a stylesheet with a rule, or imports neither as a module nor as code |
| `extension-failed` | it contributed nothing; the cause's `reason` and `fixes` are included |
| `extension-failed-late` | `activate` rejected after it started; it keeps what it registered |
| `extension-slow` | still loading after 10 s, reported once, and it goes on |

- remove the declaration → every syntax, command, key, widget, part, transform, listener and style of it is gone

---
name: write-extension
description: Write a bonsai.md extension: a module or a document snippet that changes the running page, its editor, preview, styles or commands. Triggers: extend bonsai.md, slide deck, theme, `<bonsai-extension>`, front matter extensions.
---

## Declare
- in a document → `<bonsai-extension src="https://…/extension.js"></bonsai-extension>`, or inline: `<bonsai-extension>` with one `<script type="module">`, `<style>`, `<link rel="stylesheet" href>` children
- in a document's front matter → only `src`, same resolving and `gist:`; attributes, inline code, inline styles → `<bonsai-extension>`; YAML subset: https://bonsai.md/docs/markdown.md
- `src` with CSS, no default export → the extension's stylesheet, `url()` against the `src`; `gist:<user>/<id>` without a filename works
  ```yaml
  ---
  bonsai:
    extensions:
    - https://…/extension.js
  ---
  ```
- in the page → `<bonsai-extension>` inside `<bonsai-root>`, with `src` or its children wrapped in one `<template>`: the browser runs and applies anything outside it
- in a document → the `<template>` is optional, the same declaration works in both
- no blank line inside a declaration: markdown ends the HTML there; longer code → `src`
- relative `src` and `<link href>` → resolve against the document's URL, in the page against the page's
- bonsai.md's own extensions → `src` a bare name, `[a-z][a-z0-9-]*` (`fullscreen`, `laserfocus`), served at `https://bonsai.md/extensions/<name>/`; a bare name not built in fails, a relative file without `.` → `./name`; list: https://bonsai.md/guide.md#extensions, contract: https://bonsai.md/docs/url-api.md#built-in-extensions
- gist → `src="gist:<user>/<id>[@<revision>]/<file>"`, pinned with the full 40-character revision hash; also in `href`: https://bonsai.md/docs/url-api.md#shorthand-urls
- imports inside an inline script → absolute URLs: it runs from a blob URL
- attributes other than `src` → the module's `attributes`, strings

## Module
```js
export default (bonsai, attributes) => {
    bonsai.preview.transform((fragment) => { /* change the parsed HTML of every render */ });
    bonsai.document.commands.register({ id: 'deck.next', description: 'Shows the next slide.', run: () => {} });
    bonsai.keys.bind('cmd shift j', 'deck.next');
    bonsai.styles.register({ href: 'deck.css' });
    bonsai.add(() => { /* undo what bonsai doesn't own */ });
};
```
- `bonsai` → the root scoped to the extension: everything through it goes away when the declaration does
- async setup → return the promise, the extension is `loading` until it settles
- a host serving code as text (gists) → imported from its text: no relative imports, `import.meta.url` is `blob:`; one file, or absolute imports
- packages → `import { formatBinding } from '@bonsai/view'`, also `@bonsai/core`, `@bonsai/editor`, `@bonsai/preview`: the instances the page runs
- never keep state on `window` against reloading: a changed declaration uninstalls, then installs again
- preview markup → `bonsai.preview.transform`, behavior → listeners on `bonsai.preview.element` with `bonsai.add`, never DOM changes after `render`: write-part skill
- transform reads state that changes later (async answer, setting) → `bonsai.preview.update()` when it changes

## Style
- CSS can express it (`:hover`, `:has()`, transitions, scroll-driven animations) → styles only, no module: `src` of a CSS file, or a declaration with `<style>` children
- the extension's own stylesheet → `bonsai.styles.register({ href: 'extension.css' })` in the module, relative to its `src`, the declaration stays one `src`; CSS text → `{ css }`
- `<style>` and `<link rel="stylesheet">` children → a styles-only extension, or a document restyling an extension
- every style → scoped to the root with `@scope`, in the cascade layer `bonsai.document`: beats bonsai.md's and the widgets' CSS whatever the specificity, in registration order, removed with the extension; a failed `href` → `bonsai.document.on('error')`
- a widget's look → `styles` in `widgets.register`, write-widget skill
- inside `@scope` selectors match within the root: `.bonsai-preview h1`, `:scope[mode="split"]` for the root itself; never `:root`, `body`, `@import`
- contract → `--bonsai-*` properties, `.bonsai-editor`, `.bonsai-preview`, `.paper`, `.preview`, their `::after` scroll-past-end spacer (`height`), the root's `mode` attribute, `bonsai-widget[kind]`, `data-source-line`, heading ids, `::highlight(name)`; everything else is private
- a `<link>` host sends CORS headers, `url()` inside resolves against the stylesheet

## Check
- `bonsai.extensions.list()`: `owner`, `from`, `src`, `state` `loading` | `active` | `failed`, `error`
- errors after install → `bonsai.document.on('error')` with owner `extension:<src or inline>`
- remove the declaration → every command, key, transform, listener and style of it is gone

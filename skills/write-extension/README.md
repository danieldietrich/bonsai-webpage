# write-extension

- Lives in `@bonsai/extension` because the loader belongs to the root, and the root lives there: the document and the views know nothing of it.
- Separate from write-part: an extension is parts delivered as a module, the skill covers only the delivery (declaration, manifest, styles, status) and sends the agent to write-part for the host APIs.
- The declaration is HTML in the document because a document is the unit people share: a slide deck travels with its text. The loader reads it from the AST, so the preview DOM and its render timing never decide what runs.
- A document may list extensions in its front matter instead: metadata stays in one hidden place. An item is only a `src`; anything more stays the element's, one place to describe it.
- Inline content in the page goes inside a `<template>`: the browser runs a page's `<script>` and applies its `<style>` itself, unscoped and outside the lifecycle, while template content is inert until the loader reads it. A customized built-in (`<template is="bonsai-extension">`) would say the same in one element, but Safari doesn't support customized built-ins.
- The default export is a manifest object, not a function: in preparation for bundling extensions, and because what is declared can be read and interpreted before any function is called. Bonsai calls the extension before the extension calls bonsai.
- The manifest declares parts per view (`views`): that makes them part of the contract, and an extension can ship parts for several views.
- Everything of an extension goes through one scope of the root, across the document and every view: the declaration disappearing must take back everything.
- The extension's own stylesheet resolves relative to its `src`, not with `import.meta.url`: a module from a host serving code as text (a gist) runs from a blob URL. One `src` declares the whole extension, its version pinned in one place. No `base` attribute on the declaration for the files around it.
- The rule on window state comes from the slide deck snippet, which guarded against loading twice instead of cleaning up.
- CSS before script: a look the browser derives from state it already tracks (hover, scroll position) needs no listener, no render and no cleanup, and keeps working while script is busy; a laser-focus reading mode needs only `:hover`, `:has()` and a scroll-driven animation.
- The scroll-past-end spacer joined the contract because a styles-only extension keyed to the scroll position (a reading band near the top) needs every block to reach that position, which only a taller spacer allows.
- A `src` without a default export is CSS: a front matter item is only a URL, GitHub serves every gist file as `text/plain`, while every extension module default-exports its manifest. The stylesheet-only `src` stays for now.
- `syntax` is the one key that applies without a root: syntax is the document's, so a document without a root parses as it does in a root with the declared syntax alone.
- The skill tells authors to keep a module's top level free of side effects: the `import()` of a removed extension can't be aborted, its result is dropped and nothing of it is read or called, and bonsai isolates extensions in no iframe or worker.
- The skill separates removal from destruction: a disposed scope stays silent, so a removed extension's root scope undoes at once what is registered through it, while a destroyed view or root throws on use and is not recoverable.

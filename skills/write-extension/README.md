# write-extension

- Lives in the app because extensions are a bonsai.md feature: the loader belongs to the root, the packages know nothing of it.
- Separate from write-part: an extension is a part delivered as a module, the skill covers only the delivery (declaration, module contract, styles, status) and sends the agent to write-part for the host APIs.
- The declaration is HTML in the document because a document is the unit people share: a slide deck travels with its text. The loader reads it from the AST, so the preview DOM and its render timing never decide what runs.
- A document may list extensions in its front matter instead: metadata stays in one hidden place. An item is only a `src`; anything more stays the element's, one place to describe it.
- Inline content in the page goes inside a `<template>`: the browser runs a page's `<script>` and applies its `<style>` itself, unscoped and outside the lifecycle, while template content is inert until the loader reads it. A customized built-in (`<template is="bonsai-extension">`) would say the same in one element, but Safari doesn't support customized built-ins.
- The module gets the root scoped to it, not a set of views: the declaration disappearing must take back everything, which only one scope across document, editor and preview can.
- The module registers its own stylesheet relative to its `src`, not with `import.meta.url`: a module from a host serving code as text (a gist) runs from a blob URL. One `src` declares the whole extension, its version pinned in one place. No `base` attribute on the declaration for the files around it (see the app README decisions).
- The rule on window state comes from the slide deck snippet, which guarded against loading twice instead of cleaning up.
- CSS before script: a look the browser derives from state it already tracks (hover, scroll position) needs no listener, no render and no cleanup, and keeps working while script is busy; a laser-focus reading mode needs only `:hover`, `:has()` and a scroll-driven animation.
- The scroll-past-end spacer joined the contract because a styles-only extension keyed to the scroll position (a reading band near the top) needs every block to reach that position, which only a taller spacer allows.
- A `src` without a default export is CSS: a front matter item is only a URL and a gist without a filename names no type, GitHub serves every gist file as `text/plain`, while every extension module default-exports its function.

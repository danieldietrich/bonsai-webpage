---
name: embed-bonsai
description: Embed bonsai's editor, preview or a headless document in a web page or app. Triggers: integrate editor or preview, wire views, process markdown without a view.
---

```ts
const doc = createDocument({ text, syntax: [...bonsaiSyntax, mentions] });
const editor = createEditor(editorElement, doc, { parts: [format({ bold: 'cmd b', italic: 'cmd i' }), softBreak, autoClose, autoIndent] });
const preview = createPreview(previewElement, doc, { parts: [mentionsPreview], delay: 200 });
```

- one document per text, views attach to it, never copy text between views
- syntax → `createDocument({ syntax })` or `document.syntax.register`, default `gfmSyntax` (CommonMark + GFM), bonsai's dialect (`$…$` math, footnotes, abbreviations) → `bonsaiSyntax`
- view parts → the factory's `parts` or `view.use`
- editor only → import nothing from `@bonsai/preview`
- headless (worker, server, CLI) → document only: `text`, `ast`, `edit`, `history`, `commands`; HTML → `renderPreviewHTML(document.ast)`
- preview renders after every change, `delay`: debounce in milliseconds while typing; hidden preview skips, `preview.update()` when shown; unchanged HTML leaves the DOM alone
- persist → `document.on('change', ({ text, changes }) => { if (changes.length > 0) save(text); })`
- show an offset → `view.reveal(offset)`, text on screen → `view.visibleRange()`
- sync scrolling between views → interpolate between both views' `scrollAnchors()`: `{ offset, top }` in the element's scroll content
- shortcut outside the editor → listen on the page, `document.commands.run(id)`
- teardown → `view.destroy()`, removes its parts, document outlives its views
- errors in parts after they are installed → `document.on('error', ({ owner, error }) => …)`, logged to the console when nobody listens
- math typesetting, diagrams, code highlighting → none built in, math and code show as source; a part with a library loaded by dynamic `import()`: preview render hooks on `inline-math`, `math-block`, `code-block:<language>`, editor `api.nodes.code`; bonsai.md's KaTeX, Mermaid and highlight.js parts as models: https://github.com/danieldietrich/bonsai/tree/main/packages/app/src/features
- styles → import `@bonsai/editor/editor.css`, `@bonsai/preview/preview.css`, define `--bonsai-color-text`, `-dimmed`, `-muted`, `-border`, `-link`, `-surface`, `--bonsai-font-serif`, `-sans`, `-mono`, no fallback exists
- untrusted documents → `sanitize` preview part: https://github.com/danieldietrich/bonsai/blob/main/examples/security/sanitize.ts
- custom behavior → write-part skill, interactive UI → write-widget skill, a new way to show the document → write-view skill
- full reference, theme and CSS contract → `https://bonsai.md/docs/embedding-bonsai.md`, exports by task → `https://bonsai.md/docs/api.md`

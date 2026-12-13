- preview part = `(preview) => void | Promise<void>`, `preview`: `PreviewAPI` scoped to the part, registers `preview.renderHooks(factory)`
- factory runs once per render, state across nodes (numbering, ids) → factory closure

| hook key in `nodes` | renders |
|---|---|
| node type | `heading`, `link`, … |
| syntax name | the syntax's `extension` nodes |
| `definition:<name>` | the syntax's definitions |
| `code-block:<language>` | fenced code by first word of the info string |

- nodes after the document → `finish(context)` beside `nodes`
- hook: `(node, context) => RenderNode | RenderNode[] | undefined`, `undefined` keeps the default, a throwing hook keeps it too
- wrap built-in rendering → `context.default()`
- output render nodes from `element(tag, attributes, children)`, no HTML strings
- block element → keep `data-source-line` from `context.default()`, scroll sync reads it
- change markup of every render (wrap, split, move, remove) → `preview.transform(fragment => …)`, never DOM changes after `render`; runs on every render; result from state outside the document (async answer) → `preview.update()` when it changes
- behavior on rendered elements → listen on `preview.element` and match `event.target.closest(…)`, never listeners in a transform: the patch keeps live nodes and drops yours
- measure after a render changed the DOM → `preview.on('render', …)`
- untrusted documents → `sanitize`: https://github.com/danieldietrich/bonsai/blob/main/examples/security/sanitize.ts
- interactive output → write-widget skill
- reference: https://github.com/danieldietrich/bonsai/blob/main/examples/references/preview.ts

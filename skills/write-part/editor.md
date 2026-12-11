- editor part = `(editor) => void | Promise<void>`, `editor`: `EditorAPI` scoped to the part

| need | API |
|---|---|
| look of extension nodes | `editor.nodes.attributes(name, node => attributes)`: `class`, `title`, `aria-*`, `data-*` |
| highlight fenced code | `editor.nodes.code((code, language) => runs)`: runs `{ text, classes }` joining to `code`, `undefined` = plain, a promise = render again when it settles |
| highlight ranges | `editor.decorations.set(name, ranges)`, style with `::highlight(<name>)` |
| change text | `editor.document.edit(changes, { selection, undo })` |
| read or move selection | `editor.selection.get()`, `set(range)`, `reveal()` |
| action on key | command + `editor.keys.bind('cmd b', id)`, arguments → `editor.keys.bind('cmd 1', id, { level: 1 })` |
| intercept typing | `editor.on('input', (event, selection) => handled)`, check `event.inputType` |
| other keys | `editor.on('keydown', (event) => handled)` |
| UI anchored to text | widget → write-widget skill |

- editor DOM → read only, block `textContent` = markdown source
- listeners → on `editor.element`, never `document`
- edit the user did not type → through `editor.scope(owner)`, no `selection`: the user's caret stays
- edits in quick succession as one undo step → same `undo` name
- `changes`: sorted, not overlapping, offsets into the text before the edit
- key binding: `cmd`, `ctrl`, `shift`, `alt` + key, never Alt/Option + letter
- reference: https://github.com/danieldietrich/bonsai/blob/main/examples/proofread.ts

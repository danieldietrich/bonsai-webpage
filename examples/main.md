# main.ts

An example on bonsai's public API, tested with the packages. A module it imports with `./` or `../` has its page beside this one.

```ts
import { bonsaiSyntax, createDocument } from '@bonsai/core';
import { createEditor, format, softBreak, autoClose, autoIndent, indentOutdent } from '@bonsai/editor';
import { createPreview } from '@bonsai/preview';
import { intent } from './intent';
import { createOutline } from './outline/outline';
import { proofread } from './proofread';
import { promptApiDecide } from './prompt-api';
import { references } from './references/syntax';
import { referencesEditor } from './references/editor';
import { referencesPreview } from './references/preview';
import { checkSpelling } from './spelling';
import { tabs } from './tabs/tabs';
import { commandButton, createToolbar } from './toolbar/toolbar';
import { translate } from './translate/translate';
import { createWidgetPanel } from './widget-panel/widget-panel';

const initialText = `# Teh demo

Any element with \`contenteditable\` can host the editor. Type here and the the preview follows, the outline above lists the headings.

## Writing

- lists continue on Return
- **bold** with ⌘B, math like $e^{i\\pi} = -1$

## Suggestions

Words in \`teh code\` stay unmarked, and we recieve suggestions without losing the caret.

In Chrome with its built-in model, type a backtick before foo(x) and pause: Tab wraps the code.

## References

References link in the preview: @danieldietrich wrote #177, fixed in 0080c87.

## Translation

In Chrome with its built-in model, pick a language below: the preview is translated, the source stays as written.

\`\`\`translate
\`\`\`

## Tabs

The tabs below show in the preview and in the widget panel at the bottom. Open a tab in one: the other follows, the document stays as written.

\`\`\`tabs
# Editor
Shows the markdown as you type it.

# Preview
Shows it rendered.
\`\`\`
`;

const repository = 'https://github.com/danieldietrich/bonsai';

// Chrome's built-in model when ready, else intents stay unproposed and Tab indents.
const model = promptApiDecide().catch(() => null);

// One document for editor and preview, the syntax: bonsai's dialect plus references.
const doc = createDocument({ text: initialText, syntax: [...bonsaiSyntax, references] });

const preview = createPreview(document.querySelector<HTMLElement>('#preview')!, doc, {
    parts: [
        // The `translate` fence's language picker, a widget the preview shows; the editor shows the fence.
        translate(),
        referencesPreview({
            resolve: (kind, value) => kind === 'mention' ? `https://github.com/${value}`
                : kind === 'issue' ? `${repository}/issues/${value}`
                    : `${repository}/commit/${value}`,
        }),
    ],
});

const editor = createEditor(document.querySelector<HTMLElement>('#editor')!, doc, {
    parts: [
        format({ bold: 'cmd b', italic: 'cmd i' }),
        softBreak,
        autoClose,
        autoIndent,
        // Before indentOutdent: Tab accepts a proposal first, else indents.
        intent({ decide: async (context, signal) => (await model)?.(context, signal) ?? null }),
        indentOutdent({ indent: 'tab', outdent: 'shift tab' }),
        referencesEditor,
        proofread({ check: (text) => checkSpelling(text), key: 'cmd shift enter' }),
    ],
});

// A widget is registered on the view showing it: the preview, and the widget panel below.
preview.widgets.register(tabs);

// A view of its own: the headings, a click reveals one in editor and preview.
createOutline(document.querySelector<HTMLElement>('#outline')!, doc, { reveal: [editor, preview] });

// A toolbar view offering a slot; its buttons are view items running the commands the keys run.
const toolbar = createToolbar(document.querySelector<HTMLElement>('#toolbar')!, doc);
for (const button of [
    commandButton({ label: 'Bold', target: editor, command: 'format.bold' }),
    commandButton({ label: 'Italic', target: editor, command: 'format.italic' }),
    commandButton({ label: 'Undo', target: editor, command: 'undo', order: 1 }),
    commandButton({ label: 'Redo', target: editor, command: 'redo', order: 1 }),
    commandButton({ label: 'Apply suggestions', target: editor, command: 'proofread.apply', order: 2 }),
]) toolbar.items.add(button);

// A view hosting widgets: the tabs again, their open tab shared with the preview's.
createWidgetPanel(document.querySelector<HTMLElement>('#widgets')!, doc, { widgets: [tabs] });
```

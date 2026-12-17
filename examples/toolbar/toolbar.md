# toolbar/toolbar.ts

An example on bonsai's public API, tested with the packages. A module it imports with `./` or `../` has its page beside this one.

```ts
/**
 * A toolbar as a view of its own: it shows nothing of the document and offers the slot `main`
 * to view items. `commandButton` is such an item, a button running a command of the view or root it is given,
 * so a key binding, an agent and the toolbar reach the same capability.
 */
import type { BonsaiDocument, Commands, Part, View, ViewItem } from '@bonsai/core';
import { createViewHost } from '@bonsai/view';

/** Root class of the toolbar element, styled in `style.css`. */
const TOOLBAR_CLASS = 'bonsai-toolbar';

export interface ToolbarOptions {
    parts?: readonly Part<View>[];
}

/** A toolbar in `element` for `document`, its items in the slot `main`. */
export function createToolbar(element: HTMLElement, document: BonsaiDocument, options: ToolbarOptions = {}): View {
    element.classList.add(TOOLBAR_CLASS);
    element.setAttribute('role', 'toolbar');
    const host = createViewHost<View>(element, document, {
        name: 'toolbar',
        parts: options.parts,
        slots: { main: element },
        members: () => ({
            reveal: () => {},
            // The toolbar shows no text.
            visibleRange: () => ({ from: 0, to: document.text.length }),
            scrollAnchors: () => [],
        }),
    });
    host.add(() => {
        element.classList.remove(TOOLBAR_CLASS);
        element.removeAttribute('role');
    });
    return host.view;
}

export interface CommandButton {
    readonly label: string;
    /** What the command acts on, a view or a root: the button runs the command there. */
    readonly target: { readonly commands: Commands };
    /** The id of the command of `target` the button runs. */
    readonly command: string;
    readonly args?: Readonly<Record<string, unknown>>;
    /** The slot, default `main`. */
    readonly slot?: string;
    readonly order?: number;
}

/** The button's look, in the widget layer: a document's or the page's styles beat it. */
const BUTTON_STYLES = `
button {
    font: inherit;
    color: inherit;
    background: transparent;
    border: 1px solid var(--bonsai-color-border);
    border-radius: 0.25rem;
    padding: 0.125rem 0.5rem;
    cursor: pointer;
}
`;

/** A view item: a button running `command` with `args`. */
export function commandButton({ label, target, command, args, slot = 'main', order }: CommandButton): ViewItem {
    return {
        slot,
        order,
        styles: BUTTON_STYLES,
        mount(root) {
            const button = root.ownerDocument.createElement('button');
            button.type = 'button';
            button.textContent = label;
            // Keeps the focus, and the selection a command acts on, in the editor.
            const keepFocus = (event: PointerEvent): void => event.preventDefault();
            const run = (): void => {
                target.commands.run(command, args);
            };
            button.addEventListener('pointerdown', keepFocus);
            button.addEventListener('click', run);
            root.append(button);
            return {
                dispose: () => {
                    button.removeEventListener('pointerdown', keepFocus);
                    button.removeEventListener('click', run);
                },
            };
        },
    };
}
```

# tabs/tabs.ts

An example on bonsai's public API, tested with the packages. A module it imports with `./` or `../` has its page beside this one.

```ts
/**
 * Tabs as a widget: the fence holds the tabs, a line `# Title` starting each, the lines below it
 * its text. Which tab is open is shared by the fence's instances in every view through
 * `context.shared`, but never saved: opening a tab in the preview opens it in a widget panel
 * too, and the document stays as written.
 */
import type { Widget } from '@bonsai/core';

interface Tab {
    readonly title: string;
    /** Paragraphs, separated by blank lines in the fence. */
    readonly paragraphs: readonly string[];
}

/** The tablist and the panel; a document's styles beat them (cascade layer `bonsai.widget`). */
const STYLES = `
:scope { display: block; margin-block: 1rem; }
[role="tablist"] { display: flex; gap: 0.25rem; border-bottom: 1px solid var(--bonsai-color-border); }
[role="tab"] {
    font: inherit;
    font-family: var(--bonsai-font-sans);
    font-size: 0.875em;
    color: var(--bonsai-color-dimmed);
    background: transparent;
    border: 1px solid transparent;
    border-bottom: none;
    border-radius: 0.25rem 0.25rem 0 0;
    padding: 0.25rem 0.75rem;
    cursor: pointer;
}
[role="tab"][aria-selected="true"] { color: var(--bonsai-color-text); border-color: var(--bonsai-color-border); }
[role="tabpanel"] { padding: 0.5rem 0.75rem; }
[role="tabpanel"] p { margin: 0 0 0.5em; }
`;

/** The tabs of a fence's content; text before the first title is a tab without one. */
export function parseTabs(source: string): Tab[] {
    const tabs: { title: string; lines: string[] }[] = [];
    for (const line of source.split('\n')) {
        const title = /^#\s+(.*)$/.exec(line);
        if (title) tabs.push({ title: title[1].trim(), lines: [] });
        else if (tabs.length > 0) tabs.at(-1)!.lines.push(line);
        else if (line.trim()) tabs.push({ title: 'Untitled', lines: [line] });
    }
    return tabs.map(({ title, lines }) => ({
        title,
        paragraphs: lines.join('\n').split(/\n\s*\n/).map(paragraph => paragraph.trim()).filter(Boolean),
    }));
}

export const tabs: Widget = {
    kind: 'tabs',
    styles: STYLES,
    mount(root, context) {
        const doc = root.ownerDocument;
        const list = doc.createElement('div');
        list.setAttribute('role', 'tablist');
        const panel = doc.createElement('div');
        panel.setAttribute('role', 'tabpanel');
        panel.id = context.id('panel');
        root.append(list, panel);
        let current = parseTabs(context.source);

        /** The open tab: the shared index, within the tabs there are. */
        const openIndex = (): number => {
            const index = context.shared.get();
            return typeof index === 'number' ? Math.min(Math.max(index, 0), Math.max(current.length - 1, 0)) : 0;
        };

        function select(): void {
            const open = openIndex();
            list.querySelectorAll<HTMLButtonElement>('[role="tab"]').forEach((button, index) => {
                button.setAttribute('aria-selected', String(index === open));
                button.tabIndex = index === open ? 0 : -1;
            });
            panel.setAttribute('aria-labelledby', context.id(`tab-${open}`));
            panel.replaceChildren(...(current[open]?.paragraphs ?? []).map(text => Object.assign(doc.createElement('p'), { textContent: text })));
        }

        function build(): void {
            list.replaceChildren(...current.map((tab, index) => {
                const button = doc.createElement('button');
                button.type = 'button';
                button.setAttribute('role', 'tab');
                button.id = context.id(`tab-${index}`);
                button.setAttribute('aria-controls', panel.id);
                button.textContent = tab.title;
                return button;
            }));
            select();
        }

        list.addEventListener('click', (event) => {
            const button = (event.target as Element).closest('[role="tab"]');
            if (button) context.shared.set([...list.children].indexOf(button));
        });
        // Arrow keys move between the tabs, as in any tablist.
        list.addEventListener('keydown', (event) => {
            const step = event.key === 'ArrowRight' ? 1 : event.key === 'ArrowLeft' ? -1 : 0;
            if (step === 0 || current.length === 0) return;
            event.preventDefault();
            const next = (openIndex() + step + current.length) % current.length;
            context.shared.set(next);
            (list.children[next] as HTMLElement).focus();
        });
        context.shared.on('change', select);
        build();
        return {
            update(source) {
                const next = parseTabs(source);
                const sameTitles = next.length === current.length && next.every((tab, index) => tab.title === current[index].title);
                current = next;
                // Same titles: the buttons and their focus stay.
                if (sameTitles) select();
                else build();
            },
            dispose: () => {},
        };
    },
};
```

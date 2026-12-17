# outline/outline.ts

An example on bonsai's public API, tested with the packages. A module it imports with `./` or `../` has its page beside this one.

```ts
/**
 * An outline of the document's headings as a view of its own, built on `createViewHost` from
 * `@bonsai/view`: it follows the document, a click reveals the heading in the views it is given, and
 * `reveal`, `visibleRange` and `scrollAnchors` work on its own list.
 */
import type { Block, BonsaiDocument, Heading, Inline, Part, ScrollAnchor, View } from '@bonsai/core';
import { createViewHost } from '@bonsai/view';

/** Root class of the outline element, styled in `style.css`. */
const OUTLINE_CLASS = 'bonsai-outline';

export interface OutlineOptions {
    /** The views a click on a heading reveals it in: the editor, the preview. */
    reveal?: readonly View[];
    parts?: readonly Part<View>[];
}

/** Shows the headings of `document` in `element` as a navigation list, one item per heading. */
export function createOutline(element: HTMLElement, document: BonsaiDocument, options: OutlineOptions = {}): View {
    const list = element.ownerDocument.createElement('ol');
    element.classList.add(OUTLINE_CLASS);
    element.append(list);

    /** Items in document order, each with the offset of its heading. */
    let items: { readonly item: HTMLElement; readonly offset: number }[] = [];

    function render(): void {
        const text = document.text;
        items = headings(document.ast.children).map((heading) => {
            const item = element.ownerDocument.createElement('li');
            const link = element.ownerDocument.createElement('a');
            link.href = '#';
            link.textContent = plainText(text, heading.inlines);
            link.dataset.level = String(heading.level);
            item.append(link);
            return { item, offset: heading.range.start };
        });
        list.replaceChildren(...items.map(({ item }) => item));
    }

    /** A click reveals the heading in the views of `options.reveal`. */
    const handleClick = (event: MouseEvent): void => {
        const entry = items.find(({ item }) => item.contains(event.target as Node));
        if (!entry) return;
        event.preventDefault();
        for (const view of options.reveal ?? []) view.reveal(entry.offset);
    };

    const host = createViewHost<View>(element, document, {
        name: 'outline',
        parts: options.parts,
        members: () => ({
            reveal: (offset) => {
                const entry = items.filter(({ offset: start }) => start <= offset).at(-1) ?? items[0];
                entry?.item.scrollIntoView({ block: 'center' });
            },
            // The outline shows every heading, not a part of the text.
            visibleRange: () => ({ from: 0, to: document.text.length }),
            scrollAnchors: (): readonly ScrollAnchor[] => {
                const elementTop = element.getBoundingClientRect().top - element.scrollTop;
                return items.map(({ item, offset }) => ({ offset, top: item.getBoundingClientRect().top - elementTop }));
            },
        }),
    });
    host.add(document.on('change', render));
    host.add(document.on('syntax', render));
    element.addEventListener('click', handleClick);
    host.add(() => {
        element.removeEventListener('click', handleClick);
        list.remove();
        element.classList.remove(OUTLINE_CLASS);
    });
    render();
    return host.view;
}

/** The headings among `blocks`, also inside blockquotes and lists, in document order. */
function headings(blocks: readonly Block[]): Heading[] {
    return blocks.flatMap((block): Heading[] => {
        if (block.type === 'heading') return [block];
        if (block.type === 'list') return headings(block.items);
        if ('children' in block) return headings(block.children);
        return [];
    });
}

/** The text of `inlines` without markup. */
function plainText(text: string, inlines: readonly Inline[]): string {
    return inlines.map((node): string => {
        if (node.type === 'text') return text.slice(node.range.start, node.range.end);
        if (node.type === 'escape' || node.type === 'code-span') return node.value;
        if ('children' in node && node.children) return plainText(text, node.children);
        return '';
    }).join('');
}
```

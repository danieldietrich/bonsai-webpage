# references/preview.ts

An example on bonsai's public API, tested with the packages. A module it imports with `./` or `../` has its page beside this one.

```ts
import type { Part } from '@bonsai/core';
import { element, type PreviewAPI } from '@bonsai/preview';
import type { ReferenceKind } from './syntax';

export interface ReferencesPreviewOptions {
    /** The URL a reference links to, or `undefined` to leave it text. Called on every render. */
    resolve: (kind: ReferenceKind, value: string) => string | undefined;
}

/** Links references in the preview to what `resolve` returns. */
export function referencesPreview(options: ReferencesPreviewOptions): Part<PreviewAPI> {
    return (api) => {
        api.renderHooks(() => ({
            nodes: {
                references: (node, context) => {
                    if (node.type !== 'extension') return undefined;
                    const href = options.resolve(node.data.kind as ReferenceKind, node.data.value);
                    if (href === undefined) return undefined;
                    const text = context.document.source.slice(node.range.start, node.range.end);
                    return element('a', { href, class: `reference reference-${node.data.kind}` }, [{ text }]);
                },
            },
        }));
    };
}
```

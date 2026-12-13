# references/editor.ts

An example on bonsai's public API, tested with the packages. A module it imports with `./` or `../` has its page beside this one.

```ts
import type { Part } from '@bonsai/core';
import type { EditorAPI } from '@bonsai/editor';

/** Styles references in the editor (`.reference`, `.reference-<kind>`); they stay source text and never navigate. */
export const referencesEditor: Part<EditorAPI> = (api) => {
    api.nodes.attributes('references', (node) => ({ class: `reference reference-${node.data.kind}` }));
};
```

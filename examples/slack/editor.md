# slack/editor.ts

An example on bonsai's public API, tested with the packages. A module it imports with `./` or `../` has its page beside this one.

```ts
import type { Part } from '@bonsai/core';
import type { EditorAPI } from '@bonsai/editor';

/** Styles mentions and channels in the editor like links (`.slack`, `.slack-<kind>`); they stay source text and never navigate. */
export const slackEditor: Part<EditorAPI> = (api) => {
    api.nodes.attributes('slack', (node) => ({ class: `slack slack-${node.data.kind}` }));
};
```

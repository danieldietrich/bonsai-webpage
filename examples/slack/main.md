# slack/main.ts

An example on bonsai's public API, tested with the packages. A module it imports with `./` or `../` has its page beside this one.

```ts
import { bonsaiSyntax, createDocument } from '@bonsai/core';
import { createEditor, softBreak, autoIndent } from '@bonsai/editor';
import { createPreview } from '@bonsai/preview';
import { slack } from './syntax';
import { slackEditor } from './editor';

const initialText = `# Standup

@ann shipped the parser fix, details in #dev-parser.

- @bob: reviewing, ask in #general.
- mail ann@example.com, code \`@ann\` and [#links](https://example.com) stay text
`;

const doc = createDocument({ text: initialText, syntax: [...bonsaiSyntax, slack] });

createPreview(document.querySelector<HTMLElement>('#preview')!, doc);

createEditor(document.querySelector<HTMLElement>('#editor')!, doc, {
    parts: [softBreak, autoIndent, slackEditor],
});
```

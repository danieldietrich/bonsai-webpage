# slack/syntax.ts

An example on bonsai's public API, tested with the packages. A module it imports with `./` or `../` has its page beside this one.

```ts
import type { Syntax } from '@bonsai/core';

export type SlackKind = 'mention' | 'channel';

/** `@name` or `#name`: letters, digits, `_`, `.` and `-`, starting with a letter, digit or `_`. */
const SLACK = /([@#])[\p{L}\p{N}_][\p{L}\p{N}_.-]*/gu;
/** Before a sigil: a word (`ann@example.com`), an entity (`&#123;`), a path (`/#top`) or another sigil. */
const ATTACHED = /[\p{L}\p{N}_&/@#]/u;

/**
 * Slack's syntax, a markdown extension on the public API: `@mention` and `#channel` in plain
 * text become `slack` nodes with `data.kind` and `data.name`. Text in code, links and URLs is
 * never one. A node has no content range, so the sigil belongs to it, styled with the name.
 */
export const slack: Syntax = {
    name: 'slack',
    text: {
        find(text, from, to) {
            const segment = text.slice(from, to);
            SLACK.lastIndex = 0;
            for (let found = SLACK.exec(segment); found; found = SLACK.exec(segment)) {
                const start = from + found.index;
                if (ATTACHED.test(text[start - 1] ?? '')) continue;
                // Sentence punctuation after a name isn't part of it: `ask @ann.`, `#dev-`.
                const name = found[0].slice(1).replace(/[.-]+$/, '');
                if (name === '') continue;
                const kind: SlackKind = found[1] === '@' ? 'mention' : 'channel';
                return { start, end: start + 1 + name.length, data: { kind, name } };
            }
            return null;
        },
    },
};
```

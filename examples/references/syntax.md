# references/syntax.ts

An example on bonsai's public API, tested with the packages. A module it imports with `./` or `../` has its page beside this one.

```ts
import type { Syntax } from '@bonsai/core';

export type ReferenceKind = 'mention' | 'issue' | 'hash';

/** `@user`, `#123` or a hex commit hash of 7 to 40 characters. */
const REFERENCE = /@([A-Za-z0-9][A-Za-z0-9-]{0,38})|#(\d+)|\b([0-9a-f]{7,40})\b/g;
const WORD_CHARACTER = /[\p{L}\p{N}_]/u;

/**
 * The syntax of references, a markdown extension on the public API: `@user` mentions, `#123`
 * issues and commit hashes in plain text become `references` nodes with `data.kind` and
 * `data.value`. Text in code, links and URLs is never a reference. The parser only recognizes
 * the syntax: what a reference links to is the preview's business (`referencesPreview`), so
 * a changing user list needs no re-parse.
 */
export const references: Syntax = {
    name: 'references',
    text: {
        find(text, from, to) {
            const segment = text.slice(from, to);
            REFERENCE.lastIndex = 0;
            for (let found = REFERENCE.exec(segment); found; found = REFERENCE.exec(segment)) {
                const start = from + found.index;
                const end = start + found[0].length;
                // A whole word: `a@b` is an email, `x#1` and `ab1234567` are no references.
                if (WORD_CHARACTER.test(text[start - 1] ?? '') || WORD_CHARACTER.test(text[end] ?? '')) continue;
                const [, user, issue, hash] = found;
                // A hash needs a digit and a letter: `1234567` is a number, `deadbeef` a word.
                if (hash && !(/\d/.test(hash) && /[a-f]/.test(hash))) continue;
                const kind: ReferenceKind = user ? 'mention' : issue ? 'issue' : 'hash';
                const markup = kind === 'hash' ? 0 : 1;
                return { start, end, content: { start: start + markup, end }, data: { kind, value: user ?? issue ?? hash } };
            }
            return null;
        },
    },
};
```

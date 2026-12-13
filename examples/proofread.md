# proofread.ts

An example on bonsai's public API, tested with the packages. A module it imports with `./` or `../` has its page beside this one.

```ts
import type { Part } from '@bonsai/core';
import type { EditorAPI } from '@bonsai/editor';

/** A suggested replacement of `[from, to)`, found in the text passed to `check`. */
export interface Issue {
    from: number;
    to: number;
    replacement: string;
}

export interface ProofreadOptions {
    /** Finds issues, asynchronously like a language model would. */
    check: (text: string) => Promise<Issue[]>;
    /** Binding that applies every marked suggestion, e.g. `'cmd shift enter'`. */
    key: string;
    /** Quiet time after the last change before checking, in milliseconds. Default: 500. */
    delay?: number;
}

/** Decoration name, styled with `::highlight(proofread)`. */
const DECORATION = 'proofread';

/**
 * An agent-style part on the public editor API only: marks issues as decorations, which follow
 * the user's typing, and applies suggestions as its own owner, which keeps the user's caret.
 */
export function proofread(options: ProofreadOptions): Part<EditorAPI> {
    return (api) => {
        // Suggestions are the proofreader's edits, not the user's: origin `proofread`.
        const proofreader = api.document.scope(DECORATION);
        // Replacement by original text: a decoration survives only while its text is unchanged.
        let replacements = new Map<string, string>();
        let timer: ReturnType<typeof setTimeout> | undefined;
        let checkedVersion = 0;

        async function check(): Promise<void> {
            const version = ++checkedVersion;
            const text = api.document.text;
            const issues = await options.check(text);
            // The user typed while the check ran: its offsets are stale, the next check follows.
            if (version !== checkedVersion || api.document.text !== text) return;
            const relevant = issues.filter((issue) => !api.document.isVerbatim(issue.from));
            replacements = new Map(relevant.map((issue) => [text.slice(issue.from, issue.to), issue.replacement]));
            api.decorations.set(DECORATION, relevant);
        }

        function scheduleCheck(): void {
            clearTimeout(timer);
            timer = setTimeout(() => void check(), options.delay ?? 500);
        }

        function applyAll(): void {
            const text = api.document.text;
            const changes = api.decorations.get(DECORATION)
                .map(range => ({ ...range, insert: replacements.get(text.slice(range.from, range.to)) }))
                .filter((change): change is { from: number; to: number; insert: string } => change.insert !== undefined);
            // One undo step; without a selection the user's caret stays where it was.
            proofreader.edit(changes, { undo: DECORATION });
        }

        api.document.commands.register({
            view: api,
            id: 'proofread.apply',
            description: 'Applies every marked proofreading suggestion as one undo step.',
            run: applyAll,
        });
        api.keys.bind(options.key, 'proofread.apply');
        api.document.on('change', ({ changes }) => {
            if (changes.length > 0) scheduleCheck();
        });
        scheduleCheck();
        api.add(() => {
            clearTimeout(timer);
            checkedVersion++;
            api.decorations.clear(DECORATION);
        });
    };
}
```

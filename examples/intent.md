# intent.ts

An example on bonsai's public API, tested with the packages. A module it imports with `./` or `../` has its page beside this one.

```ts
import type { Inline, TextRange, Part } from '@bonsai/core';
import type { EditorAPI } from '@bonsai/editor';

/** A command the model may choose, as `document.commands.list()` describes it. */
export interface IntentCommand {
    readonly id: string;
    readonly description: string;
    readonly args?: Readonly<Record<string, unknown>>;
}

/** What `decide` sees: the text, the collapsed caret, the commands it may choose from. */
export interface IntentContext {
    readonly text: string;
    readonly caret: number;
    readonly commands: readonly IntentCommand[];
}

/** A command with its arguments and the text it changes, marked until Tab accepts it. */
export interface Proposal {
    readonly command: string;
    readonly args: Readonly<Record<string, unknown>>;
    readonly range: TextRange;
}

export interface IntentOptions {
    /** Picks the user's intent, asynchronously like a language model; null: no proposal. */
    decide: (context: IntentContext, signal: AbortSignal) => Promise<Proposal | null>;
    /** Quiet time after the last change before deciding, in milliseconds. Default: 800. */
    delay?: number;
}

/** Decoration name, styled with `::highlight(intent)`. */
const DECORATION = 'intent';
/** The deterministic actions `autoClose` registers; the model only chooses among them. */
const INTENT_COMMANDS = new Set(['code.wrap', 'math.wrap', 'fence.close']);

/**
 * Whether the caret's line leaves an intent open: the caret is on the opening line of a fenced
 * code or math block (closed by the right fence or not, but no one-line `$$…$$`), or a `` ` `` or `$` on the line is
 * plain text, an opener without its closer.
 */
export function hasOpenIntent(api: EditorAPI, caret: number): boolean {
    const { leaf, line } = api.document.positionAt(caret);
    if (leaf.type === 'code-block' || leaf.type === 'math-block') {
        const onLine = (range: { start: number; end: number } | undefined): boolean => range !== undefined && range.start >= line.range.start && range.end <= line.range.end;
        // `$$…$$` on one line closes what it opens.
        return onLine(leaf.openFence) && !(leaf.type === 'math-block' && onLine(leaf.closeFence));
    }
    if (!('inlines' in leaf)) return false;
    const text = api.document.text;
    const stray = (inlines: readonly Inline[]): boolean => inlines.some(node => {
        if (node.range.end <= line.range.start || node.range.start >= line.range.end) return false;
        if (node.type === 'text') return /[`$]/.test(text.slice(node.range.start, node.range.end));
        return 'children' in node && node.children !== undefined && stray(node.children);
    });
    return stray(leaf.inlines);
}

/**
 * An intent part on the public editor API only: after a pause in typing with an intent
 * open at the caret, `decide` proposes one of the commands `code.wrap`, `math.wrap` and
 * `fence.close`; the proposal marks the text it changes, Tab runs the command as one undo step,
 * Escape, an edit or a caret move dismisses it. Without a proposal Tab falls through to the next
 * binding, so install it before `indentOutdent`.
 */
export function intent(options: IntentOptions): Part<EditorAPI> {
    return (api) => {
        let proposal: { command: string; args: Readonly<Record<string, unknown>>; caret: number } | null = null;
        let timer: ReturnType<typeof setTimeout> | undefined;
        let pending: { controller: AbortController; caret: number } | undefined;

        function dismiss(): void {
            proposal = null;
            api.decorations.clear(DECORATION);
        }

        async function decide(): Promise<void> {
            const { from: caret, to } = api.selection.get();
            if (caret !== to || !hasOpenIntent(api, caret)) return;
            const commands = api.document.commands.list().filter(command => INTENT_COMMANDS.has(command.id));
            if (commands.length === 0) return;
            const controller = new AbortController();
            pending = { controller, caret };
            const text = api.document.text;
            let result: Proposal | null;
            try {
                result = await options.decide({ text, caret, commands }, controller.signal);
            } catch {
                // A model that fails or is aborted proposes nothing; Tab keeps indenting.
                return;
            }
            // The user typed or moved on while the model ran: its offsets are stale.
            if (controller.signal.aborted || api.document.text !== text || !result || !INTENT_COMMANDS.has(result.command)) return;
            proposal = { command: result.command, args: result.args, caret };
            api.decorations.set(DECORATION, [result.range]);
        }

        api.document.on('change', ({ changes }) => {
            if (changes.length === 0) return;
            pending?.controller.abort();
            dismiss();
            clearTimeout(timer);
            timer = setTimeout(() => void decide(), options.delay ?? 800);
        });

        api.on('selection', ({ from, to }) => {
            if (proposal && (from !== proposal.caret || to !== proposal.caret)) dismiss();
            if (pending && (from !== pending.caret || to !== pending.caret)) pending.controller.abort();
        });

        api.on('keydown', (e) => {
            if (!proposal || e.metaKey || e.ctrlKey || e.altKey || e.shiftKey) return false;
            if (e.key === 'Escape') {
                dismiss();
                return true;
            }
            if (e.key !== 'Tab') return false;
            const { command, args } = proposal;
            dismiss();
            try {
                api.document.commands.run(command, args);
                return true;
            } catch {
                // The proposal no longer fits the text: Tab does what it does without one.
                return false;
            }
        });

        api.add(() => {
            clearTimeout(timer);
            pending?.controller.abort();
            dismiss();
        });
    };
}
```

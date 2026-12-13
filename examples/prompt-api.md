# prompt-api.ts

An example on bonsai's public API, tested with the packages. A module it imports with `./` or `../` has its page beside this one.

```ts
import type { IntentContext, Proposal } from './intent';

/** The part of a Prompt API session the adapter uses (Chrome's built-in `LanguageModel`). */
export interface LanguageModelSession {
    prompt(input: string, options?: { responseConstraint?: object; signal?: AbortSignal }): Promise<string>;
    clone(options?: { signal?: AbortSignal }): Promise<LanguageModelSession>;
    destroy(): void;
}

/** The part of the Prompt API's `LanguageModel` the adapter uses. */
export interface LanguageModelFactory {
    availability(): Promise<string>;
    create(options: { initialPrompts: { role: 'system'; content: string }[] }): Promise<LanguageModelSession>;
}

/** The model's answer, constrained by `ANSWER_SCHEMA`. */
interface Answer {
    intent: 'code' | 'math' | 'fence' | 'none';
    text?: string;
    line?: number;
}

/** Lines the model sees before and after the caret's line: enough for a code block, small for an on-device model. */
const LINES_BEFORE = 12;
const LINES_AFTER = 24;
const CARET = '▮';

const ANSWER_SCHEMA = {
    type: 'object',
    properties: {
        intent: { type: 'string', enum: ['code', 'math', 'fence', 'none'] },
        text: { type: 'string' },
        line: { type: 'integer' },
    },
    required: ['intent'],
};

const INSTRUCTIONS = `You help someone writing markdown who often types code first and its markers afterwards.
You see numbered lines; ${CARET} marks the caret. Decide what the person means with the backtick, dollar sign or fence on the caret's line:
- "code": a code span on the caret's line. "text" is the exact text on that line to put between backticks, without backticks.
- "math": inline math on the caret's line. "text" is the exact text on that line to put between dollar signs, without dollar signs.
- "fence": the fence on the caret's line opens a code or math block for lines below. "line" is the number of the last line that belongs inside the block.
- "none": nothing is open, or you are unsure.
Answer with JSON only.`;

/** Offsets of the line starts in `text`. */
function lineStarts(text: string): number[] {
    const starts = [0];
    for (let index = text.indexOf('\n'); index >= 0; index = text.indexOf('\n', index + 1)) starts.push(index + 1);
    return starts;
}

/** The numbered lines around the caret, the caret marked, and the line starts by number. */
function excerpt({ text, caret }: IntentContext): { prompt: string; startOf: Map<number, number>; caretLine: number } {
    const starts = lineStarts(text);
    let caretIndex = starts.length - 1;
    while (starts[caretIndex] > caret) caretIndex--;
    const first = Math.max(0, caretIndex - LINES_BEFORE);
    const last = Math.min(starts.length - 1, caretIndex + LINES_AFTER);
    const startOf = new Map<number, number>();
    const lines: string[] = [];
    for (let index = first; index <= last; index++) {
        const end = index + 1 < starts.length ? starts[index + 1] - 1 : text.length;
        let line = text.slice(starts[index], end);
        if (index === caretIndex) line = line.slice(0, caret - starts[index]) + CARET + line.slice(caret - starts[index]);
        startOf.set(index + 1, starts[index]);
        lines.push(`${index + 1}: ${line}`);
    }
    return { prompt: lines.join('\n'), startOf, caretLine: caretIndex + 1 };
}

/** The occurrence of `wanted` on the caret's line closest to the caret. */
function nearestOnLine(text: string, lineStart: number, caret: number, wanted: string): { from: number; to: number } | null {
    const lineEnd = text.indexOf('\n', lineStart) < 0 ? text.length : text.indexOf('\n', lineStart);
    const line = text.slice(lineStart, lineEnd);
    let best: { from: number; to: number } | null = null;
    for (let index = line.indexOf(wanted); index >= 0; index = line.indexOf(wanted, index + 1)) {
        const from = lineStart + index;
        const to = from + wanted.length;
        const distance = caret < from ? from - caret : caret > to ? caret - to : 0;
        const bestDistance = best ? (caret < best.from ? best.from - caret : caret > best.to ? caret - best.to : 0) : Infinity;
        if (distance < bestDistance) best = { from, to };
    }
    return best;
}

/** The proposal for `answer`, null when it doesn't fit the text. */
function toProposal(context: IntentContext, answer: Answer, startOf: ReadonlyMap<number, number>, caretLine: number): Proposal | null {
    const { text, caret } = context;
    const caretLineStart = startOf.get(caretLine)!;
    if (answer.intent === 'code' || answer.intent === 'math') {
        const marker = answer.intent === 'code' ? '`' : '$';
        const wanted = (answer.text ?? '').split(marker).join('').trim();
        const range = wanted && nearestOnLine(text, caretLineStart, caret, wanted);
        if (!range) return null;
        return { command: `${answer.intent}.wrap`, args: range, range };
    }
    if (answer.intent === 'fence') {
        const lastStart = answer.line === undefined ? undefined : startOf.get(answer.line);
        if (lastStart === undefined || answer.line! <= caretLine) return null;
        const lastEnd = text.indexOf('\n', lastStart) < 0 ? text.length : text.indexOf('\n', lastStart);
        const firstInside = startOf.get(caretLine + 1)!;
        return { command: 'fence.close', args: { at: caret, after: lastStart }, range: { from: firstInside, to: lastEnd } };
    }
    return null;
}

/**
 * A `decide` for the intent extension on Chrome's built-in Prompt API, or null when the browser
 * has no model ready. The model sees the lines around the caret and answers with an intent,
 * the text to wrap or the last line of a block; the adapter turns that into a command proposal,
 * so the model chooses an action and never writes the document.
 */
export async function promptApiDecide(
    factory: LanguageModelFactory | undefined = (globalThis as { LanguageModel?: LanguageModelFactory }).LanguageModel,
): Promise<((context: IntentContext, signal: AbortSignal) => Promise<Proposal | null>) | null> {
    if (!factory || await factory.availability() !== 'available') return null;
    const base = await factory.create({ initialPrompts: [{ role: 'system', content: INSTRUCTIONS }] });
    return async (context, signal) => {
        const { prompt, startOf, caretLine } = excerpt(context);
        // A fresh clone per decision: earlier excerpts don't fill the context window.
        const session = await base.clone({ signal });
        try {
            const reply = await session.prompt(prompt, { responseConstraint: ANSWER_SCHEMA, signal });
            return toProposal(context, JSON.parse(reply) as Answer, startOf, caretLine);
        } finally {
            session.destroy();
        }
    };
}
```

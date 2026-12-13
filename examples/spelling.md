# spelling.ts

An example on bonsai's public API, tested with the packages. A module it imports with `./` or `../` has its page beside this one.

```ts
import type { Issue } from './proofread';

const MISSPELLINGS: Record<string, string> = {
    teh: 'the',
    recieve: 'receive',
    seperate: 'separate',
    occured: 'occurred',
    definately: 'definitely',
};

/** Stands in for a language model: a few misspellings and doubled words, answered after a pause. */
export function checkSpelling(text: string, latency = 300): Promise<Issue[]> {
    const issues: Issue[] = [];
    for (const match of text.matchAll(/\b(\w+)(?:\s+\1\b)?/g)) {
        const [whole, word] = match;
        const correction = MISSPELLINGS[word.toLowerCase()];
        if (whole !== word) issues.push({ from: match.index, to: match.index + whole.length, replacement: word });
        else if (correction) issues.push({ from: match.index, to: match.index + word.length, replacement: matchCase(word, correction) });
    }
    return new Promise((resolve) => setTimeout(() => resolve(issues), latency));
}

/** `correction` capitalized like `word`. */
function matchCase(word: string, correction: string): string {
    return word[0] === word[0].toUpperCase() ? correction[0].toUpperCase() + correction.slice(1) : correction;
}
```

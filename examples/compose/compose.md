# compose/compose.ts

An example on bonsai's public API, tested with the packages. A module it imports with `./` or `../` has its page beside this one.

```ts
/**
 * A document composed of excerpts of other documents, live in both directions: one document
 * per day holding an agent's memories, and a composed one showing the memories of one kind in
 * date order. It needs no view and no DOM, only the public API of the document:
 *
 * - `on('change')` of every source composes again;
 * - `track` follows each excerpt in the composed text, so an edit there is found again;
 * - `edit` with `author` carries an edit of an excerpt back to its source for whoever made it;
 * - `refuse` keeps the text between the excerpts, which has no source, from being edited.
 *
 * The composed document is a normal document: any view shows it, an agent reads and edits it.
 */
import { diffText, type BonsaiDocument, type Dispose, type TextChange, type TextRange, type TrackedRange } from '@bonsai/core';

/** The owner of everything the composition does, in `change` events and errors. */
const OWNER = 'compose';

export interface ComposeSource {
    /** The heading of the source's excerpts in the composed text: the day. */
    readonly title: string;
    readonly document: BonsaiDocument;
}

export interface ComposeOptions {
    /** In the order they appear in the composed text. */
    readonly sources: readonly ComposeSource[];
    /** The excerpts of a source, sorted, not overlapping: read from its AST. */
    select(document: BonsaiDocument): readonly TextRange[];
}

/** An excerpt: where it is in its source since the composed text was last written, and where it is in the composed text now. */
interface Excerpt {
    readonly source: BonsaiDocument;
    readonly range: TextRange;
    readonly composed: TrackedRange;
}

/** Selects the top-level blocks whose text contains `tag`: a memory of the kind `#decision`. */
export function blocksTagged(tag: string): ComposeOptions['select'] {
    return document => document.ast.children
        .filter(block => block.type !== 'blank' && document.text.slice(block.range.start, block.range.end).includes(tag))
        .map(block => ({ from: block.range.start, to: block.range.end }));
}

/**
 * Keeps the text of `target` composed of the excerpts of the sources until disposed: a
 * `## <title>` heading per source that has excerpts, its excerpts below it. A change of a
 * source shows in `target`; an edit inside an excerpt of `target` is made in its source, for the
 * author who made it; an edit outside the excerpts is refused.
 */
export function compose(target: BonsaiDocument, options: ComposeOptions): Dispose {
    const composed = target.scope(OWNER);
    const sources = options.sources.map(source => ({ title: source.title, document: source.document.scope(OWNER) }));
    let excerpts: Excerpt[] = [];
    /** While an edit of the composed text is carried to the sources. */
    let delegating = false;

    /** Writes the composed text and follows each excerpt in it. */
    function write(): void {
        const parts: { readonly source: BonsaiDocument; readonly range: TextRange; readonly at: number }[] = [];
        let text = '';
        for (const { title, document } of sources) {
            const ranges = options.select(document);
            if (ranges.length === 0) continue;
            text += `## ${title}\n\n`;
            for (const range of ranges) {
                parts.push({ source: document, range, at: text.length });
                text += `${document.text.slice(range.from, range.to)}\n\n`;
            }
        }
        for (const excerpt of excerpts) excerpt.composed.dispose();
        excerpts = [];
        composed.edit(diffText(composed.text, text), { undo: OWNER });
        excerpts = parts.map(({ source, range, at }) => ({
            source,
            range,
            // Growing: text typed at an edge of an excerpt belongs to it.
            composed: composed.track({ from: at, to: at + range.to - range.from }, { grow: true }),
        }));
    }

    /** The excerpt whose text in the composed document holds `[from, to)`. */
    const excerptAt = (from: number, to: number): Excerpt | undefined => excerpts.find((excerpt) => {
        const range = excerpt.composed.range;
        return range !== undefined && range.from <= from && to <= range.to;
    });

    // The text between the excerpts has no source: an edit there would be lost with the next change of a source.
    composed.refuse((edit) => {
        if (edit.owner === OWNER) return undefined;
        if (edit.kind === 'load') return 'the document is composed of others, load into one of them';
        return edit.changes.every(change => excerptAt(change.from, change.to))
            ? undefined
            : 'only the excerpts can be edited, headings and the space between excerpts are generated';
    });

    // An edit of an excerpt is made in its source, for whoever made it here.
    composed.on('change', ({ owner, author, changes }) => {
        if (owner === OWNER || changes.length === 0) return;
        const edits = new Map<BonsaiDocument, TextChange[]>();
        for (const excerpt of excerpts) {
            // Without a range the excerpt was deleted as a whole.
            const now = excerpt.composed.range;
            const text = now ? composed.text.slice(now.from, now.to) : '';
            const { source, range } = excerpt;
            if (text === source.text.slice(range.from, range.to)) continue;
            edits.set(source, [...edits.get(source) ?? [], { from: range.from, to: range.to, insert: text }]);
        }
        // Composed again once every source has its edit: an excerpt that no longer is one leaves the composed text.
        delegating = true;
        try {
            for (const [source, sourceChanges] of edits) source.edit(sourceChanges, { author });
        } finally {
            delegating = false;
        }
        write();
    });

    for (const { document } of sources) {
        document.on('change', () => {
            if (!delegating) write();
        });
    }
    write();

    return () => {
        composed.dispose();
        for (const { document } of sources) document.dispose();
        for (const excerpt of excerpts) excerpt.composed.dispose();
        excerpts = [];
    };
}
```

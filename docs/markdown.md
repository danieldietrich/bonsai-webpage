---
description: Bonsai's markdown dialect: CommonMark and GFM with math, footnotes and abbreviations, front matter parsed as YAML, its deviations, and the AST.
---
# Markdown dialect and AST

CommonMark 0.31.2 + GFM (tables, task lists, strikethrough, extended autolinks) + math (`$$…$$` blocks, `$…$` inline, typeset by KaTeX in bonsai.md) + footnotes and abbreviations: bonsai's dialect, the syntax of bonsai.md (`bonsaiSyntax`). A document of `createDocument` parses CommonMark + GFM (`gfmSyntax`) unless given `syntax: bonsaiSyntax`; `$$` math blocks are built in either way. Bonsai's tests render every CommonMark and GFM spec example with bonsai's dialect: each passes except those the [deviations](#deviations-and-extensions) below change, CommonMark examples 16, 96, 98, 177, 226, 608, 611, 612 and 633–639 (hard breaks, front matter, HTML comments followed by text, extended autolinks). An example that starts passing stays passing.

## Deviations and extensions

- **No hard breaks** from trailing spaces or backslash; both stay literal. ⇧↩ inserts the explicit soft break `<br>` (inline) or `\n` (verbatim).
- **Line endings in paragraphs** (`soft-break` inlines) render as a space in the packages' preview, as CommonMark; bonsai.md's preview breaks the line there (its `lineBreaks` part, a `soft-break` render hook returning `<br>`), as GitHub comments. The parser and the spec ratchet are unaffected.
- **Front matter**: `---` on line 0 up to the next `---` line is metadata, not rendered: a `front-matter` leaf. The parser reads it as YAML into the AST: the leaf's `yaml` is the value as nodes with ranges (see [AST](#ast)). The parser knows YAML, not what a key means: a root (`@bonsai/extension`) reads `bonsai: extensions:` and installs the extensions listed there, modules or stylesheets ([url-api.md](url-api.md#shorthand-urls) for `gist:` and `jsdelivr:` URLs and how a stylesheet is told from a module). The YAML is the subset front matter uses: block mappings and sequences (a sequence may sit at its key's indentation), flow `[…]` and `{…}` over several lines, plain, `'…'` and `"…"` scalars (with escapes, folded over lines), `|` and `>` block scalars with chomping and indentation indicators, `#` comments; plain scalars resolve by YAML 1.2's core schema (`null`, `~`, `true`, `false`, decimal, `0o` and `0x` integers, floats, `.inf`, `.nan`), so `2026-12-09` stays a string. Anchors, aliases, tags, complex keys (`? `), duplicate keys and tabs as indentation are malformed: the leaf then has no `yaml` but a `problem`, `{ message, range }` with the line the problem is on; none of its extensions install, and a root reports the problem as the document's `error` with the code `front-matter-invalid`. A `bonsai` value of the wrong type (`extensions: x.js`, an item that isn't a string) and an unknown key under `bonsai` are left out and reported as the document's `error` with the code `front-matter-invalid`.
- **GFM extended autolinks** (`autolinks` syntax): bare `http(s)://`, `ftp://`, `www.` URLs and emails are links.
- **Math**: `$$` alone on a line opens a math block (built in: needs a following line, runs to the end when unclosed). A line that is only `$$…$$` is a one-line math block (GitHub, markdown-it-texmath): content not blank, without `$$`, not starting or ending with `$`, not ending in an escaping `\`; it interrupts a paragraph, `$$…$$` inside a line stays text. `$$` with math after it on its line (`$$\\begin{align}`, content not blank, without `$$`, not starting with `$`) opens a math block when a later line before the next blank line ends in an unescaped `$$` (`\\end{align}$$`); it interrupts a paragraph, else it stays text. Every math block closes at a line that starts with `$$` or ends in an unescaped `$$`, the math before it on that line included. Inline `$…$` (`math` extension) must not touch another `$`, stays on one line, and is escape-aware: `\$` and `\\` don't close it and pass through to KaTeX. Code spans bind tighter: a backtick run inside it that opens a code span (a run of its length follows) leaves the `$` as text, so `` $5 and `$x$` `` is text and a code span. `\$` outside math is a literal `$`.
- **Footnotes and abbreviations** (`footnotes`, `abbreviations` syntax): `[^label]: text` and `*[ABBR]: Title` are single-line definitions at the start of a paragraph; `[^label]` references are numbered in the preview and link to their definition (`#fn-<slug of the label>`), abbreviations match whole words. A reference label has no whitespace, brackets, `^`, backslash or backtick.
- **Inline HTML**: allowlisted pairs (`<b>…</b>`, `<mark>…</mark>`, …) are formatted in the editor; all raw HTML passes through to the preview as written ([security.md](security.md)). Markdown inside HTML renders when blank lines separate it from the tags (CommonMark HTML blocks), e.g. inside `<details>`.
- **HTML comments followed by text**: a comment whose closing line continues after `-->` (and that contains no blank line) is an inline comment in a paragraph, so the text renders as markdown; while such a comment is open, its lines cannot start blocks. Comments ending their line stay CommonMark HTML blocks.
- **Entity references** stay raw in the AST and are decoded by the browser; no entity table is bundled. An unknown name renders literally, as in CommonMark.

## Parser

Two phases, as the CommonMark reference algorithm: the block phase processes lines with a stack of open containers (blockquote, list, list item) and lazy continuation; the inline phase runs afterwards, so references defined later resolve, with a delimiter stack for emphasis and a bracket stack for links. A document parses each text version once, with the rules of its syntax, and its views read that parse as `document.ast`.

## Syntax

`Syntax`s plug into the parser at three points, in bundle order:

- **Definition rules** (block phase): single-line definitions at the start of a paragraph, tried before link reference definitions, each a leaf owning its line: `definition` (named after its syntax), or a built-in type through `toBlock` (`footnote-definition`, `abbreviation-definition`). `document.definitions` collects them: `footnotes` (case-insensitive), `abbreviations` and `extensions` by name, then label; first definition wins.
- **Trigger rules** (inline scan): claim the text at a character before CommonMark handles it, binding like code spans (before emphasis and links); `null` leaves the character to the next rule and to CommonMark. `math` (`$`) and `footnotes` (`[`) are trigger rules.
- **Text rules** (after the scan, before pairing inline HTML): find nodes in plain text runs, never inside code, links, autolinks, raw HTML or other extension nodes. `autolinks` runs before `abbreviations`, so URLs win.

A match becomes an `extension` inline: `name`, `range`, optional `content` (the rest is markup), `children` (content parsed separately as inlines, so emphasis cannot cross the node's boundary) and string `data`; or a built-in type through `toNode` (`inline-math`, `footnote-reference`, `abbreviation`, `autolink`). Rules see the inline text (content lines joined with `\n`); the parser maps their indices to source offsets and checks that matches stay inside the text and content inside the match. There are no block rules: block syntax stays built in (`$$` math, front matter, tables, task lists).

## AST

`MarkdownDocument` (exported from `@bonsai/core` with every node type): typed block and inline unions with absolute source offsets (half-open ranges into the normalized source), plus `definitions` (link references, footnotes, abbreviations).

- **Line ownership**: every source line belongs to exactly one leaf block; blank lines are `blank` leaves and may carry container markup (`>`, an empty list item marker).
- **Line markup**: per line, everything before `contentStart` is markup: container prefixes (`blockquote`, `list-marker` with exact `marker` ranges, `list-indent`) and leaf `indent`. A tab is never split; when a container consumes only some of its columns, the tab belongs to the markup and `virtualSpaces` carries the rest.
- **Node markup**: inside a node, everything outside its content sub-ranges (`children`, `content`, `text`, `destination`, …) is markup: delimiters, brackets, quotes.
- **Front matter YAML**: the `front-matter` leaf carries `yaml`, a `YamlNode`: `scalar` (`value`: string, number, boolean or `null`; `range`: the value as written, with its quotes), `sequence` (`items`) or `mapping` (`entries` in source order, each `{ key, keyRange, value, range }`, `keyRange` the key without its `:`, `range` from the key to the end of the value). Every node has a `range` into the source, so a key or a value can be located and edited in place. Malformed YAML is the leaf's `problem` instead: `{ message, range }`. `yamlValue(node)` gives a node's plain value. An example is in [embedding-bonsai.md](embedding-bonsai.md#36-the-ast).

Renderers derive everything from this: the editor renders line markup and node markup as syntax (text fidelity by construction), the preview renders the tree. Neither re-parses.

Verbatim (formatting suppressed): leaves `code-block`, `math-block`, `front-matter` (`isVerbatimLeaf`); inline `code-span` and what the bundle's syntax declares verbatim (`Syntax.verbatim`, `math`: `inline-math`). `document.isVerbatim(offset)` reads them from the AST, strictly inside the node's part on the offset's line, as the editor renders inline elements per line. Every rendered block and inline element in `.paper` carries `data-md`, extension nodes their syntax's name; features query it with `closest('[data-md="..."]')`.

## AST vs regex

The parser owns markdown structure recognition. Renderers and parts never re-parse markdown with their own regex: they read node ranges and line markup (parts through `document.positionAt(offset)`, e.g. auto-indent continues a line's container prefixes from its markup).

- **Structural decomposition** (heading content, fence and info ranges, list markers, link destinations): add ranges to the AST node in the parser; renderers read them.
- **Non-structural work** (HTML string manipulation, whitespace detection, styling tag text in raw HTML blocks): regex is fine.
- **Parser regex stays private**: `@bonsai/core` exports the AST types, query helpers, `yamlValue`, the syntax bundles and the built-in syntax, not the parser. A syntax's rules may use regex: they are the parser for its syntax.

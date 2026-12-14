---
description: "bonsai.md's URL hash formats, shorthand URLs (gist:), built-in extensions by name, query parameters, session state and history entries: the contract shared links and extensions depend on."
bonsai:
  extensions:
    - fullscreen
---
# URL API and session state

The URL hash and the query parameters are public API: shared links in the wild depend on them.

## State ownership

| what | owner | notes |
|---|---|---|
| document content | plain text string in editor core | single source of truth for edits |
| DOM rendering | block reconciler | derived from the text model on every change; unchanged blocks keep DOM identity |
| session state | localStorage key `session` | `{ document: { content, parent, originalParent, source? }, editor: { caretPosition, previewMode, scrollSync? } }` |
| URL hash | sharing, in-page anchors | a document hash is cleared after loading (`replaceState`, query parameters stay), state moves to localStorage, the history entry keeps `{ location, parent }` of the load; an anchor hash stays |
| history entry state | back and forward | `{ location?, parent?, scroll? }`: the URL a document was loaded from and the `parent` it loaded with, the preview's scroll position; `null` after a failed load or clear |
| query parameters | editor preferences | stay in the URL, override localStorage on every load |

## Loading

Load priority: URL hash → history entry → localStorage → empty document. Query parameters apply after session loading and override editor preferences from any source.

Hash formats, classified in this order (the hash is percent-decoded first; malformed percent-encoding stays as written):

- `#doc=<value>`: gzip + base64url JSON payload `{ content, parent?, source? }`; the [`bonsai`](https://bonsai.md/bin/bonsai) script builds it in the shell from a file or stdin with `bonsai c`, with `content` only, and prints the `content` of any `#doc=` link with `bonsai x`
- `#<url>`: any hash that parses as an absolute URL is a remote markdown source; only `http:`/`https:` is fetched, any other scheme (`note:1`, `javascript:…`) is a load failure
- `#gist:<user>/<id>[@<revision>][/<filename>]`: a `#<url>` in a [shorthand form](#shorthand-urls), expanded before it is fetched. Malformed shorthand → load failure, nothing fetched.
- `#<id>`: anything else is an anchor, the id of an element in the preview. Loading continues with the session; the hash stays in the URL. With the preview on (split or full), the element is scrolled into view after the first render, unless the history entry remembers a scroll position (a reload); in edit mode nothing happens.

A remote URL's own fragment (`#https://…/setup.md#install`) is an anchor in the loaded document: after loading, `install` is scrolled into view like an anchor hash. `fetch` drops it.

Ids in the preview: headings get slug ids, footnote definitions `fn-<slug of the label>`, raw HTML keeps its own `id`. Slugs are lowercase letters, marks, digits, `_` and `-`, whitespace as `-`, repeats numbered (`intro`, `intro-1`): without `:` a slug never parses as a URL, without `=` it never reads as `#doc=`. Heading and footnote ids are numbered separately: a heading that slugs to `fn-…` can get the same id as a footnote, and the hash then reaches the heading.

A shared document opens in full preview with the session cleared. Remote transfer is capped at 10 s and 1 MiB over the whole transfer; line endings are normalized.

**Source.** A remote document keeps the URL it was fetched from (after redirects) as `source`; only a successful fetch sets it. A `#doc=` payload carries it as `source`, kept only if it is an absolute `http(s)` URL. In the preview, `relativeLinks` resolves relative `a[href]` against the source to `<path>?<query>#<absolute url>` (query parameters of the page stay, `%` escaped as `%25` because the hash is percent-decoded) and relative `img[src]` to the absolute URL; a link to the source itself with a fragment (`README.md#usage` in `README.md`) becomes the anchor `#usage`, so following it scrolls instead of fetching the document again and losing edits; anchors (`#intro`) and URLs with a scheme stay as written. Markdown links and raw HTML alike. A clicked link is a regular document load: the opened document replaces the session. Clear (⇧⌘⌫) drops the source.

**History.** A successful load from a document hash stores `{ location, parent }` in the history entry (`location` the full URL before clearing); a failed load stores `null`, so does clear (⇧⌘⌫), and a load without hash keeps the entry's state. On load, an entry whose `parent` differs from the session document's loads its document again from `location`, like a link (full preview, caret 0, a remote document fetched again, edits made to it since lost). Same `parent`: the session holds that document, so a reload or a return from another site loads the session with its edits. Back and forward between entries of one page (a link that differs only in its hash, from a page with query parameters) fire only `popstate`: `onHistoryTraversal` reloads when the entry names a document the session doesn't hold. A page restored from the back/forward cache (`pageshow` with `persisted`) writes its document back to the session, since a document opened since may have replaced it. Several tabs share one session: a reload in a tab whose document another tab replaced loads the tab's own document again.

**Anchor entries.** A link to an anchor (`#intro`, a footnote reference) adds a history entry without state. `onAnchorEntry` gives it the `{ location, parent }` of the page's entry on `hashchange`, so going back to it after a document link reloaded the page loads its document, not the session's. Not after the page's document was cleared, not into an entry of a document hash (it loads its own document). A load from the history entry keeps the URL's anchor hash.

**Scroll position.** The preview is its own scroll container, so the browser doesn't restore it. `historyScroll` keeps it in the entry as `scroll: { offset, delta }`: the source offset of the first block at or above the preview's top edge and the pixels scrolled past that block's top, robust against layout changes above it. Saved 200 ms after scrolling stops (few `replaceState` calls: Safari allows 100 in 10 s), before a link in the preview is followed (capture `click`: an anchor link adds the next entry before scrolling stops) and on `pagehide`. Restored on start (reload, return from another site, back or forward to another document, after the split mode's initial scroll sync), where it wins over the initial anchor as a reload does in the browser; on back and forward within the page the remembered position, else the hash's anchor, else the top. A block missing at the offset (the text changed) falls back to the block before it. Nothing is saved or restored while the preview is hidden, or for an entry of another document (back or forward then loads that document; the reload's `pagehide` would otherwise write this document's position into it) or a document hash. A load from a document hash starts without position, a load from the history entry keeps it. A page from the back/forward cache keeps its scroll position itself.

Load failure (malformed `#doc=`, unsupported or malformed URL, failed fetch, timeout, size cap): `console.error`, empty document in edit mode, cached session document discarded, never shown.

**Hash-only navigation.** A link differing from the open page only in its fragment (e.g. `https://bonsai.md/#gist:…` opened from a messenger into an existing iOS Safari tab) fires only `hashchange`, no reload. bonsai.md reloads the page on a new document hash, so it goes through the normal load path. An anchor hash (a click on `[x](#intro)` or a footnote reference in the preview) never reloads: the browser scrolls to the element itself. A plain click on a link to the anchor the URL already names scrolls to it without a navigation: the browser would navigate to the same entry and fire `popstate`, which restores the position saved before the click, and Safari scrolls to the anchor before it. An element id in the preview wins over a document hash, so a link to a raw HTML id that parses as a URL (`<a id="note:1">`) scrolls instead of failing to load and replacing the document. Clearing the URL after loading uses `replaceState`, which does not fire `hashchange`.

## Shorthand URLs

bonsai.md expands short forms wherever it loads a URL:
- the hash (`#gist:…`);
- a `<bonsai-extension>`'s `src` and its `<link rel="stylesheet" href>`, and an item of a document's front matter `bonsai: extensions:`;
- a document's `<link rel="stylesheet" href>`;
- `styles.register({ href })` of a root or an extension.

| form | expands to |
|---|---|
| `gist:<user>/<id>` | `https://gist.githubusercontent.com/<user>/<id>/raw`: the gist's first file by name, latest revision |
| `gist:<user>/<id>/<filename>` | `…/raw/<filename>`: that file, latest revision |
| `gist:<user>/<id>@<revision>` | `…/raw/<revision>`: the first file of that revision |
| `gist:<user>/<id>@<revision>/<filename>` | `…/raw/<revision>/<filename>`: that file of that revision |

- `<user>`: a GitHub username, 1–39 letters, digits and `-`.
- `<id>`: the gist's id, lowercase hex.
- `<revision>`: the full 40-character lowercase hash of a gist revision (`git log` of the gist, or the gist's revisions page). GitHub doesn't accept a short one.
- `<filename>`: one path segment, never `.` or `..`, percent-encoded when fetched.
- A malformed `gist:` URL loads nothing: the hash fails to load, an extension fails naming the form, a stylesheet is left out.

The latest revision is cached by GitHub for about 5 minutes; a pinned revision never changes. Relative URLs resolve against the expanded URL, so a file beside a pinned one is pinned too: `deck.css` next to `gist:user/id@<revision>/deck.js` loads from that revision.

GitHub serves gist files as `text/plain`, which browsers refuse to import as a module. An extension whose `src` fails to import is fetched as text and imported from a blob URL instead. Such a module can't use relative imports, and its `import.meta.url` is a `blob:` URL; its relative `styles.register({ href })` still resolves against its `src`. Text without a default export (`export default` or `export { … default … }`, outside `/* */` comments) is CSS: the extension is that stylesheet, scoped like a `<link rel="stylesheet">` child, its `url()` resolved against the `src`. So `gist:<user>/<id>` works for a gist of CSS, without a filename. Text that has neither a default export nor a CSS rule fails the extension.

## Built-in extensions

bonsai.md serves extensions of its own at `/extensions/<name>/`, each a directory with one entry, `index.css` for a stylesheet or `index.js` for a module, and the files the entry uses beside it. An extension's `src` (in a `<bonsai-extension>` or the front matter's `bonsai: extensions:`) that is a bare name, `[a-z][a-z0-9-]*` without `.`, `/` or `:`, names one:

```yaml
---
bonsai:
  extensions:
  - fullscreen
  - laserfocus
---
```

- A name resolves against bonsai.md's own URL, never the document's: `fullscreen` is `https://bonsai.md/extensions/fullscreen/index.css` for a document from any source.
- A bare name that isn't built in fails the extension, naming the built-ins; nothing is fetched. A relative file without `.` starts with `./`: `./slides`.
- The entry's relative URLs resolve against it like any extension's: `url()` in its CSS, a module's relative imports and `styles.register({ href })`.
- The [user guide](../guide.md#extensions) lists the built-ins and what they do.

## Query parameters

| parameter | values | default |
|---|---|---|
| `caretPosition` | integer `>= 0`, clamped to content length | from session |
| `previewMode` | view mode: `0` editor, `1` preview, `2` split | from session |
| `scrollSync` | `0` off, `1` on | from session (`1`) |

Invalid values are ignored. The retired `editorPosition` parameter is ignored: the split direction follows the root's shape. Overrides beat hash-derived defaults (e.g. the `previewMode=1` forced by shared documents) and are persisted to localStorage.

```plaintext
https://bonsai.md/?previewMode=2&scrollSync=0
https://bonsai.md/?previewMode=2#doc=...
```

## Share URLs

`createShareUrl` emits only the document payload (`content`, `parent`, and `source` when the document has one), never query parameters. The `?` is placed before the hash to work around Chrome's same-page anchor behavior.

---
description: bonsai.md's URL hash formats, shorthand URLs (gist:, jsdelivr:), query parameters, session state and history entries: the contract shared links and extensions depend on.
---
# URL API and session state

The URL hash and the query parameters are public API: shared links in the wild depend on them.

## State ownership

| what | owner | notes |
|---|---|---|
| document content | plain text string in editor core | single source of truth for edits |
| DOM rendering | block reconciler | derived from the text model on every change; unchanged blocks keep DOM identity |
| session state | IndexedDB database `bonsai`, store `sessions`, one record per session | `{ id, updatedAt, document: { content, parent, originalParent, source?, src? }, editor: { caretPosition, previewMode, scrollSync? } }`, `src` the remote document's URL as the link gave it; the tab keeps the id of its session in `sessionStorage` under `bonsai-session`, the ids of its parked sessions under `bonsai-parked` |
| URL hash | sharing, in-page anchors | a document hash is cleared after loading (`replaceState`, query parameters stay), a remote document's URL moves to `src`, state moves to the tab's session, the history entry keeps `{ location, parent }` of the load; an anchor hash stays |
| `src` query parameter | the remote document the page shows | its URL as given in the hash (shorthands stay), until the document is edited or cleared; a reload fetches it again |
| history entry state | back and forward | `{ location?, parent?, scroll?, session? }`: the URL a document was loaded from and the `parent` it loaded with, the preview's scroll position, the id of the tab session the entry showed; `null` after a failed load, only `session` after clear |
| query parameters | editor preferences | stay in the URL, override the session on every load |

## Loading

Load priority: URL hash → `src` → history entry → the tab's session → the session of a closed tab → empty document. Query parameters apply after session loading and override editor preferences from any source.

Hash formats, classified in this order (the hash is percent-decoded first; malformed percent-encoding stays as written):

- `#doc=<value>`: gzip + base64url JSON payload `{ content, parent?, source? }`; the [`bonsai`](https://bonsai.md/bin/bonsai) script builds it in the shell from a file or stdin with `bonsai c`, with `content` only, and prints the `content` of any `#doc=` link with `bonsai x`
- `#<url>`: any hash that parses as an absolute URL is a remote markdown source; only `http:`/`https:` is fetched, any other scheme (`note:1`, `javascript:…`) is a load failure
- `#gist:[<user>/]<id>[@<revision>]/<filename>`: a `#<url>` in a [shorthand form](#shorthand-urls), expanded before it is fetched. Malformed shorthand → load failure, nothing fetched.
- `#jsdelivr:gh/<user>/<repo>[@<version>]/<path>`, `#jsdelivr:[@<scope>/]<package>[@<version>]/<path>`: the same for a file on GitHub or npm, served by jsDelivr.
- `#<id>`: anything else is an anchor, the id of an element in the preview. Loading continues with the session; the hash stays in the URL. With the preview on (split or full), the element is scrolled into view after the first render, unless the history entry remembers a scroll position (a reload); in edit mode nothing happens.

A remote URL's own fragment (`#https://…/setup.md#install`, `#jsdelivr:gh/octo/docs/README.md#install`) is an anchor in the loaded document: after loading, `install` is scrolled into view like an anchor hash. `fetch` drops it.

Ids in the preview: headings get slug ids, footnote definitions `fn-<slug of the label>`, raw HTML keeps its own `id`. Slugs are lowercase letters, marks, digits, `_` and `-`, whitespace as `-`, repeats numbered (`intro`, `intro-1`): without `:` a slug never parses as a URL, without `=` it never reads as `#doc=`. Heading and footnote ids are numbered separately: a heading that slugs to `fn-…` can get the same id as a footnote, and the hash then reaches the heading.

A shared document opens in full preview with the session cleared. Remote transfer is capped at 10 s and 1 MiB over the whole transfer; line endings are normalized.

**Source.** A remote document keeps the URL it was fetched from (after redirects) as `source`; only a successful fetch sets it. A `#doc=` payload carries it as `source`, kept only if it is an absolute `http(s)` URL. In the preview, `relativeLinks` resolves relative `a[href]` against the source to `<path>?<query>#<absolute url>` (query parameters of the page stay but `src`, `%` escaped as `%25` because the hash is percent-decoded) and relative `img[src]` to the absolute URL; a link to the source itself with a fragment (`README.md#usage` in `README.md`) becomes the anchor `#usage`, so following it scrolls instead of fetching the document again and losing edits; anchors (`#intro`) and URLs with a scheme stay as written. Markdown links and raw HTML alike. A clicked link is a regular document load: the opened document replaces the session. Clear (⇧⌘⌫) drops the source. The source is the document's `location` (`document.location`): extensions and stylesheets the document declares resolve against it too.

**Source parameter.** After a remote document loads (`#<url>`, `#gist:…`, `#jsdelivr:…`, a history entry, `src` itself), the URL names it as `?src=<url>`: the URL as given, shorthand included, readable, only `%`, `&`, `#`, `+` and whitespace escaped; the other query parameters stay, a `src` the page had is replaced; the URL's own fragment, if it is an anchor, becomes the hash (`?src=https://…/setup.md#install`). Copying the address shares the document's link, and a reload fetches its latest version. `src` is also a link format of its own: `https://bonsai.md/?src=https://example.com/notes.md` loads like `#https://example.com/notes.md`. The first edit, undo or redo drops `src` (`replaceState`, hash and history entry stay), so does clear (⇧⌘⌫): a reload then loads the tab's session with the edits. On load, `src` is fetched unless the history entry names the session's document (the same `parent`) and the session has edits since it was loaded: then the session wins and `src` is dropped. A `#doc=` load drops `src`: the payload names no URL. A failed remote load keeps its URL in `src`, so a reload tries again. `documentLink` (relative links in the preview) leaves the page's `src` out.

**History.** A successful load from a document hash stores `{ location, parent }` in the history entry (`location` the full URL before clearing, a hash or a `src` URL); a failed load stores `null`, so does clear (⇧⌘⌫), and a load without hash keeps the entry's state. On load without `src`, an entry whose `parent` differs from the session document's loads its document again from `location` (its hash, else its `src`), like a link (full preview, caret 0, a remote document fetched again, edits made to it since lost). Same `parent`: the session holds that document, so a reload or a return from another site loads the session with its edits. Back and forward between entries of one page (a link that differs only in its hash, from a page with query parameters) fire only `popstate`: `onHistoryTraversal` reloads when the entry names a document the session doesn't hold. A page restored from the back/forward cache (`pageshow` with `persisted`) writes its document back to the session, since a document opened since may have replaced it. Every entry also names the tab session it showed (`session`), see Sessions: an entry of another session reloads on `popstate` too.

**Sessions.** Every tab has its own session, saved on every change. A tab keeps its id in `sessionStorage`, which survives a reload and a restored tab, and holds the Web Lock `bonsai-session:<id>` while it is open; it lets go on `pagehide` and takes it back when shown from the back/forward cache. A reload loads the tab's session; the previous page's locks are awaited for up to 500 ms. A duplicated tab, whose id another tab holds, continues with a copy of the session under a new id.

Every history entry names the session it showed (`session` in its state, written after loading and into a new anchor entry). A document loaded into an entry that names no session of the tab (a link, an address typed into the tab, a hash-only link) gets a new session; the tab's session before is parked, untouched. Unless that session holds the document of the same link unedited (no edits since it was loaded; a remote document by the same `src`, whatever its content, a `#doc=` payload by the same `parent`): then the new entry shares it. Loading an entry that names another session of the tab (back, forward, a reload) switches the tab to it, the current one parked; so going back after a link or a failed load shows the document as it was, edits included. A tab holds the locks of its parked sessions too, so no other tab adopts them while it is open; after it closes, they are sessions of a closed tab. A session another tab holds or that is gone is not switched to: the entry loads as without one. A duplicated tab leaves the parked sessions to the original. A new tab whose load falls through to the session takes over the most recently changed session no open tab holds, so closing a tab and opening bonsai.md again brings its document back; sessions of closed tabs with an empty document are deleted on the way, other sessions stay until a tab takes them over. A failed load parks the tab's session and continues with an empty document in a new session. A tab restored from the back/forward cache whose session another tab took over meanwhile continues with a copy under a new id. Two tabs showing the same document edit independent copies. Without IndexedDB (site data blocked) the tab's session lives in memory only and the error `session-storage-unavailable` is logged; a failed write logs `session-not-saved`.

**Anchor entries.** A link to an anchor (`#intro`, a footnote reference) adds a history entry without state. `onAnchorEntry` gives it the `{ location, parent }` of the page's entry on `hashchange`, so going back to it after a document link reloaded the page loads its document, not the session's. Not after the page's document was cleared, not into an entry of a document hash (it loads its own document). A load from the history entry keeps the URL's anchor hash.

**Scroll position.** The preview is its own scroll container, so the browser doesn't restore it. `historyScroll` keeps it in the entry as `scroll: { offset, delta }`: the source offset of the first block at or above the preview's top edge and the pixels scrolled past that block's top, robust against layout changes above it. Saved 200 ms after scrolling stops (few `replaceState` calls: Safari allows 100 in 10 s), before a link in the preview is followed (capture `click`: an anchor link adds the next entry before scrolling stops) and on `pagehide`. Restored on start (reload, return from another site, back or forward to another document, after the split mode's initial scroll sync), where it wins over the initial anchor as a reload does in the browser; on back and forward within the page the remembered position, else the hash's anchor, else the top. A block missing at the offset (the text changed) falls back to the block before it. Nothing is saved or restored while the preview is hidden, or for an entry of another document (back or forward then loads that document; the reload's `pagehide` would otherwise write this document's position into it) or a document hash. A load from a document hash starts without position, a load from the history entry keeps it. A page from the back/forward cache keeps its scroll position itself.

Load failure (malformed `#doc=`, unsupported or malformed URL, failed fetch, timeout, size cap), from the hash, `src` or a history entry: `console.error`, empty document in edit mode in a new session; the tab's previous session is parked, back shows it again. A remote URL stays in `src`, a reload tries it again.

**Hash-only navigation.** A link differing from the open page only in its fragment (e.g. `https://bonsai.md/#gist:…` opened from a messenger into an existing iOS Safari tab) fires only `hashchange`, no reload. bonsai.md reloads the page on a new document hash, so it goes through the normal load path. An anchor hash (a click on `[x](#intro)` or a footnote reference in the preview) never reloads: the browser scrolls to the element itself. A plain click on a link to the anchor the URL already names scrolls to it without a navigation: the browser would navigate to the same entry and fire `popstate`, which restores the position saved before the click, and Safari scrolls to the anchor before it. An element id in the preview wins over a document hash, so a link to a raw HTML id that parses as a URL (`<a id="note:1">`) scrolls instead of failing to load and replacing the document. Clearing the URL after loading uses `replaceState`, which does not fire `hashchange`.

## Shorthand URLs

Shorthand URLs belong to `@bonsai/core`: `expandShorthand(url)` expands one, `resolveUrl(url, base?)` expands and resolves a relative URL. Every embedder of the packages gets them wherever bonsai loads a URL, and bonsai.md adds the hash:
- the hash (`#gist:…`, `#jsdelivr:…`) and `src`, in bonsai.md;
- a `<bonsai-extension>`'s `src` and its `<link rel="stylesheet" href>`, and an item of a document's front matter `bonsai: extensions:`;
- a document's `<link rel="stylesheet" href>`;
- `styles.register({ href })` of a root and an `href` in the `styles` of an extension's manifest.

| form | expands to |
|---|---|
| `gist:<id>/<filename>` | `https://gist.githubusercontent.com/raw/<id>/<filename>`: that file, latest revision |
| `gist:<id>@<revision>/<filename>` | `https://gist.githubusercontent.com/raw/<id>/<revision>/<filename>`: that file of that revision |
| `gist:<user>/<id>/<filename>` | `https://gist.githubusercontent.com/<user>/<id>/raw/<filename>`: that file, latest revision |
| `gist:<user>/<id>@<revision>/<filename>` | `https://gist.githubusercontent.com/<user>/<id>/raw/<revision>/<filename>`: that file of that revision |
| `jsdelivr:<package>` | `https://cdn.jsdelivr.net/npm/<package>`: the npm package's default file, latest version |
| `jsdelivr:<package>@<version>` | `https://cdn.jsdelivr.net/npm/<package>@<version>`: the same of that version |
| `jsdelivr:<package>[@<version>]/<path>` | `https://cdn.jsdelivr.net/npm/<package>[@<version>]/<path>`: that file of the package |
| `jsdelivr:gh/<user>/<repo>[@<version>]/<path>` | `https://cdn.jsdelivr.net/gh/<user>/<repo>[@<version>]/<path>`: that file of the GitHub repository |

**gist:**

- `<user>`: a GitHub username, 1–39 letters, digits and `-`.
- `<id>`: the gist's id, lowercase hex.
- `<revision>`: the full 40-character lowercase hash of a gist revision (`git log` of the gist, or the gist's revisions page). GitHub doesn't accept a short one.
- `<filename>`: required, one path segment, never `.` or `..`, percent-encoded when fetched.
- A `#` belongs to the filename.

The latest revision is cached by GitHub for about 5 minutes; a pinned revision never changes. Relative URLs resolve against the expanded URL, so a file beside a pinned one is pinned too: `deck.css` next to `gist:user/id@<revision>/deck.js` loads from that revision.

**jsdelivr:** files of npm packages and public GitHub repositories, served by the [jsDelivr](https://www.jsdelivr.com) CDN.

```plaintext
jsdelivr:@flatmap-ai/concept-bonsai-extension
jsdelivr:@flatmap-ai/concept-bonsai-extension@0.0
jsdelivr:@flatmap-ai/concept-bonsai-extension@0.0/dist/index.js
jsdelivr:@flatmap-ai/concept-bonsai-extension@0.0/+esm
jsdelivr:@flatmap-ai/concept-bonsai-extension/README.md
jsdelivr:gh/octo/docs@1.2.0/README.md#install
```

- `<package>`: the package's name on npm, with its scope (`@flatmap-ai/concept-bonsai-extension`). `npm/` before it, as in jsDelivr's own paths, is accepted.
- `<version>`: a version, a range (`0.0`, `~2.1`) or a tag, on GitHub also a branch or commit. bonsai doesn't check it, jsDelivr resolves it.
- `<path>`: one or more segments, never `.` or `..`, no query. Required on GitHub. Without one, jsDelivr serves the package's default file: the one `jsdelivr` in its `package.json` names, else its main entry (`main` or `exports`).
- A `#` starts the fragment.
- `+esm` as the path is jsDelivr's ES module build of the package (`jsdelivr:@flatmap-ai/concept-bonsai-extension@0.0/+esm`), its imports of other packages rewritten to jsDelivr URLs. Not for an extension that imports `@bonsai/*`: those imports must reach the page's import map.

To publish an extension that loads without a path, bundle it into one ES module, `@bonsai/*` left as imports, its CSS inline (`styles: [{ css }]`), and name the file in `package.json`: `"jsdelivr": "dist/index.js"`. A relative URL in it, an import or a `href`, resolves beside the package, not inside it: `./util.js` in `jsdelivr:@flatmap-ai/concept-bonsai-extension` is `https://cdn.jsdelivr.net/npm/@flatmap-ai/util.js`. An extension of several files is loaded with its path, like `jsdelivr:@flatmap-ai/concept-bonsai-extension@0.0/dist/index.js`.

jsDelivr serves modules as JavaScript, so relative imports between the files of a package or repository work when the URL names the path, unlike in a gist. A file of an exact version, tag or commit never changes. Without a version, or with a range or branch, the CDN caches it for 12 hours and the browser for up to 7 days: name a version in what you share.

A malformed shorthand loads nothing: `expandShorthand` throws `shorthand-malformed`, so the hash fails to load, an extension fails naming the form, a stylesheet is left out.

A `src` is one of two things: a module whose default export is a manifest (see [embedding-bonsai.md](embedding-bonsai.md#93-extensions)), or a stylesheet.

GitHub serves gist files as `text/plain`, which browsers refuse to import as a module. An extension whose `src` fails to import is fetched as text and imported from a blob URL instead. Such a module can't use relative imports, and its `import.meta.url` is a `blob:` URL; a relative `href` in its manifest's `styles` and in `styles.register({ href })` still resolves against its `src`. Text without a default export (`export default`, or `export { … }` naming `default`, outside `/* */` comments) is CSS: the extension is that stylesheet, scoped like a `<link rel="stylesheet">` child, its `url()` resolved against the `src`. Text that has neither a default export nor a CSS rule fails the extension (`extension-not-loadable`).

## Query parameters

| parameter | values | default |
|---|---|---|
| `caretPosition` | integer `>= 0`, clamped to content length | from session |
| `previewMode` | view mode: `0` editor, `1` preview, `2` split | from session |
| `scrollSync` | `0` off, `1` on | from session (`1`) |
| `src` | URL of a remote markdown document, shorthands included; see [Source parameter](#loading) | none |

Invalid values are ignored. The retired `editorPosition` parameter is ignored: the split direction follows the root's shape. Overrides beat hash-derived defaults (e.g. the `previewMode=1` forced by shared documents) and are saved to the tab's session.

```plaintext
https://bonsai.md/?previewMode=2&scrollSync=0
https://bonsai.md/?previewMode=2#doc=...
```

## Share URLs

`createShareUrl` emits only the document payload (`content`, `parent`, and `source` when the document has one), never query parameters. The `?` is placed before the hash to work around Chrome's same-page anchor behavior.

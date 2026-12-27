---
description: How bonsai's views render user content and attributes, the sanitizing part for untrusted documents, what the event stream of a document exposes, and how bonsai.md loads documents, extensions and stylesheets.
---
# Security

bonsai.md runs without security guardrails, deliberately: it is a proof of concept that agents live in the page and change it to their needs at runtime. It sets no Content Security Policy and cleans no documents, so agents in the page run code, change DOM and storage, fetch web content and spawn workers. Documents arrive through shared links (`#doc=`, `#<url>`, `#gist:`, `#jsdelivr:`), and their HTML reaches the page as written: a shared document can run code on bonsai.md with access to the session's storage.

A page embedding the packages chooses for itself: one that shows documents it doesn't trust installs the [sanitizing part](#sanitizing-part).

## Preview: raw HTML

The preview passes raw HTML from the document through (CommonMark HTML blocks and inline HTML). `createPreview` renders HTML and parses it into an `HTMLTemplateElement`, the preview's transforms (`api.transform`) change the parsed nodes, then the preview compares them with the live DOM and patches the difference.

- **Template parsing**: the template's content is inert: images don't load, handlers don't run, and per the HTML spec `<script>` is marked "already started", so it never executes, neither in the template nor after moving into the live document.
- **What runs**: once in the page, event handlers (`<img onerror>`, `<svg onload>`), `srcdoc` and `javascript:` frames, `javascript:` links on click, `<meta http-equiv="refresh">` redirects and document `<style>` elements take effect (scoped to the preview by the `documentStyles` part, which bonsai.md installs, see [Loading](#loading-in-bonsaimd)).
- **Extension declarations**: `<bonsai-extension>` elements never reach the page through the preview: it leaves them out of every render, with their `<script>` and `<style>` children.
- **Render hooks** build a render tree; the serializer escapes text and attribute values and skips attribute names outside `[a-z][a-z0-9-]*`. `{ raw }` nodes are inserted as written, like the document's raw HTML, and the transforms see them the same way.
- `renderPreviewHTML` returns the spec output with the raw HTML as written.

bonsai.md's own parts:
- **KaTeX** inserts its output as a `{ raw }` node. Its input is the TeX source, and KaTeX runs with the default `trust: false`, so `\href`, `\url` and `\includegraphics` stay disabled.
- **Mermaid** renders a fence's source to SVG and inserts it as a `{ raw }` node. Mermaid runs with `securityLevel: 'strict'`: labels are encoded and cleaned with DOMPurify, `click` callbacks and links in diagrams stay disabled, and a `%%{init}%%` directive cannot change the security level (Mermaid ignores its secure keys in directives). The sanitizing part removes the SVG's `<style>`: diagrams keep their shapes and lose Mermaid's colors.
- **Code highlighting** never inserts highlight.js's HTML: it is parsed into text and class names, which the preview renders as render tree spans and the editor as spans it builds itself, both escaping text and class names. A grammar an extension declares is checked data, its tokens limited to six names; an expression that backtracks badly can still block the page.

## Sanitizing part

[`sanitize`](../examples/security/sanitize.md) registers `cleanHtml` as a preview transform, so it cleans every render before the comparison with the page, also what render hooks produced, and removed markup doesn't count as a change.

```ts
import { sanitize } from './security/sanitize';

const preview = createPreview(element, doc, { parts: [sanitize] });
```

- **Removed elements**, with their content: `script`, `style`, `iframe`, `frame`, `frameset`, `object`, `embed`, `applet`, `portal`, `fencedframe`, `base`, `meta`, `link`, `template`, `form`. This covers SVG `<script>` and `<style>`, `<meta http-equiv="refresh">` redirects, and password forms on the page's origin.
- **Removed attributes**: every `on*` handler, `srcdoc`, `name` (overwrites `document` properties: DOM clobbering), `autofocus` (takes focus from the editor), and any attribute whose value contains `javascript:` or `vbscript:` (also SVG `<animate to=…>`). Values are compared case-insensitively and without control characters and whitespace, which browsers ignore in URLs (`java\tscript:`).
- **URL attributes** (`href`, `src`, `xlink:href`, `action`, `formaction`, `poster`, `background`, `cite`, `data`, `ping`): relative URLs, `#…`, `http:`, `https:`, `mailto:` and `tel:` stay; `data:image/…` only in `img src`; anything else is removed.
- **Kept**: `style` attributes (the renderer and KaTeX need them; a document can still lay a `position: fixed` element over the page, an accepted risk), `id` (anchors, see [url-api.md](url-api.md)), custom elements and their attributes (widgets registered by the host page).
- **Entities**: the cleaning runs on parsed nodes, after the HTML parser decoded entities, so `&#106;avascript:` is seen as `javascript:`.
- **Render hooks**: their output is cleaned like the rest, `{ raw }` nodes included, so a hook cannot bring script into the page either.
- **Widgets**: custom elements and their attributes stay, handlers go: the code comes from the page, the data from the document.
- Code inserting `renderPreviewHTML` output itself cleans it with `cleanHtml`.

With a Content Security Policy, the packages need `style-src 'unsafe-inline'`: the renderers emit `style` attributes, and so does KaTeX.

## Editor

- **Text-only editor pane**: the editor renders HTML tags as styled source text, never as live elements.
- **Inert content**: the editor contains no navigating links or clickable elements, enforced by rendering, not by event suppression.
- **Attribute allowlist**: inline HTML in the editor copies only `title`, `lang`, `dir`, `cite`, `aria-*` and `data-*` onto allowlisted tags. Editor parts may add only `class`, `title`, `aria-*` and `data-*` (not `data-md`) to the elements of extension nodes (`api.nodes.attributes`), escaped.

## What the event stream exposes

`document.observe(handler)` delivers every domain event of a document, its views and its root to whoever holds the document or a scope of it (see [embedding-bonsai.md](embedding-bonsai.md#311-domain-events)). Any code in the page that reaches the document can observe: a part, a widget, an extension, an agent. By default the stream carries:

- **URLs of resources**: `resource.requested`, `resource.loaded` and `resource.failed` name the URL of every text and module fetched through the document's resources, a private or signed URL included, and the error a failed request rejected with.
- **Command arguments and results**: `command.ran` and `command.failed` carry the `args` a command was run with and what it returned or threw.
- **The selection**: `view.selection` carries the offsets of the editor's selection whenever it changes: where the user is reading and writing.
- **Changes and who made them**: `document.change` carries the changes with their inserted text, the owner, the author and the document's location; `document.refused` who tried and who refused.
- **Shared widget state**: `widget.shared` carries the value a widget set.

A host restricts what can be observed at all with the document's filter, fixed when the document is created. An entry is a type or an area; `deny` wins over `allow`:

```ts
const doc = createDocument({ text, events: { deny: ['view.selection', 'resource.*', 'command.ran', 'command.failed'] } });
const strict = createDocument({ text, events: { allow: ['document.*', 'extension.*'] } });
```

An observer's own filter, `observe(handler, filter)`, narrows what that observer hears and never widens the document's.

Code that holds the document also publishes events of its own with `document.publish`. They carry the owner of the scope they were published through, as `source` the host the document was reached through (a view's name, `'root'`, `'document'`), and never a type in an area of bonsai's events (`document`, `syntax`, `command`, `resource`, `view`, `widget`, `item`, `root`, `grammar`, `extension`), which throws `event-type-reserved`. A scope's owner is a name, not a proof: any code holding the document can ask for a scope of any name.

The filter covers `observe` only. It is no sandbox: code in the page that holds the document still reads its text and location, and code that holds a view reads its selection. bonsai.md sets no filter.

## Loading in bonsai.md

- **Text only**: `#doc=`, `#<url>`, `#gist:` and `#jsdelivr:` load text, never code by themselves, except through the `<bonsai-extension>` declarations in it (Extensions below); what the text's HTML does in the preview is described above. A `#doc=` hash decodes to a JSON payload; remote fetch accepts only `http(s)`, enforces a timeout (`fetchText`'s `timeoutMs`) and a size cap, and normalizes line endings. A document's `source` (the fetched URL, or the `source` of a `#doc=` payload) is kept only as an absolute `http(s)` URL and only resolves relative links and images in the preview, a capability any absolute URL in the document already has. An anchor hash (`#<id>`) and the fragment of a remote URL (`#<url>#<id>`) are only looked up as element ids inside the preview (`CSS.escape`), never fetched or evaluated. The history entry's scroll position is validated as two finite numbers before use. Details in [url-api.md](url-api.md).
- **Extensions**: a `<bonsai-extension>` in a document's raw HTML (read from the AST, never from code spans or code blocks) imports its `src` module or its inline `<script type="module">`, and fetches its stylesheets; an item of the front matter's `bonsai: extensions:` imports its `src` the same way. A `src` the browser refuses to import (a host serving it as `text/plain`, like raw gists) is fetched with CORS and imported from a blob URL when it has a default export: any code a page can read, it can already run. Fetched text without one is never run: it installs as a stylesheet, scoped like the declaration's own. This is a deliberate code path.
  - **The module's code runs in the page.** Importing a module evaluates it, with everything a script of the page can do. The manifest it exports changes the order, not the trust: bonsai registers what the manifest declares (syntax on the document, grammars on the root, styles wrapped in `@scope` inside the root element, widgets, commands, view parts) before it calls `activate` with the root scoped to the extension, but the declared rules, grammars, widgets, commands and parts are the extension's code too.
  - **No isolation is part of bonsai.** An extension runs in no iframe and no worker. A scope is ownership, not a sandbox: it takes back what an extension registered through bonsai, not what its code did to the page.
  - **A removed extension's `import()` can't be aborted.** When a declaration goes while its module still loads, the fetches are aborted, but a pending `import()` completes: the module is evaluated, its result is dropped, and bonsai reads and calls nothing of it.
  - **Restricting what loads**: every module and stylesheet comes through the document's resources. An embedder passes its own to `createDocument({ resources })` (`fetchText`, `importModule`, `importCode`) to allow, deny or cache; see [embedding-bonsai.md](embedding-bonsai.md#39-location-and-resources).
  - **Headless**: creating a document loads nothing. `applyExtensions(document)`, for a document without a root, imports the modules the document declares, through the same resources, and registers the `syntax` of their manifests; it calls no function of an extension, though importing a module evaluates it, and the rules of a registered syntax run when the document parses.
- **Document stylesheets**: bonsai.md's preview installs the `documentStyles` part of `@bonsai/preview`: a document's `<style>` is wrapped in `@scope` and moved to the top level of the preview, so it can't restyle the editor or the page. A `<link rel="stylesheet">` never reaches the page as a link: it is fetched through the document's resources (`document.resources.fetchText`, by default `fetch`: the browser's CORS rules apply) and inlined, scoped the same way. A preview without the part inserts both as written.

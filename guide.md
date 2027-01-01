# Bonsai user guide

Bonsai is a markdown editor that runs in your browser at <https://bonsai.md>. It has no toolbars, menus, accounts, or settings screens. You open the page and start typing.

## Getting started

1. Open <https://bonsai.md>.
2. Type. The logo fades away once you start.
3. Close the tab whenever you like. Bonsai saves as you type, and your text, caret position, and view are back the next time you open the page.

Clicking the logo on an empty page opens this guide. When you're done reading, press ⇧⌘⌫ to clear the page and start writing. If you forget a shortcut, hold ⌘ for a second and Bonsai lists the most useful ones.

Your document is stored only in this browser. There is no server copy and no sync between devices. To move a document to another device or person, share a link (see [Sharing](#sharing)).

Each tab has **its own document**. Reloading a tab keeps its document, and a duplicated tab starts with a copy. The back button returns to the documents you had in that tab before opening a link. Opening Bonsai in a new tab brings back a document of the tab you closed most recently, then the next, until none is left and the page starts empty. A document cleared to an empty page is not kept once its tab is closed. The same document open in two tabs is two copies: edits in one don't show up in the other.

The mouse pointer hides after two seconds without movement and comes back when you move the mouse.

Your browser's spell check marks misspelled words as you type. It leaves out code, math, and front matter, whose words aren't prose.

## Keyboard shortcuts

On Windows and Linux, use Ctrl wherever this guide says ⌘.

### Writing

| Shortcut | What it does |
|---|---|
| ⌘B | Bold the selection (`**text**`), or remove bold |
| ⌘I | Italicize the selection (`_text_`), or remove italics |
| ⌘Z / ⇧⌘Z | Undo / redo, while the caret is in the editor |
| ↩ in a list or quote | Start the next item or quote line. On an empty item, step out one level |
| ⇥ / ⇧⇥ | Indent / outdent by two spaces. On a list item, nest it under the item above / move it back up to the parent list |
| ⇧↩ | Line break inside a paragraph (inserts `<br>`) |

Bonsai also completes some typing for you:

- Typing `` ` ``, `(`, `[`, or `{` inserts the closing character and puts the caret between them. If you then type the closing character, Bonsai steps over the one already there.
- Typing `` ` `` right before a word inserts just the one backtick. That way you can write code first and add the backticks around it afterwards.
- Select text and type `` ` `` or `$` to turn it into code or math. Within a line you get `` `code` `` or `$math$`. If the selection spans several lines, the whole lines go into a code block or a `$$` math block.
- Pressing ↩ after a fence that opens a block (```` ``` ````, `~~~`, or `$$`) adds the closing fence below. On the first line of a block that is already closed, even an empty one, ↩ just starts a new line inside it.
- Typing `>` to finish an HTML tag such as `<mark>` adds the closing `</mark>` after the caret.

### Views and document

| Shortcut | What it does |
|---|---|
| ⇧⌘P | Switch views: editor → split → preview → editor |
| ⇧⌘0 | Turn scroll sync on or off in split view |
| ⌘S | Copy a share link for the document |
| ⇧⌘⌫ | Clear the document |

Forgot a shortcut? Hold ⌘ for a second and this list shows up. The keys you are holding light up, so press ⇧ to see which shortcuts use it. Let go of ⌘ or press any other key, and it goes away.

## Views

Bonsai has three views. Press ⇧⌘P to go to the next one.

- **Editor**: the text alone. Markdown is styled as you type, but the symbols stay visible.
- **Split**: the editor and the formatted preview together. If the window is at least as wide as it is tall, the preview is on the right. Otherwise it is below the editor. Resizing the window or rotating a tablet switches the layout right away.
- **Preview**: the formatted document alone. When you go back to the editor, your caret is where you left it.

In split view, the editor and preview scroll together so the same passage stays in view in both. Press ⇧⌘0 to turn this off or back on. Bonsai remembers the setting.

## Sharing

Press **⌘S**, or tap the share button that appears when you touch the screen on a phone or tablet. "Link copied!" confirms that a link is on your clipboard.

The **whole document is inside the link**, compressed. Nothing is uploaded. This means:

- Anyone who has the link can read the document. Share it like you would share the text.
- The link is a snapshot. Later edits don't change it, so press ⌘S again to share a newer version.
- Longer documents make longer links.

A shared link opens in preview. Press ⇧⌘P to edit.

> **Opening a document link replaces the document in that tab.** Your previous document is still there: press the browser's back button to return to it, edits included.

## Opening markdown from the web

Put `#` and a web address after `https://bonsai.md/?` to open a markdown file in Bonsai:

```text
https://bonsai.md/?#https://raw.githubusercontent.com/user/repo/main/README.md
```

GitHub Gists have a shorter form:

```text
https://bonsai.md/?#gist:<gist-id>/<file-name>
https://bonsai.md/?#gist:<gist-id>@<revision>/<file-name>
https://bonsai.md/?#gist:<user>/<gist-id>/<file-name>
https://bonsai.md/?#gist:<user>/<gist-id>@<revision>/<file-name>
```

The file name is always required. Without `@<revision>` you get the file's latest version; with it, the file in that revision, named by its full 40-character hash.

Files in public GitHub repositories and npm packages have a short form too. They come from the [jsDelivr](https://www.jsdelivr.com) network:

```text
https://bonsai.md/?#jsdelivr:gh/<user>/<repository>/<path>
https://bonsai.md/?#jsdelivr:gh/<user>/<repository>@<version>/<path>
https://bonsai.md/?#jsdelivr:<package>@<version>/<path>
```

`<version>` is a version, tag, branch or commit. Without it you get the latest version, which can be up to a week old in your browser. Add a heading to open the file there, as in `#jsdelivr:gh/octo/docs/README.md#install`.

The short forms also work in an extension's `src` and in a style sheet's `href`.

Things to know:

- The file opens in preview and replaces your current document.
- Once the file is open, the address reads `https://bonsai.md/?src=` and the file's address. Copy it to share the file. A link of that form opens the file too.
- Reloading the page loads the file's latest version, until you edit it. Your first edit removes `src=…` from the address, and from then on reloading keeps your edits.
- Only `http` and `https` addresses work. The server must allow other websites to load the file. GitHub raw files and Gists do.
- Bonsai waits at most 10 seconds and loads at most 1 MB.
- If loading fails, Bonsai starts with an empty document. The address keeps the file's address, so reloading tries again. The document you had in that tab isn't lost: press the browser's back button to get it back.

Links and images in the file that point to neighboring files, such as `[Setup](docs/setup.md)` or `![Logo](img/logo.png)`, work as they do on the file's own site. Clicking such a link opens that file in Bonsai and replaces your current document. The browser's back and forward buttons take you between the files you opened this way, and back to where you were in each. A link to a heading in another file, such as `[Setup](docs/setup.md#install)`, opens the file at that heading. A file you return to shows your edits to it. Reloading the page keeps the file you are on, with your edits. A link you share keeps track of where the file came from, so its links still work for the person who opens it.

## Opening markdown files on your Mac

To open the markdown files on your Mac in Bonsai, run this in the Terminal app:

```text
curl -fsSL https://bonsai.md/bin/install-macos | sh
```

It installs two things:

- `Bonsai.app` in the `Applications` folder of your home folder, the default app for markdown files. Double-click a `.md` file in Finder or type `open notes.md`, and it opens in Bonsai. If macOS keeps your old default, select a `.md` file in Finder, choose **Get Info**, pick **Bonsai** under **Open with**, and click **Change All**.
- The `bonsai` command in `~/.local/bin`. If the installer asks you to, add that folder to your `PATH`.

The `bonsai` command turns markdown into a document link, like a shared link, and back:

```text
bonsai c notes.md                     prints the link to notes.md
open "$(bonsai c notes.md)"           opens notes.md in your browser
pbpaste | bonsai c | pbcopy           turns copied text into a link
bonsai x 'https://bonsai.md/?#doc=…'  prints the text of a link
pbpaste | bonsai x > notes.md         saves a copied link as notes.md
```

Without a file name, `bonsai c` reads the text piped to it. Without a link, `bonsai x` reads the link piped to it. `bonsai x` works with shared links and links made by `bonsai c`, not with links to files on the web. `bonsai --help` lists the commands.

Run the installer again to update. To uninstall, pick another app for `.md` files the same way, then delete `Bonsai.app` and `~/.local/bin/bonsai`.

Things to know:

- It needs macOS 15 or later.
- The file opens in preview and replaces your current document.
- Your edits stay in the browser. Bonsai never changes the file.
- Links and images that point to neighboring files don't work.
- The file's text is part of the link, so it ends up in your browser history.

## Linking to a heading

Every heading in the preview gets an address made from its text. `## Getting Started` becomes `#getting-started`. If two headings have the same text, the second gets `-1` added, the third `-2`, and so on.

- Inside a document, `[see below](#getting-started)` jumps to that heading when clicked in the preview. The browser's back button returns to where you were.
- `https://bonsai.md/#getting-started` opens your saved document and scrolls to the heading if the preview is showing. In the editor-only view it does nothing.

## Link options

Add these to the address after `?` to choose how Bonsai opens. They also become your saved settings.

| Option | Values | Effect |
|---|---|---|
| `previewMode` | `0` editor, `1` preview, `2` split | Opening view |
| `scrollSync` | `0` off, `1` on | Scroll sync in split view |
| `caretPosition` | a number, `0` or more | Where the caret starts, counted in characters |

Examples:

```text
https://bonsai.md/?previewMode=2
https://bonsai.md/?previewMode=2&scrollSync=0
https://bonsai.md/?previewMode=2#gist:<gist-id>/<file-name>
```

Invalid values are ignored.

## Clearing the document

**⇧⌘⌫** empties the page. "Fresh mind" confirms that it worked. Whenever the document becomes empty in the preview-only view, Bonsai switches back to the editor.

> Clearing also erases undo history. **You can't undo it.** Press ⌘S first if you might want the text back.

## Printing and PDF

Use your browser's print command (⌘P). Bonsai prints only the formatted document, whatever view you are in. To save a PDF, choose "Save as PDF" in the print dialog.

## Markdown you can use

Bonsai supports standard markdown (CommonMark) and the GitHub additions:

| You type | You get |
|---|---|
| `# Title`, `## Section` | Headings |
| `**bold**`, `_italic_`, `~~struck~~` | **bold**, _italic_, ~~struck~~ |
| `` `code` `` | Inline code |
| ```` ``` ```` on its own line | A code block. Add a language to color it, see [Code](#code) |
| `- item`, `1. item` | Lists. Numbered lists inside numbered lists switch to 1. → i. → a. |
| `- [ ] task`, `- [x] done` | Task lists |
| `> quote` | Quotes |
| `[text](https://…)` | Links. Plain `https://…`, `www.…`, and email addresses become links on their own |
| `![alt text](image.png)` | Images |
| `\| a \| b \|` with a `\|---\|---\|` row below | Tables |
| `---` | A horizontal rule |

### Math

Bonsai displays math written in LaTeX:

```markdown
Euler: $e^{i\pi} + 1 = 0$

$$
\int_0^1 x^2 \, dx = \frac{1}{3}
$$

$$1, 1, 2, 3, 5, 8, \dots$$
```

Inline math goes between single `$` signs on one line. Block math goes between `$$` lines, between `$$` and `$$` on a line of its own, or from a line starting with `$$` to a line ending with `$$`, without a blank line between them. Chemistry and units work too: `$\ce{H2O}$`, `$\pu{12 cm}$`. To write a plain dollar sign, type `\$`. Code wins over math: a dollar sign before `` `$x$` `` on the same line doesn't pull the code into math.

### Diagrams

Write a diagram in [Mermaid](https://mermaid.js.org) syntax in a code block named `mermaid`, and the preview draws it:

````markdown
```mermaid
flowchart LR
    Idea --> Draft --> Done
```
````

Flowcharts, sequence diagrams, class, state and entity relationship diagrams, Gantt charts, pie charts, mind maps and the other Mermaid diagram types work. The editor shows the source, colored. The first diagram takes a moment while Bonsai loads Mermaid. While you change a diagram, the preview keeps showing the last one it drew; if Mermaid can't read the source, Mermaid's message appears below it.

### Code

Name the language after the opening fence, and Bonsai colors the code in the editor and in the preview:

````markdown
```python
def greet(name):
    return f"Hello, {name}"
```
````

Bonsai knows the languages GitHub colors, by the same names: `js`, `ts`, `python`, `rust`, `go`, `java`, `c`, `cpp`, `lisp`, `sql`, `json`, `yaml`, `html`, `css`, `bash`, `diff` and over a hundred more. Capital letters don't matter. The colors appear a moment after you first use a language, while Bonsai loads it. Code in a language Bonsai doesn't know stays plain, unless an [extension](#extensions) teaches it the language.

### Footnotes and abbreviations

```markdown
Bonsai is quiet.[^1]

[^1]: Mostly.

The HTML spec is long.

*[HTML]: HyperText Markup Language
```

Footnotes are numbered in the preview and link to their text. An abbreviation shows its full form when you hover over the word.

### HTML

Some HTML tags, such as `<mark>`, `<b>`, and `<sub>`, are styled in the editor too. All HTML appears in the preview, so you can make a fold-out section:

```markdown
<details>
<summary>Spoiler</summary>

Markdown works in here when blank lines surround it.

</details>
```

The preview shows HTML as written, including event handlers such as `onclick`, embedded frames and forms; only `<script>` elements don't run.

A document's style sheets, `<style>` and `<link rel="stylesheet">`, style its preview only, never the editor or the rest of the page. Write selectors for what is inside the preview, such as `h1` or `table td`; `:scope` styles the preview itself, for example `:scope { --bonsai-color-text: navy; }`. They beat Bonsai's own styles whatever the selector, so `p { margin: 0; }` is enough. Selectors starting at `body` or `:root` match nothing. A linked style sheet loads only from a server that allows it (CORS); `@import` doesn't work. Open documents from people you trust: a shared document can run code in Bonsai.

### Extensions

A document can change Bonsai while it is open, for example to turn the preview into slides. It declares an extension with a `<bonsai-extension>` element:

```markdown
<bonsai-extension src="https://example.com/slides.js"></bonsai-extension>
<bonsai-extension src="gist:<user>/<gist-id>/slides.js"></bonsai-extension>
<bonsai-extension src="jsdelivr:<package>@<version>"></bonsai-extension>
```

Or list them in the document's front matter:

```markdown
---
bonsai:
  extensions:
  - https://example.com/slides.js
  - gist:<user>/<gist-id>/slides.js
  - jsdelivr:<package>@<version>
---
```

With `jsdelivr:`, an npm package made for Bonsai usually needs no file name: Bonsai loads the file the package names as its default. If that doesn't work, add the file, as in `jsdelivr:<package>@<version>/dist/index.js`.

Bonsai loads the extension's module and its `<style>` and `<link rel="stylesheet">` children. It doesn't show the declaration in the preview. When you remove the declaration, everything the extension added goes away. When you change it, Bonsai loads it again once you pause typing. The styles apply only to Bonsai's editor and preview, not to the rest of the page. Keep blank lines out of a declaration: a blank line ends the HTML in markdown. An extension listed in the front matter loads like a `<bonsai-extension>` with only `src`; use the element to give it attributes or inline styles. A `src` may also point to a CSS file, such as a gist holding only CSS: Bonsai loads it as the extension's style sheet. An extension can be styles alone, a `<bonsai-extension>` with only a `<style>` inside: when CSS can do what you want, such as highlighting the paragraph under the mouse, prefer it to a script.

To write an extension, export an object from the module as its default export: a manifest that lists what the extension adds, such as `syntax`, `grammars` for the code in fences, `styles`, `widgets`, `commands`, a part for the editor or the preview under `views`, and an `activate` function for the rest. A module that exports a function instead doesn't load, and Bonsai says how to change it.

An extension runs code in Bonsai, like any HTML in a shared document. Open documents from people you trust.

### Front matter

A block between two `---` lines at the very top of a document counts as metadata. It is hidden in the preview. Bonsai reads it as YAML and uses the keys under `bonsai:`, so far `extensions:` (see Extensions); other keys, such as `title` or `author`, are for other tools. Bonsai understands the YAML front matter usually holds: nested keys and lists, `[a, b]`, quoted text and `|` or `>` text blocks. When it can't read the block, for example because of anchors (`&name`) or tabs as indentation, it loads none of the block's extensions and says why in the browser console.

### Line breaks

A new line in your text is a new line in the preview, as in GitHub comments. Leave an empty line between paragraphs. Ending a line with two spaces or a backslash changes nothing. Inside a table cell, press **⇧↩** to insert a line break.

## For developers and agents

Bonsai is also a set of packages for building markdown editors, and agents can work inside this page. The documentation opens here like this guide:

- [API overview](docs/api.md): what the packages export
- [Embedding Bonsai](docs/embedding-bonsai.md): the full reference
- [Markdown dialect](docs/markdown.md): the markdown Bonsai understands
- [URL API](docs/url-api.md): the links and parameters described above, in detail

Agents find every document and skill listed in [llms.txt](llms.txt).

## Privacy

- Your document stays in your browser and in any links you share. Bonsai has no server that stores text.
- Bonsai contacts another website only when you open a link that points to a remote file.
- Clearing your browser's site data for bonsai.md deletes your document.

## License

Bonsai is not open source. Daniel Dietrich owns bonsai.md, its packages, docs and examples and reserves all rights; the [license](docs/license.md) has the details.

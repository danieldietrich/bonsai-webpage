# security/sanitize.ts

An example on bonsai's public API, tested with the packages. A module it imports with `./` or `../` has its page beside this one.

```ts
import type { Part } from '@bonsai/core';
import type { PreviewAPI } from '@bonsai/preview';

/**
 * Cleaning of HTML headed for the preview, for pages that show untrusted documents. Markdown
 * documents carry raw HTML, and documents arrive through shared links, so the cleaning removes
 * everything that runs script, embeds other documents, navigates, submits or styles the page.
 * Runs on parsed nodes, after the browser decoded entities, so encoded schemes
 * (`&#106;avascript:`) are seen as written.
 *
 * Kept: `style` attributes (the renderer and KaTeX need them), `id` (anchors), custom elements
 * and their attributes (widgets registered by the host page).
 */

/** Cleans every preview update before it reaches the page, also a custom `render`'s output. */
export const sanitize: Part<PreviewAPI> = (api) => {
    api.transform(cleanHtml);
};

/** Removed together with their content. Compared lowercase, so SVG `<script>` and `<style>` match too. */
const REMOVED_ELEMENTS = new Set([
    'script', 'style', 'iframe', 'frame', 'frameset', 'object', 'embed', 'applet', 'portal', 'fencedframe',
    'base', 'meta', 'link', 'template', 'form',
]);

/**
 * Removed from every element: `srcdoc` embeds a document, `name` overwrites `document`
 * properties (DOM clobbering), `autofocus` takes focus from the editor.
 */
const REMOVED_ATTRIBUTES = new Set(['srcdoc', 'name', 'autofocus']);

/** Attributes holding a URL: only the schemes in `ALLOWED_SCHEMES`, or none (relative, `#…`). */
const URL_ATTRIBUTES = new Set(['href', 'src', 'xlink:href', 'action', 'formaction', 'poster', 'background', 'cite', 'data', 'ping']);
const ALLOWED_SCHEMES = new Set(['http', 'https', 'mailto', 'tel']);

const SCHEME = /^([a-z][a-z0-9+.-]*):/i;
/** In any attribute, e.g. SVG `<animate to="javascript:…">`. */
const SCRIPT_SCHEME = /javascript:|vbscript:/i;
const DATA_IMAGE = /^data:image\//i;

/** Removes script-capable and page-changing markup from `content`, in place. */
export function cleanHtml(content: DocumentFragment): void {
    for (const element of content.querySelectorAll('*')) {
        if (REMOVED_ELEMENTS.has(element.localName.toLowerCase())) {
            element.remove();
            continue;
        }
        for (const { name, value } of [...element.attributes]) {
            if (!isAllowedAttribute(element, name.toLowerCase(), value)) element.removeAttribute(name);
        }
    }
}

function isAllowedAttribute(element: Element, name: string, value: string): boolean {
    if (name.startsWith('on') || REMOVED_ATTRIBUTES.has(name)) return false;
    // Browsers ignore tabs, newlines and other control characters in URLs: `java\tscript:` runs.
    const compact = value.replace(/[\u0000- ]/g, '');
    if (SCRIPT_SCHEME.test(compact)) return false;
    if (!URL_ATTRIBUTES.has(name)) return true;
    const scheme = SCHEME.exec(compact)?.[1].toLowerCase();
    if (scheme === undefined || ALLOWED_SCHEMES.has(scheme)) return true;
    return name === 'src' && element.localName === 'img' && DATA_IMAGE.test(compact);
}
```

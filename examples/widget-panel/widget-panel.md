# widget-panel/widget-panel.ts

An example on bonsai's public API, tested with the packages. A module it imports with `./` or `../` has its page beside this one.

```ts
/**
 * A panel showing the document's widgets as a view of its own, one after another: a view
 * hosting widgets with `view.widgets`. It renders a `<bonsai-widget kind key>` host per fence of
 * a kind it shows and keeps it by key, so a widget keeps its state while the text changes.
 */
import type { BonsaiDocument, Dispose, Part, View } from '@bonsai/core';
import { createViewHost } from '@bonsai/view';

/** Root class of the panel element, styled in `style.css`. */
const PANEL_CLASS = 'bonsai-widget-panel';

export interface WidgetPanelOptions {
    /** The widget kinds the panel shows, `'*'` every registered kind. Default: every kind. */
    widgets?: '*' | readonly string[];
    parts?: readonly Part<View>[];
}

export function createWidgetPanel(element: HTMLElement, document: BonsaiDocument, options: WidgetPanelOptions = {}): View {
    element.classList.add(PANEL_CLASS);
    /** Hosts by fence key, each with the `Dispose` of its mount. */
    const hosts = new Map<string, { readonly host: HTMLElement; readonly unmount: Dispose }>();
    let view: View | undefined;

    function render(): void {
        if (!view) return;
        const fences = document.widgets.fences().filter(fence => view!.widgets.shows(fence.kind));
        const keys = new Set(fences.map(fence => fence.key));
        for (const [key, { host, unmount }] of hosts) {
            if (keys.has(key)) continue;
            unmount();
            host.remove();
            hosts.delete(key);
        }
        fences.forEach(({ kind, key }, index) => {
            let entry = hosts.get(key);
            if (!entry) {
                const host = element.ownerDocument.createElement('bonsai-widget');
                host.setAttribute('kind', kind);
                host.setAttribute('key', key);
                element.insertBefore(host, element.children[index] ?? null);
                entry = { host, unmount: view!.widgets.mount(host) };
                hosts.set(key, entry);
            } else if (element.children[index] !== entry.host) {
                // Fences changed order: the only move, an edit around a fence keeps its host in place.
                element.insertBefore(entry.host, element.children[index] ?? null);
            }
        });
    }

    const host = createViewHost<View>(element, document, {
        parts: options.parts,
        widgets: options.widgets ?? '*',
        widgetsChanged: render,
        members: () => ({
            reveal: () => {},
            visibleRange: () => ({ from: 0, to: document.text.length }),
            scrollAnchors: () => [],
        }),
    });
    view = host.view;
    host.add(document.on('change', render));
    host.add(() => {
        for (const { host: widgetHost } of hosts.values()) widgetHost.remove();
        hosts.clear();
        element.classList.remove(PANEL_CLASS);
    });
    render();
    return view;
}
```

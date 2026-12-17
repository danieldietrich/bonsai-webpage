# widget-panel/widget-panel.ts

An example on bonsai's public API, tested with the packages. A module it imports with `./` or `../` has its page beside this one.

```ts
/**
 * A panel showing the document's widgets as a view of its own, one after another: a view
 * hosting widgets with `view.widgets`. It renders a `<bonsai-widget kind>` host per fence of
 * a kind it shows and keeps it by fence, so a widget keeps its state while the text changes.
 */
import type { BonsaiDocument, Dispose, Part, View, Widget, WidgetFence } from '@bonsai/core';
import { createViewHost } from '@bonsai/view';

/** Root class of the panel element, styled in `style.css`. */
const PANEL_CLASS = 'bonsai-widget-panel';

export interface WidgetPanelOptions {
    /** The widgets the panel shows, registered on it; more with `view.widgets.register`. */
    widgets?: readonly Widget[];
    parts?: readonly Part<View>[];
}

export function createWidgetPanel(element: HTMLElement, document: BonsaiDocument, options: WidgetPanelOptions = {}): View {
    element.classList.add(PANEL_CLASS);
    /** Hosts by fence, each with the `Dispose` of its mount: a fence is the same object through edits. */
    const hosts = new Map<WidgetFence, { readonly host: HTMLElement; readonly unmount: Dispose }>();
    let view: View | undefined;

    function render(): void {
        if (!view) return;
        const fences = view.widgets.fences();
        const shown = new Set(fences);
        for (const [fence, { host, unmount }] of hosts) {
            if (shown.has(fence)) continue;
            unmount();
            host.remove();
            hosts.delete(fence);
        }
        fences.forEach((fence, index) => {
            let entry = hosts.get(fence);
            if (!entry) {
                const host = element.ownerDocument.createElement('bonsai-widget');
                host.setAttribute('kind', fence.kind);
                element.insertBefore(host, element.children[index] ?? null);
                entry = { host, unmount: view!.widgets.mount(host, fence) };
                hosts.set(fence, entry);
            } else if (element.children[index] !== entry.host) {
                // Fences changed order: the only move, an edit around a fence keeps its host in place.
                element.insertBefore(entry.host, element.children[index] ?? null);
            }
        });
    }

    const host = createViewHost<View>(element, document, {
        name: 'widget-panel',
        parts: options.parts,
        widgetsChanged: render,
        members: () => ({
            reveal: () => {},
            visibleRange: () => ({ from: 0, to: document.text.length }),
            scrollAnchors: () => [],
        }),
    });
    view = host.view;
    for (const widget of options.widgets ?? []) view.widgets.register(widget);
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

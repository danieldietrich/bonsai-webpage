# write-widget

- Markdown is the widget's state, so a document with widgets stays shareable, diffable and editable as text, and agents generate UI and data together.
- A bonsai-owned host instead of `customElements.define`: custom element definitions are global and can never be removed or redefined, which breaks removal and iteration.
- The widget fills a fresh element in the light DOM of the host: the view's patching never touches the host's children, a remount replaces only that element, and ARIA references, focus, forms, selection and find-in-page work as on any page.
- Styles come with the widget in the `bonsai.widget` cascade layer: it beats the view's CSS without specificity tricks and inherits what it leaves unset, documents and pages still override it.
- Views opt in to kinds: the preview shows every kind, the editor none, because every editor block's `textContent` must equal the source; an editor part can still host widgets outside the text.
- Hosts are matched by the fence's key, so text typed around a fence keeps the widget's live DOM.
- A widget writes only its own fence so several widgets and agents edit one document without clobbering each other.
- CSS before script inside a widget: state the browser tracks (hover, checked, open) needs no listener to keep in sync and nothing to remove in `dispose`.

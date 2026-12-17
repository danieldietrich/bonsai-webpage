# write-widget

- Markdown is the widget's state, so a document with widgets stays shareable, diffable and editable as text, and agents generate UI and data together.
- A bonsai-owned host instead of `customElements.define`: custom element definitions are global and can never be removed or redefined, which breaks removal and iteration.
- The widget fills a fresh element in the light DOM of the host: the view's patching never touches the host's children, a remount replaces only that element, and ARIA references, focus, forms, selection and find-in-page work as on any page.
- Styles come with the widget in the `bonsai.widget` cascade layer: it beats the view's CSS without specificity tricks and inherits what it leaves unset, documents and pages still override it.
- A kind is registered per view: registering is what makes a view show it, so one document shows a fence as a widget in one view and as text in another without a second switch. The editor always shows fences as text, because every editor block's `textContent` must equal the source; an editor part can still host widgets outside the text.
- A fence is identified by a tracked range and handed out as one object, the public string key is gone: tracking fences is useful for several agents sharing the same state. Text typed around a fence keeps the widget's live DOM. A fence's range never drops on edit: shared state is expected to be edited by people and agents, also concurrently.
- One programmatic way to register a kind, on the view; an extension declares `widgets` in its manifest for every view of the root.
- A widget writes only its own fence so several widgets and agents edit one document without clobbering each other.
- CSS before script inside a widget: state the browser tracks (hover, checked, open) needs no listener to keep in sync and nothing to remove in `dispose`.

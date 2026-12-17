# embed-bonsai

- The document is the kernel and the views are adapters on it, so wiring is three calls and any number of views stay in sync without app code.
- The example stays because the three calls are the whole contract and a rule list alone would leave the argument order ambiguous.
- Missing CSS custom properties is the most likely silent failure for an embedder: the package CSS has no fallbacks by design.
- The full reference is linked as a bonsai.md URL: the skill travels with npm, the docs are served by the site.
- Security is opt-in since bonsai.md runs without guardrails; embedders showing untrusted text add it themselves.
- The root is named only for extensions and agents: it is what they talk to, and an embedder without them holds its instances directly. It takes the document and the views as instances, which keeps it free of the editor and the preview.
- Loading is described on the document: it knows where it was loaded from, one truth for the base of relative links, extensions and stylesheets, and it holds its resources, so everything following it uses the same one, a test or a host replaces it in one place, and a headless `applyExtensions(document)` needs no further argument.
- Read-only goes through `refuse` and has no option of its own: a load asks the checks also when only the location changes, with kind `'load'` and no changes, and read-only documents are supported that way.
- The timeout is an option of `fetchText`, the resources own the timer and fail with a structured `fetch-timeout`: a timeout on loading content is what a headless agent needs too. Wrapping the abort in an app's loader would give headless agents nothing; turning every abort into an error would be noise where the abort is the caller's own intent.
- Events are named for embedders because bonsai emits domain-level events as one stream, also for a headless document, so that every event can be a trigger for an agent; low-level events are left out, an optional allow/deny filter controls what can be observed, selection changes are included and resource events expose URLs by default.
- A destroyed view or root throws on use, a disposed scope stays silent, and a view's document outlives the view.
- The compose example is named because it shows what documents, tracked ranges, `refuse` and edits on behalf of an author make possible together.

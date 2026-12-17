# write-view

- The editor and the preview are built on `createViewHost` too, so a custom view gets the same ownership, error reporting and teardown, and parts written against `View` work on it.
- Members are built per owner, not once: a registration made through a scope belongs to that scope's owner and goes with it, as in the built-in views.
- `View` keeps `reveal`, `visibleRange` and `scrollAnchors` required, so scroll sync and agents work against every view; a view without layout answers with the whole text and no anchors.
- A root takes views as instances, created and placed by whoever assembles it: that keeps the root free of the editor and the preview, and view mode and layout are the app's.
- A view publishes domain-level events only: bonsai emits what happens at application level as one stream so that every event can be a trigger for an agent, and leaves low-level events (rendering, DOM patching, key dispatch, DOM queries) out.
- A destroyed view throws on use, not recoverable, and its document outlives it; a disposed scope stays silent.

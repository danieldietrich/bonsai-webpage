# write-view

- The editor and the preview are built on `createViewHost` too, so a custom view gets the same ownership, error reporting and teardown, and parts written against `View` work on it.
- Members are built per owner, not once: a registration made through a scope belongs to that scope's owner and goes with it, as in the built-in views.
- `View` keeps `reveal`, `visibleRange` and `scrollAnchors` required, so scroll sync and agents work against every view; a view without layout answers with the whole text and no anchors.
- The bonsai.md root places extra views in panes outside its grid: the view mode (`editor`, `split`, `preview`) stays as it is, and scroll sync stays between editor and preview.

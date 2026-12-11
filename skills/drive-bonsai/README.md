# drive-bonsai

- Served from bonsai.md so an agent running in the page fetches its instructions from the same origin, next to the consumer skills.
- The root is found through the DOM, not a global: a page may hold several roots, each `<bonsai-root>` element carries its own.
- the root names editor and preview: the document's `views` list is in attach order, which an agent would have to guess.
- One scope on the root instead of one per view: an agent disposes all it did with one call, and can't forget a view.
- The view mode changes through a command: an agent and a key take the same path, and the mode attribute, focus and scroll sync follow.
- Everything goes through a scope because the page has no guardrails: the scope is the only way to take back what an agent did.
- Commands instead of synthetic key events: keys are user configuration, command ids are a stable contract.

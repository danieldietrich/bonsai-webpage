# write-part

- One skill for syntax, document, editor and preview parts because writing a feature usually touches several and shares one `name`. The part files load only when the agent writes that part.
- Parts stay separate modules so an editor-only app carries no preview code.
- Lives in `@bonsai/core` because every editor or preview install pulls core in, so the skill is always present.
- "Part", not "extension": the word extension is kept for parts loaded as modules into bonsai.md, and syntax is called syntax.
- The host a part receives is scoped to it: registrations through it are the part's, also after `await`, so an agent never collects disposers and a scope takes back everything an owner installed. A part returns nothing; `host.add` is the one way for resources outside bonsai.
- Errors in code bonsai calls later go to `document.on('error')` with the owner, so one broken part can't stop the others or the render.
- The removal test catches the most common runtime bug: a part that leaves listeners, decorations or DOM behind.
- Signatures stay in the docs (https://bonsai.md/docs/api.md, https://bonsai.md/docs/embedding-bonsai.md) and the packages' types; the skill holds only what they cannot say. References point to the example pages bonsai.md serves, because the repository is private.

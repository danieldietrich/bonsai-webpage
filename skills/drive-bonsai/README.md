# drive-bonsai

- Served from bonsai.md so an agent running in the page fetches its instructions from the same origin, next to the consumer skills.
- The root is found through the DOM, not a global: a page may hold several roots, each `<bonsai-root>` element carries its own.
- The root holds the views by name, in bonsai.md `editor` and `preview`: the document knows no view, and an agent never guesses which view is which.
- `manifest()` lists the commands with their target and `run` takes the target: a command is registered on the view or root it acts on, so two editors never compete for an id and no rule picks a view for the agent.
- One scope on the root instead of one per view: an agent disposes all it did with one call, and can't forget a view.
- The view mode changes through a command: an agent and a key take the same path, and the mode attribute, focus and scroll sync follow. It is read from the root element's `mode` attribute: view mode and layout are the app's, not the root's.
- Errors are read by `code` and `fixes`: every error of bonsai is structured, and recoverable means one of the fixes makes the same intent succeed.
- A widget fence is held as an object, not by offsets: fences are followed by tracked ranges because tracking them is useful for several agents sharing the same state, and a fence's range never drops on edit, since shared state is expected to be edited by people and agents, also concurrently.
- Everything goes through a scope because the page has no guardrails: the scope is the only way to take back what an agent did.
- Commands instead of synthetic key events: keys are user configuration, command ids are a stable contract.
- Observing instead of polling: bonsai emits what happens at application level as one stream of domain events, so that every event can be a trigger for an agent. Low-level events (rendering, DOM patching, key dispatch, DOM queries) are not in it.
- Actions are found as commands and heard as `command.ran`: every user-triggerable action is a command, so share, clear, view mode and scroll sync need no events of their own.
- A destroyed view or root throws on use, not recoverable, while a disposed scope stays silent and the document outlives its views: the skill tells an agent to let go and find the root again.

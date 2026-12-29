# Initiatives from before streams

An `initiatives/<slug>/` whose `status.md` says `state: active` or `paused` and that no stream diary references goes on until closed. Never open a new one; it can still become a stream when the CEO asks.

- Work moves: rewrite `status.md` to the current fact and set `updated`; history to its `log.md`; update its line in `initiatives/README.md`; same commit.
- The CEO says it is over: write `## Summary` (3-5 lines), set `state: done` or `dropped` and `updated`, update its index line, remove its line from `company/state.md`. Move the folder to `archive/` only with the CEO's OK (`${CLAUDE_PLUGIN_ROOT}/schemas/document.md`, "Archiving").

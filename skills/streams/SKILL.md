---
name: streams
description: Track long-running subjects as streams in a ceo-of-agents hq. Use when an item opens or closes, a decision is recorded, work or a scheduled result arrives, or the CEO asks where they stand on a subject, says it is over, wants it reopened, merged or split, or asks to find streams.
user-invocable: false
allowed-tools: Read Grep Glob Edit Write Bash(git remote) Bash(git remote -v) Bash(git pull) Bash(git pull --ff-only) Bash(git status:*) Bash(git add:*) Bash(git commit:*) Bash(mkdir:*) Bash(ls:*) Bash(wc:*) Bash(date:*)
---

# streams: the subjects that go on

The CEO sees a stream's title (a noun, 1 to 4 words) and `line`. `question` is internal: show it only to propose opening, splitting or correcting.

Reply in `language.chat`; files in `language.files`, CEO-facing lines as in `${CLAUDE_PLUGIN_ROOT}/schemas/state.md`. If `org.status` (`org.yaml`) is `closed`, say the org is read-only and stop.

Only the CoS runs this. No `streams/`: propose the update (`hq-version` skill), write nothing. Name streams by title, not slug or path.

`streams.py` is `python3 "${CLAUDE_PLUGIN_ROOT}/scripts/streams.py"`, in full in a brief. On `refused:`, fix the arguments. Text goes in single quotes (`'` inside as `'\''`), never double (shell command).

## Route

Match a fact with the `## Open` question and about, or a `## Closed` title, in `streams/README.md`. One stream or none: only if it helps answer the question. A department brief names the stream. Read-only content records nothing.

**Same end, same stream:** a subject that would end together with a stream is that stream: file there or propose the merge.

## Note

In the open worker brief (no own spawn), same commit. No schema load.

`streams.py note <slug> --kind K --text T [--ref R] [--date D] (--line "<answer>" | --line-unchanged)`

- Kinds: `decision`, `done`, `delivery`, `result`, `position`, `fact`. `--ref` is required for `decision` and `fact`.
- Text: one sentence, no codes, no `inbox/` link.
- `--line` when the answer changed. A linked topic's line or marked item that changes the answer is an event.
- Closed never reopens by itself (`note` keeps it closed): on a new open item or decision, propose `reopen`; a no is `refuse reopen`.
- Fit check: judge against question and about only.

A new item's since marker gets `stream <slug>` only if the app guard allows, never on a scheduled task's line: `python3 "${CLAUDE_PLUGIN_ROOT}/scripts/check-streams.py" --app-line "<session line>"`.

## Catch up

Read the page, top 15 events and marked open items; answer in 3 to 6 lines: `line`, last change, what waits on the CEO. In the next hq commit, and after a stale line warning: `line <slug> (--line "<answer>" | --line-unchanged)`.

## Open, close, reopen, merge, split

Read `${CLAUDE_PLUGIN_ROOT}/schemas/stream.md` now. Only on the CEO's OK or ask.

- Before any open proposal or ask: `find --words '<text>'`. Same question or end: reopen or file there; only similar: new one with `similar_to`, name the old.
- Open: at least 5 facts on 2 days answering one question, or the CEO's ask. Never for the upkeep of the org (hq, agents, configuration, tool updates) unless that is what it makes, nor a whole product, app, repo, department or kind of work. `open --from <json> [--pick 1,3]`
- `close <slug> --text T [--line L]`, `reopen <slug> --text T`, `merge <a> --into <b> --text T`
- Split (`open` with the schema's split fields): only when the CEO asks, or a fit check finds 4 or more events that do not help answer. Work and its estimate, or rules and delivery, are one subject; size is no reason.

Run commands yourself or in the worker brief. Closing never touches waiting items. One commit per merge or split.

## Proposals

When the check says a group is due (at most one a week) or the CEO asks:

1. `group`: read all, unfiled list too, not memory; note `maybe closed` facts there.
2. One message: open, merge, close (line says done, no open item), split, fix a question or about; over 12 open, one merge or close. Nothing refused without new facts.
3. `proposed`, and `refuse open|split|merge ...` for each no.

## First streams

When the CEO or a front end asks, for an hq with history:

1. `list --estimate`: tell the CEO the size.
2. One worker: `list`, then `list --part K --found <last answer>` per further part; no other file; final JSON saved outside the hq.
3. `open --from <json> --show`: show 30 first (title, line, question), then "Show {n} more"; if cut, say so and offer to retry.
4. A worker runs `open --from <json> --pick <chosen>`, then adds the allowed markers.

## Check and commit

Commit a front end's writes with your next commit; run `index` if needed.

`python3 "${CLAUDE_PLUGIN_ROOT}/scripts/check-streams.py"`: fix each `problem:`. If it cannot run, say `Streams check skipped: <reason>` and commit.

Commit with notice (`hq-commit`): one line to the CEO, `docs: open stream <slug>`, the session's attribution lines, or the running skill's commit. Then `git push origin HEAD`, if `git remote` is not empty.

No public repo gets stream names, paths or content.

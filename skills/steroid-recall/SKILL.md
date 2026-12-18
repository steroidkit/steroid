---
name: steroid-recall
description: PROACTIVE fallback for missing conversational context — use for prior decisions, past work and earlier discussions not answerable from current code. Searches project history from Claude Code, Codex, Cursor, Cursor CLI, Copilot CLI and OpenCode through local indexes. Returns grounded excerpts with citations for you to answer from directly — no separate agent CLI or provider call, and no Steroid account is required.
---

# steroid-recall

Your context contains this conversation; relevant prior decisions can exist
in indexed conversations for the current project. Use `steroid-recall` to fill
genuine conversational gaps, not as a replacement for reading current code.
Coverage depends on available reader data and indexes; it is not every past
conversation on the machine or currently a cross-project search.

## When to use this — be proactive, not just reactive

Call `recall_memory` (see below) whenever ANY of these come up, even if the user didn't explicitly ask you to "recall" anything:

- The user's phrasing implies unstated prior context: "we", "earlier", "before", "last time", "previously", "like we did", "the usual way", "as discussed".
- You're about to ask the user a clarifying question that they may have already answered in a past session — check first, ask second.
- You encounter code, a config value, a comment, or a naming choice that looks intentional but isn't explained by the code itself, and understanding *why* would change what you do next.
- The user asks "have we done X", "did we already try Y", "is Z already handled somewhere", or anything else where the honest answer requires history you don't have.
- You're about to say "I don't have context on that" or "I'm not sure why this was built this way" — that instinct IS the trigger. Recall before you say it, not instead of investigating.
- You're writing a comment, commit message, PR description, or doc that references *why* something was done, and want it to be accurate rather than guessed.
- The user is picking up a thread from a different IDE/agent than the one you're running in right now (e.g. they mention something they discussed "in Cursor" while you're in Claude Code) — this is exactly the cross-agent case this tool exists for.

Do **not** call it for things fully answerable by reading the current code, running `git log`/`git blame`, or other static inspection — this tool is for *conversational* context (the "why"/"what did we decide"), not a substitute for reading the codebase.

## What it searches

steroid indexes local chat history from every AI coding agent installed on this machine that has a registered reader, fanned out and merged automatically — you never need to know or specify which agent produced which piece of history:

- **Claude Code** — covers both the Claude Code CLI and Claude Desktop's "Code mode" (they write to the same local store).
- **Codex** — covers both the Codex CLI and the Codex Desktop app (same local store).
- **Cursor** — the Cursor desktop app's own local store.
- **Cursor CLI** (`cursor-agent` / the `agent` command) — a separate local store from the Cursor app, indexed independently.

**Copilot CLI** is also a registered history source, using its local session-state
event streams. Available project targets are searched independently.

**OpenCode** is also a registered history source, read from its local SQLite
session database (`opencode*.db`) opened read-only; its sub-agent sessions are
folded into the turn that started them.

Indexing/storage is local. Turn selection (keyword + dense
retrieval, fused, then an on-device reranker where this machine is fast
enough) is local too — no LLM call for selection. `recall_memory` returns the selected
excerpts directly, with citations, for you to answer from; by default that
makes zero calls to any agent CLI or model provider besides the one you are
already talking to. (The standalone `steroid memory ask` CLI command still writes its own answer via an installed agent,
as does `recall_memory` itself if the `STEROID_RECALL_STEP3=on` rollback is
set.) Do not claim recall is offline in every mode — only describe the path
actually used.

Everything inside a git repo — subfolders and linked worktrees included — is
one project. `project` defaults to the working directory; asked from a
subfolder, recall searches the sessions recorded in that folder first, so pass
the folder the user is actually working in.

`result.targets_searched` records attempted source/project targets. Partial
success can omit unavailable-source notes; total failure reports them. Surface
notes when present without asserting that their absence proves full coverage.

## The toolset — three tiers, cheapest first

1. **`recall_memory(query, project?, global_search?)`** — start here, always.
   Returns grounded excerpts from the most relevant indexed turns, each
   labelled with its project/agent/session/date — not a prose answer written
   by another agent — plus the citation rules to follow, not guaranteed
   coverage of every relevant conversation.
   Pass `global_search=true` (CLI `--global`) when the question may span
   projects ("any project", "across my repos"); it searches only projects that
   already have an index and never builds one. It returns one combined set of
   excerpts across all of them, each citing the project and agent it came from.
   - `result.answer` — the grounded excerpts plus the grounding rules. Answer
     the user's question yourself from these excerpts, citing the bracketed
     label for each claim; say so plainly if none of them answer the question.
   - `result.hits` — list of `{session title, date, source, project, excerpt, session_id, turn_index, diff_ids, recorded_offset}` for the turns included in `result.answer` (`recorded_offset` is the subfolder the session ran in, empty at the repo's top).
   - `result.notes` — unavailable-source notes when reported (surface them; partial success may omit them).
   - `result.targets_searched` — source/project targets attempted, not proof of successful coverage.
   - A project with no index yet is absent from a global search — recall from inside it (project scope) to build one.
   - To open a global-search hit with `recall_turn` or `recall_diff`, pass that hit's `project`; they look in the current project otherwise.

2. **`recall_turn(session_id, turn_index, project?)`** — no LLM call, near-instant. Use when a hit's excerpt is too thin and you need the *exact, full, verbatim* text of that one turn (the original user message and the full assistant response) instead of the trimmed excerpt. Reach for this before asking the user to repeat themselves.

3. **`recall_diff(diff_id, project?)`** — no LLM call. Use when a hit shows a truncated code change with a call-to-action like:
   `→ call recall_diff("d2733b372-t148-e1") for the full 24-line diff`
   Returns the file path and the complete old/new content, plus the session/turn and original request that produced it. Only fetch diffs actually relevant to the current question, not every diff mentioned.

## Steps

1. Formulate a focused query from the user's question or from the ambiguity you've just noticed — it doesn't have to be a literal command argument, it can be a query you generate yourself mid-task.
2. Call `recall_memory` with that query.
   - Error saying no conversation history is recorded for the project → no agent has history for that folder yet (recall already tried to build the index). Report it; it fills in automatically once there are sessions. If the user mentions the project was moved or renamed, say that history under the old path isn't linked yet.
   - Global search error "No indexed projects to search yet" → nothing is indexed; recall from inside a project first, or run `steroid memory build --project "<path>"` (no model call).
   - Any other error → report it and stop; don't retry silently.
3. On success, `result.answer` holds grounded excerpts plus the grounding rules, not the final reply — read it, then write the user's answer yourself, citing the bracketed label for each claim. Don't paste `result.answer` verbatim; it's source material, not a response:
   - If `result.hits` is non-empty and the user would benefit from seeing sources, list a few as:
     **Session:** <title>  ·  <date>  ·  <source>
     > <excerpt>
   - If `result.notes` is non-empty, mention skipped sources briefly (e.g. "⚠️ Codex history wasn't searched — CLI unavailable") so the user knows the answer may be incomplete, not that nothing was found.
   - Keep it concise — this is context enrichment for the current task, not a report to hand back.
4. If an excerpt is too thin or truncated for what you need, drill in with `recall_turn` (exact wording) or `recall_diff` (exact code change) rather than guessing or asking the user to re-explain.
5. If an answer seems wrong or stale, inspect its returned evidence and project
   index status first. A rebuild is not a universal fix for selection or
   staleness issues. Before suggesting `steroid memory build --force`, explain
   that removed worktree history can be dropped and preserve needed
   index/history backups.

## Notes

- By default `recall_memory` makes no model/provider call of its own — selection runs on-device and the excerpts are handed to you, the calling agent, to answer from in your own inference path. Turn/diff retrieval likewise adds no inference. (The CLI's `steroid memory ask`, and the `STEROID_RECALL_STEP3=on` rollback for `recall_memory` itself, still write an answer via an installed agent's inference path — follow that provider's data policy if either applies.)
- A source being unavailable is not the same as "no history" — always check `result.notes` before concluding there's nothing relevant.
- Prefer `recall_turn`/`recall_diff` for a relevant hit. Index files are source-namespaced under `~/.steroid/memory/<source>/<key>/`; do not assume a bare slug path.
- Registered existing indexes sync periodically (300 seconds by default), not immediately after every session. Removed worktrees and rebuilds can limit retained coverage.
- If you're ever about to answer "I don't know why this is here" or "I don't have that context" — that's the signal to call this first.

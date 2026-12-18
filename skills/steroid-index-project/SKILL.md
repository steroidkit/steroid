---
name: steroid-index-project
description: Index another project's chat history into steroid after onboarding is done. First checks the user is already set up (steroid installed + mode chosen); if not, tells them to install Steroid and run `steroid setup <ide>`. Then registers and indexes a project — the current directory or a path the user gives. Use when the user wants to add / index a project in steroid, make a repo recall-able, or invokes /steroid-index-project.
---

# steroid-index-project

Add one more project to steroid once the user is already onboarded. This skill does **not** install steroid, set the mode, or wire IDEs — that's done by installing Steroid and running `steroid setup <ide>`. It verifies onboarding happened, then registers + indexes a project's chat history so recall works there.

## Usage

```
/steroid-index-project project=/absolute/path/to/project
```

`project` is optional — if omitted, offer to index the current directory (see step 3).

## The steroid binary

Resolve once and reuse (a fresh install's PATH entry isn't active in this shell):

```sh
STEROID="$(command -v steroid || echo "$HOME/.local/bin/steroid")"
```

## Steps

### 1. Is steroid installed?
Run `"$STEROID" --version`. If it fails, the user is **not onboarded** — steroid isn't installed. Do **not** try to install it here. Tell them: install Steroid first with the installer from github.com/steroidkit/releases (see this repo's README), then run `steroid setup <your agent>`. Then stop.

### 2. Is a coding agent wired?
```sh
"$STEROID" doctor --json      # [{"name","status","detail"}, …]; exits 1 if any row failed — read it either way
```
Scan for any `"<ide>-skills"` entry with `status: "pass"`. If none, no coding agent is wired yet — indexing will still work, but recall won't be reachable from inside an agent until they wire one. Mention this and suggest `steroid setup <ide>`, but you may continue indexing if the user wants.

### 3. Choose the project
- If a `project` path was given, expand `~` / resolve it to absolute, verify it exists and is a directory, then use it.
- If not, use the current working directory: state it clearly ("Indexing the current project at `<cwd>`.") and proceed. Only pause to ask first if the cwd doesn't look like a project root (e.g. it's `$HOME`, or has no `.git`) or the choice is otherwise ambiguous.

### 4. Index it
```sh
"$STEROID" project add "<project>"     # registers + builds the chat-memory index
```
Capture the output. A non-zero exit means registration failed — report it. A line containing `error:` means a per-agent index build failed — surface it. `No chat history found` is expected for a fresh project (see step 5).

### 5. Verify and report
```sh
"$STEROID" memory list   --project "<project>" --json    # {"indexed_ides":[…]}
"$STEROID" memory status --project "<project>" --json    # {"sources":[{ide,sessions,turns,built_at,size_kb,step0,…}]}
```

Report clearly, keeping this distinction:
- **Registered** — the project is now tracked by steroid.
- **Indexed chat data** — the agents in `indexed_ides`. For a project with no prior chats this list is legitimately **empty**; that's expected success, and data fills in as the user works there. It is **not** a failure.

Final line: either the list of agents whose data is indexed for this project, or — if `project add` failed or logged an `error:` — the exact failing point so it can be fixed and re-run.

## Notes

- Assumes onboarding is done. If it isn't, this skill's only job is to tell the user: install Steroid first with the installer from github.com/steroidkit/releases (see this repo's README), then run `steroid setup <your agent>`.
- Idempotent — re-running re-indexes incrementally; safe to run again after new work in the project.
- Indexing runs on this machine and makes no model call; the index stays here.

---
name: steroid-whats-new
description: Show what changed in recent Steroid releases — the full changelog behind the one-time "Steroid updated vX → vY" notice shown after an update. Use when the user asks what's new, what changed, what a Steroid update brought, or invokes /steroid-whats-new.
---

# steroid-whats-new

Steroid updates itself automatically in the background. When it does, the next `recall_memory` result carries a one-time `update_notice` field with a short headline — this skill shows the full detail behind that headline, or the full bundled changelog if nothing's pending.

## The steroid binary

Resolve once and reuse (a fresh install's PATH entry isn't active in this shell):

```sh
STEROID="$(command -v steroid || echo "$HOME/.local/bin/steroid")"
```

## Usage

```
/steroid-whats-new
/steroid-whats-new since=0.3.8
```

`since` is optional — an exact version like `0.3.8` (no `v` prefix). Omit it to use the default baseline.

## Steps

### 1. Run it
```sh
"$STEROID" whats-new --json                    # default baseline
"$STEROID" whats-new --since "<since>" --json   # if the user gave one
```

### 2. Report
The output is a JSON array, newest release first: `{version, date, headline, bullets, security}`. For each entry, show the version and either its `headline` or, if null, "Fixes and improvements", followed by its `bullets`. If `security` is true, mention it includes security fixes.

An empty array means nothing to show (a fresh install with no release history yet bundled, or nothing changed since the given `since`) — say so plainly, don't treat it as an error.

### 3. Keep it brief
This is reference material, not the main point of the conversation — a short summary per release is enough unless the user asks to see the full bullet list.

## Notes

- Reads only what's on this machine — release notes bundled into the binary, plus the local update ledger (`~/.steroid/update_state.json`). Makes no network call.
- The default baseline is whatever the most recent update notice pointed at, not necessarily "since the last time you ran this skill" — running it twice in a row shows the same thing both times unless a new update lands in between.

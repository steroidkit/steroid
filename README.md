# Steroid

Steroid gives your coding agents a shared, local-first memory of your past
conversations. It indexes the chat history your agents already keep on your
machine (Claude Code, Codex, Cursor, Copilot CLI and OpenCode), so that any
one of them can recall a decision, a fix or a reason from a session you had
in a different agent entirely, with citations back to the exact turn.

This repository holds the plugin manifest, the skills, and the MCP client
config that point at the Steroid CLI. The recall engine itself is a closed-
source binary, installed separately. See **Honest limits** below.

## Install

```sh
curl -fsSL https://raw.githubusercontent.com/steroidkit/releases/main/install.sh | sh
```

```powershell
irm https://raw.githubusercontent.com/steroidkit/releases/main/install.ps1 | iex
```

No account or signup. Review the scripts above before running them: they
live in a separate `steroidkit/releases` repository.

Then install this plugin's marketplace and skills:

```sh
claude plugin marketplace add steroidkit/steroid
claude plugin install steroid@steroid
```

Restart your agent afterward so it picks up Steroid's MCP server. More
skills ship with new Steroid releases.

## Supported agents

Claude Code, Codex, Cursor, Copilot CLI, OpenCode. Runs on macOS (Apple
Silicon), Linux (x86_64, arm64) and Windows (x86_64); Windows gets less
real-world testing than macOS and Linux.

## What this plugin runs

The MCP entry declared in `.mcp.json` starts `steroid mcp-server`: one
process per agent session, reading your local chat history to answer recall
queries. Separately, the `steroid` binary can register a small background
service (a daemon: launchd on macOS, a systemd user service on Linux, a
Scheduled Task on Windows) that keeps your chat index in sync and checks for
updates once a day. This plugin's MCP entry alone doesn't register that
service. Running the official installer or `steroid setup` does that.

## Privacy

Your chat history and its index stay on your machine; Steroid runs no server
for recall. When an agent asks Steroid to recall something, the agent reads
the matching past turns itself and writes the answer, so that agent's own
model provider sees the excerpts used, and no other model does. Steroid
sends only pseudonymous, schema-limited usage counts (install/activation
events, never your questions, answers, file paths, or project names). Turn
this off with `DO_NOT_TRACK=1`, `STEROID_TELEMETRY_DISABLED=1`, or
`steroid telemetry disable`.

Steroid also updates itself automatically in the background, including the
skills it installs in your agents; turn that off with
`steroid update --auto off`.

## Honest limits

- **The engine is a closed-source binary.** This repository is the public,
  MIT-licensed surface around it (plugin manifest, skills, MCP config), not
  the recall engine itself.
- **Installers are unsigned.** The binaries aren't code-signed or notarized,
  so macOS Gatekeeper and Windows SmartScreen will warn on first run.
- **Apple Silicon only on Mac.** The installer refuses Intel Macs.
- **Linux x86_64 needs an AVX2-class CPU** (roughly 2013 or newer); it does
  not run under Rosetta or default QEMU emulation, or on cloud VMs that hide
  AVX2.
- **Download size:** the CLI binary itself is about 45 MB (46.6 MB on macOS
  arm64, 44.4 MB on Windows x86_64). Recall's on-device ranking models are a
  separate, optional one-time download, fetched automatically in the
  background after install: about 249 MB (macOS arm64) to 260–274 MB
  (Windows/Linux) as released; on disk, unpacked, that's about 405 MB.
  Combined, that's about 295 MB total on macOS the first time both are
  fetched. `steroid models disable` skips the model download and falls back
  to keyword search. Note that Steroid's own published benchmarks run with
  the models on.
- **Memory use:** the MCP server process measured 741 MB RSS at the median
  and 1,096 MB at peak with the reranker loaded, sampled every second during
  a real benchmark run (Apple M4 Max). That's one machine, one benchmark,
  not independently verified on Windows, Linux, or low-end hardware.
- Recall quality depends on what your agents have already kept: some agents
  keep their own chat history for a limited time by default.

See [steroidkit.com](https://steroidkit.com) for more, and
[steroidkit/steroid-recall-bench](https://github.com/steroidkit/steroid-recall-bench)
for how recall is evaluated.

## License

MIT for the contents of this repository. See [LICENSE](./LICENSE). The
Steroid CLI engine is proprietary and distributed separately.

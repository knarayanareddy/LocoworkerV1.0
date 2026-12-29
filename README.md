# LocoworkerV1.0

**LocoWorker CoWork — specification and build-pass archive for an open-source agentic developer workspace.**

> **Status: documentation only.** This repository contains 33 Markdown files. It
> does not contain generated source code, a `package.json`, tests, a build
> pipeline, or CI. The documents describe how an LLM coding agent can materialize
> the monorepo from numbered "passes".

## What is in this repository

| File | Purpose |
|---|---|
| [`BUILD_ORCHESTRATION_GUIDE.md`](BUILD_ORCHESTRATION_GUIDE.md) | Exact pass order, overwrite rules, post-pass patches, and build commands. |
| [`handoffpackage.md`](handoffpackage.md) | Handoff instructions for replaying Pass 1 → Pass 24 and producing a buildable monorepo. |
| [`Completeproject.md`](Completeproject.md) | Full product and architecture specification. It still mentions Tauri in places. |
| [`DESKTOP_STACK_DECISION.md`](DESKTOP_STACK_DECISION.md) | Decision record: desktop app uses **Electron**, not Tauri. |
| [`Pass1.md`](Pass1.md), [`pass2.md`](pass2.md) … [`pass24.md`](pass24.md) | Numbered build passes. Each pass emits files for packages, apps, or infrastructure. |
| [`prebuilchecklist.md`](prebuilchecklist.md) | Prerequisites and post-pass patches to apply before building. |
| `pass16.md` | Normalization and final workspace file versions. |
| `pass17.md`, `pass18.md` | Provider/MCP/OpenClaw scaffolding, architecture decision records, CI workflows, and env examples. |
| `prebuilchecklist.md`, `handoffpackage.md` | Setup checks and replay algorithm details. |

`FullScaffoldGeneration.md`, `missingspecelements.md`, and `tobodone.md` are
placeholders and contain almost no content.

## Intended architecture

The passes target a `pnpm` + Turborepo TypeScript monorepo:

- **Packages:** `core` (agent loop, tools, permissions, sessions), `memory`,
  `graphify`, `wiki`, `kairos` (scheduling and Dream Mode), `orchestrator`
  (engines, file locks, agent supervision), `autoresearch`, `mirofish`,
  `security`, `keychain`, and `tools-fs` / `tools-shell` / `tools-web` /
  `tools-code`.
- **Apps:** `gateway` (HTTP/SSE API), `cli` (direct and gateway modes),
  `dashboard` (React + Vite), and `desktop` (Electron shell with an embedded
  gateway and OS keychain access).

**Canonical rules:** when two passes emit the same path, the higher-numbered pass
wins. Apply `prebuilchecklist.md` patches after the passes. Use Electron, not
Tauri, even where `Completeproject.md` says otherwise.

## How to use these documents

1. Read [`BUILD_ORCHESTRATION_GUIDE.md`](BUILD_ORCHESTRATION_GUIDE.md) and
   [`handoffpackage.md`](handoffpackage.md).
2. Apply [`Pass1.md`](Pass1.md), then `pass2.md` through `pass24.md` in order,
   keeping only the latest version of each path.
3. Apply the post-pass patches from `prebuilchecklist.md`.
4. Install dependencies and run the documented build/typecheck/smoke commands.
   Note that `handoffpackage.md` says `pass24.md` is missing, but this repository
   now includes it; treat the current file as the source of truth.

## Security and privacy notes for implementers

- Never commit real API keys, tokens, private keys, or personal data. The pass
  documents include test-only placeholder credentials (for example
  `sk-…`/`ghp_…`-like fixture strings); they are not live secrets.
- Store provider credentials in the OS keychain or environment, not in source,
  logs, session files, wiki output, or LLM prompts.
- Keep permission gates and approval prompts in the execution path. A model
  must not bypass allowlists, workspace boundaries, or write approvals.
- Restrict shell and filesystem tools to the selected workspace. Validate paths
  and URLs, and block private-network/metadata endpoints in web tools.
- Bind local gateway/dashboard services to loopback by default and require
  authentication for remote access. Do not expose embedded gateways to the
  public internet without explicit configuration.
- Treat all web, repository, and MCP content as untrusted input.

## Next step

Start with Session 1 replay from `handoffpackage.md` and `BUILD_ORCHESTRATION_GUIDE.md`.
Create the generated monorepo, tests, and CI in a separate implementation pass;
this repository intentionally keeps only the build specification.

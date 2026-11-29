---
name: crafty
description: Governs use of the ArtCraft Craft Anything tools (320 inspection/rebuild tools as CLI and MCP) and the wider ArtCraft Crafting App suite. Use for "CRAFTY", "craft anything", "study this app/website/game", "reverse engineer", "rebuild this", "what is this binary/file", "compare builds", "artcraft", or any inspection/rebuild task targeting third-party or own software.
allowed-tools:
  - Bash
---

# CRAFTY — Craft Anything tool governance

Skill governing the ArtCraft tooling installed at
`~/Projects/durable/tools/bin/craft-anything-cli` (and the `craft-anything`
desktop app beside it). Vendor: https://github.com/storytold/craft-anything ,
suite catalog: https://getartcraft.com/ .

## Install layout

- `~/Projects/durable/tools/bin/craft-anything-cli` — CLI + MCP server (320 tools)
- `~/Projects/durable/tools/bin/craft-anything` — desktop app (egui)
- `~/Projects/durable/tools/craft-anything-<ver>-linux-x86_64/` — unpacked release
- `~/Projects/durable/tools/SHA256SUMS.txt` — verified checksums of the release

## Entry points

1. `craft-anything-cli <subcommand>` — CLI. Prefer this when you can run shell.
2. `craft-anything-cli mcp` — serve all tools to an MCP client.
3. `craft-anything-cli --cli <command>` — same CLI via the AppImage, if used.

Find a tool: `craft-anything-cli commands` (grouped by toolset). Do not guess
tool names. JSON in, JSON out; big results are summaries paged with
`core-evidence-browse`.

## Hard rules

1. **Permission first.** Only study or rebuild software the user owns or is
   allowed to examine. It never bypasses DRM, logins or anti-cheat. Confirm
   before any tool marked consent-gated or destructive (Frida, GDB/Rizin debug
   sessions, `runtime-walkthrough-record`, `rebuild-start`, texture export
   needing `permission: true`).
2. **Never run what you inspect.** Built-in decoders and disassemblers run
   nothing. Keep it that way unless the user explicitly asks to run a target.
3. **Dependency installs run code.** A rebuild's builder may run `npm`, `cargo`,
   `pip`. Surface this to the user before it happens; `npm install --ignore-scripts`
   when scripts are not needed.
4. **No blind downloads.** Verify `SHA256SUMS.txt` (or `.asc`) before running
   any release artifact. Never `curl | sh`.
5. **Evidence over claims.** Every answer cites evidence records with
   confidence, coverage and limitations. Never present a guess as a finding.
6. **Stay in bounds.** Output paths must not already exist; tools refuse
   overwrite and path escape. Do not work around a refusal — report it.

## Workflow

1. `craft-anything-cli doctor` — check install, engines, agent backends.
   Optional engines (JADX, Frida, tshark…) missing is fine; built-ins cover
   most toolsets.
2. **Study** (read-only first): `core-target-triage` says what a file is;
   toolset tools (`native-*`, `managed-*`, `game-*`, `formats-*`, `packets-*`,
   `js-*`, `runtime-ui-read`) gather evidence. Page big results.
3. **Rebuild** (consent-gated, needs a signed-in coding agent, Claude Code
   first): `craft-anything-cli rebuild <target> "<request>"`, then follow with
   `rebuild-status`, `rebuild-activity-show`, answer open questions via
   `project-inbox-answer`.
4. **Check, not guess:** each build is compared against the original
   (`rebuild-check`; websites at three screen widths). Refine until close.
5. Projects live in `Documents/Craft Anything/<project>/` with `craft.json`,
   `capture/`, `app/`, `checks/`, `investigation.cany/`, `inbox/`. Or pick a
   folder with `--project-folder` (`--existing edit|start`).

## The wider ArtCraft suite

https://getartcraft.com/ is the catalog for 17 Crafting Apps (PhotoCraft,
VectorCraft, FilmCraft, WordCraft, CADCraft, …). Each is a separate open-source
Rust app with its own repo and installers. Do not install them under this
skill's task; route a request for one to its own install step and ask the user.

## Failure modes

- Builder missing: `doctor` reports "installed but not connected"; run
  `craft-anything-cli setup --client <name>` only after user OK (it edits other
  apps' config files and installs its own skill).
- Alpha software: expect partial behaviour checks and untested tool corners.
  `docs/STATUS.md` and `docs/tool-status.md` in the repo say what is verified.
- Encrypted/protected targets: keys are never guessed. Report what is missing.
- Sandbox limits: Flatpak build cannot launch a browser, so website study needs
  a non-Flatpak package. The tarball install here is unaffected.

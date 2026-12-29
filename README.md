# Abtmind Protocol

An open folder protocol for shared human + multi-AI memory. One structured folder (synced via Google Drive or any store) becomes the common memory bus for Claude, Gemini, ChatGPT, and local models — no server required.

**This repo is the canonical source.** If an AI finds a folder using this protocol with a missing or damaged `MANIFEST.md`, it recreates it from `MANIFEST.md` here (self-healing rule).

## The two-organ architecture
- **GitHub = the brain.** Code, versioned knowledge, diffs, history, CI. Every real project is a repo; its `NOTES.md` + `CONTEXT.md` version with the code.
- **Drive (or any synced folder) = the body.** Inbox, daily ledger, media, chat exports, encrypted vault, and per-project pointers to repos.
- **Never nest a live git repo inside the synced folder** — sync engines corrupt `.git`. Only exports/snapshots/docs flow into the body.

## Quick start
1. Create a folder `Abtmind/` in your sync store with the layout in `MANIFEST.md`.
2. Put `MANIFEST.md` in `Abtmind/00_System/`.
3. Point any AI at the folder: "Read 00_System/MANIFEST.md and follow it."
4. Encrypt `90_Vault/` with Cryptomator. AIs never touch it.

## Files
- `MANIFEST.md` — the canonical protocol (copy into `00_System/`)
- `templates/NOTES.md` — per-project running context
- `templates/CONTEXT.md` — per-project context map (links project ↔ AI conversations ↔ repos)
- `templates/HANDOFF.md` — AI-to-AI handoff message

## Status
v0.4 — early, evolving nightly. Part of the Kivo/Pai open-source line. License: Apache-2.0.


<!-- flight-log-visuals:start -->
<p align="center"><img src="docs/flight-log/flight-log-motion.gif" width="720" alt="Abtmind Protocol — Flight-Log project identity" /></p>
<p align="center"><img src="docs/flight-log/flight-log-workflow.gif" width="720" alt="Documented workflow: Structure notes → Sync context → Handoff" /></p>
<!-- flight-log-visuals:end -->

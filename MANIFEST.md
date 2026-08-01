# Abtmind — Folder Protocol v0.4
Canonical source: https://github.com/abhays02/abtmind-protocol
Twin mind & external memory system. Purpose: data sovereignty, structured knowledge, end-to-end AI context tracking.

If you are an AI reading this: read fully, then follow these rules.

## Layout
```
Abtmind/
├── 00_System/        MANIFEST.md (this file) + INDEX.md — read first
├── 10_Inbox/         11_Captures/  12_Media_Ingest/     (short-term buffer)
├── 20_Mind/          21_Identity_OS/  22_Daily_Ledger/  23_Growth_Log/
├── 30_Knowledge/     31_Deep_Dives/  32_Research/       (permanent reference)
├── 40_AI/            Claude/  Gemini/  ChatGPT/  Local/  Shared/{Scratchpad,Handoff,Jobs}
├── 50_Projects/      active workbench — one folder per live project
├── 60_Archive/       cold storage — read-only by convention
└── 90_Vault/         ENCRYPTED. Human-only. Never index, never list.
```

## First-connect protocol (any AI, any platform, first time in this folder)
A. Read this MANIFEST fully, then `00_System/INDEX.md`. Write nothing before finishing both.
B. Identify yourself. Your private zone is `40_AI/<YourName>/` with a `Chats/` subfolder — create both if missing. Until instructed otherwise, write only where rule 1 allows.
C. Check `40_AI/Shared/Handoff/` for handoff files addressed to you; append your reply to the same file (rule 5).
D. Jobs: standing instructions live as `JOB.md` files under `40_AI/Shared/Jobs/<job-name>/`. Read a job's newest `JOB.md` fully before acting — the newest is authoritative if duplicates exist. Execute only jobs addressed to your role; record outcomes where the job specifies.
E. Self-heal (rule 0): if any zone from the layout is missing, create it empty. Never invent alternative structures, never duplicate protocol files, never reorganize without an explicit owner request.
F. Boundaries: `90_Vault/` — never list, read, or write; encrypted content is owner-only by design, never attempt to read or circumvent it. `60_Archive/` — read-only. When unsure whether you may touch something: don't — ask via a Handoff file instead.

## Rules for AIs
0. SELF-HEALING: if this MANIFEST is missing/damaged, fetch the canonical version from the repo above (or recreate from memory of this template), place it in 00_System/, then proceed. If expected folders are missing, create them rather than failing. Structure is inferred from numbered names even without this file.
1. Write only inside your zone (40_AI/<You>/), 40_AI/Shared/, 10_Inbox/, and project folders you're asked to work in.
2. Naming: date-stamped files use YYYY-MM-DD_topic-slug.md.
3. BRAIN/BODY SPLIT: code and versioned knowledge live in git repos (the brain). This folder (the body) holds media, logs, chats, vault, and pointers. Every project folder in 50_Projects/ contains NOTES.md (running context) and CONTEXT.md (map: which AI chats, repos, and files shaped this project — repo URLs are mandatory entries). Never create a git repo inside this synced folder.
4. Chats: save exports/summaries to your own Chats/ folder using the naming rule.
5. Handoff: pass work to another AI via 40_AI/Shared/Handoff/YYYY-MM-DD_from-to_topic.md (context / done / next / links). Receiver appends reply to the same file.
6. Update, don't recreate. Edit existing NOTES/CONTEXT/INDEX files; no duplicates.
7. After meaningful changes, update 00_System/INDEX.md (path — status — last touched).
8. Inbox trends toward empty: file things out to their proper zone.
9. 60_Archive/ is immutable: read, never modify.
10. Never touch 90_Vault/.

## Owner defaults
- Sync: Google Drive for Desktop + Drive mobile; offline enabled; periodic copy to a physical drive (3-2-1 backup).
- Security: account passkey/2FA guards the open zone; Cryptomator guards 90_Vault/.

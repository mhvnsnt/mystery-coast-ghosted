# HANDOFF — mystery-coast-ghosted

**Last updated: 2026-11-22 (America/New_York).**
**Repo:** `mhvnsnt/mystery-coast-ghosted` (PUBLIC, ~1.07 GB), default branch `main`.
**Purpose of this file:** any agent that picks up work here reads this FIRST, then the linked docs. It states what we've done, where we're at, and what we're working toward — so the owner can say "go to this repo, pick up the work" and you just know. Update this file in the same PR whenever the state changes (add, don't delete).

## 1. What this repo is

Mystery Coast: Ghosted — a TRIPPEDD show. Scooby-Doo + Space Ghost Coast to Coast + ATHF: a mystery team too lazy to solve mysteries. The show bible, work log, docs, and source material live here. The show's tone comes from studying those three shows — the study material is reference, the show itself is the owner's own characters and writing.

## 2. Where we're at

### DONE
- **Show bible:** `SHOW-BIBLE.md` landed.
- **Scooby-Doo copy (2026-10-18, PR #11 merged):** the Scooby-Doo source-material copy landed in `source-material/`.
- **Working method statement (2026-10-27):** `WORKING-METHOD.md` landed.

### IN PROGRESS
- **Open PR:** #8 (ANTI-CLOBBER LAW, owner 2026-10-17). Next step: land it.
- Last push 2026-10-27. No episodes, boards, or cuts recorded yet — the repo holds the bible, the log, and source material, not finished show work.

### BLOCKED
- Nothing recorded as blocked. The gap is a missing first milestone: no episode or proof cut is stated anywhere in the repo.

## 3. What we're working toward

Mystery Coast: Ghosted as a finished TRIPPEDD show — a lazy mystery team, the Scooby-Doo + Space Ghost C2C + ATHF blend, in the owner's own characters and voice. Bar for done: the first milestone is the owner's call (bible-locked proof short or EP01); until he sets it, the bar is the bible staying true and no show content shipping unapproved.

## 4. Standing rules that apply here

- **Branch → PR → merge, always.** Never push to main directly. Add-only, zero-conflict PRs, no force pushes.
- **Checkpoint-and-save law:** CHECKPOINT.md first, update after every step; the repo is the save; resume, never restart.
- **No-temp-storage law:** nothing in /tmp or any wipeable location, ever. Everything goes straight into the repo or a durable folder the second it exists.
- **Real-source-only:** every part comes from the actual source code and files, wired up fully. No hand-tooled lookalikes, no fake panels.
- **Study-only for the source material:** the Scooby-Doo / Space Ghost / ATHF material is studied for timing and structure — characters, art, names, dialogue, audio, and logos are never copied into show files.
- **Anti-clobber / no-data-loss:** never wipe or overwrite another lane's work.
- **Don't build ahead of the owner:** no episode work lands until he sets the first milestone.

## 5. Key files and paths

| What | Where |
|---|---|
| Show bible (read first) | `SHOW-BIBLE.md` |
| Work log | `WORKLOG.md` |
| Animation reference | `ANIMATION-REFERENCE.md` |
| Docs | `docs/` |
| Source material (study-only) | `source-material/` |
| Agent rules | `AGENTS.md`, `WORKING-METHOD.md` |

## 6. Open decisions needing the owner

- **First milestone:** proof short or EP01 — what gets built first, and what "done" looks like for it. His call entirely.
- **PR #8:** land the anti-clobber law.

## 7. How to pick up

1. Read this HANDOFF.md first, then `SHOW-BIBLE.md` and `WORKLOG.md`.
2. Land PR #8.
3. **Do not build episode content until the owner sets the first milestone.** Ask him in plain words.
4. When he sets it: resume from that milestone, never restart, land work branch → PR → merge, add-only.
5. Update this HANDOFF.md in the same PR when the state changes.

<!-- STANDING-RULES-2026-12-16 -->
## Standing rules (owner, 2026-12-16 — correct by default, never make him repeat these)

- 2D IS 2D, 3D IS 3D LAW (user, 2026-12-16): across all show/cartoon/anime repos, 2D and 3D versions stay separate unless he merges them. Some shows are 2D-only, some 3D-only, some (e.g. Cape Jones) have both. 2D means real 2D animation: drawings, Grease Pencil rigs, generated images/frames and video made the 2D way. 3D means real 3D models/rigs animated the 3D way. Never present 3D from a flat angle or 2.5D as the 2D version, and never present 2D/2.5D as the 3D version. Higgsfield/Kling 4.5/Wan/GPT-6.3 Astra (reel 2026-12-16) get researched, pulled in and wired into all show/cartoon/anime repos under this law: generated video is a 2D-route tool (panels/frames to shots, Grease Pencil cleanup/rigs) and, for 3D shows, previz/reference/inserts only; final 3D stays real 3D rigs in Godot/Blender.

- FINISH FIRST LAW (user, 2026-12-16, all games/shows/everything): agents keep building pipelines, tests, inventories and fixes around the work instead of finishing anything; an animator/studio would have finished Episode 1 by now, AI is supposed to help not hinder, and he has nothing finished to show. From now on every project drives ONE locked-scope finished thing first (rough cut episode, playable match/build) with draft-first proof he can watch/play, polish after. No new pipeline/inventory/perfection lane may jump ahead of the finishable deliverable; reports lead with the finished/watchable/playable thing or exactly what blocks it.

- READY BEFORE CREDITS (user, 2026-12-16): never spend generation credits/money until everything is ready first (script locked, model sheets, start/end frames, prompts, voice, edit timeline) and shown to him; jumping the gun and spending to do it wrong is the failure he keeps catching. Prefer free top-level routes that do as good or better (open weights, daily free tiers) before paid credits.

- ACCOUNTS/TOOLS WIRED INTO REPOS (user, 2026-12-16): everything that can go into show/game work (tools, accounts he authorises, credit routes, top industry-standard method) gets wired directly inside the repos as a non-secret registry/pipeline pack, so he never has to repeat "go get this, go use this, find the best way" to agents again. He has Google AI Pro Flow credits, including a second Google account Marquise Whitaker Gmail account with way more Flow/Veo credits; Higgsfield free account holds 10 welcome credits untouched. No passwords/credential values in repos, ever; saved logins stay in Secure Vault, agent clicks Google/account/Continue.

- CORRECT BY DEFAULT (user, 2026-12-16): work should be done so correct that all he has to do is come in with new ideas. He should not still be repeating something said three months ago a hundred times a day. Every standing rule is applied without being re-asked, checked against the repos/memory/registry before acting and before reporting; if he has to repeat a rule, that is an agent failure to record and fix permanently, not a new instruction.

Tools/accounts registry: docs/higgsfield-anime-pipeline/TOOLS_AND_ACCOUNTS.md in show repos (Flow Pro primary incl. Marquise Whitaker Gmail Pro pool, Higgsfield free 10cr held). Anti-slop: locked model sheets, storyboard start/end frames, Frames-to-Video + Ingredients, one action per short shot, draft-select-retake, Grease Pencil cleanup, edit/sound/captions; never one-prompt text-to-video as finished shot.
<!-- /STANDING-RULES-2026-12-16 -->

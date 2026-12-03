# EAL 2026–2027 — v8 game production rules (Codex repository)

## Existing releases: preserve the approved build

For a fix, port, or repackaging task, identify the latest teacher-approved build by release, path, and tag/commit or checksum. Open that build and inspect the real source and assets before editing. Use the game's original art, audio, scenes, mini-games, and progression; change only what the request requires. Treat “rebuild” as permission to change the implementation, not permission to lower quality or drop content. Keep the approved artifact untouched and produce a separate, versioned candidate.

If the approved source or an asset is missing, identify the gap. Do not substitute placeholders or present a simplified prototype as the same release. Before calling the candidate final, compare it with the approved build and account for any differences in visuals, audio, and playable content. Record the exact artifact, hardware, opening route, and checks actually performed. For offline iPhone delivery, test the intended parent flow on a physical iPhone, then close and reopen the game in airplane mode; mark untested steps as unverified. If the teacher has selected local HTML via Sitecase, use that route rather than switching to hosting or requiring a VPN.

## Read first, every new or resumed game task

Before modifying gameplay or generating assets, run `python3 scripts/restore_v6.py` from the repository root; the two approved v6 HTML files are reconstructed exactly from Git-stored parts, and their SHA-256 values are validated. Then inspect these repository references:
- `docs/EAL_NEXT_GENERATION_GAME_QUALITY_STANDARD.md` (v2.1, tool-directed governance and quality gates)
- `reference/EAL_LIVING_ENVIRONMENTS_V6_APPROVED_REFERENCE.md`
- `reference/The_Town_That_Rebuilds_Itself_Living_Environments_v6.html`
- `reference/Do_Not_Answer_Your_Own_Voice_Living_Environments_v6.html`
- The active unit's original textbook material, student profile, and canonical source manifest (supply privately; do not commit sensitive student information to public repositories).

If reconstruction fails or any required files are missing, disclose exactly which are unavailable, and stop before development. Do not claim they were reviewed. Never silently replace newer sources with older game versions.

## Quality and process

1. V6 is the **minimum** visual/offline/mobile benchmark. Aim for v8 cinematic 2.5D exploration, varied authentic physical puzzles, and meaningful world-state changes. Do not copy benchmark artwork or narrative.
2. Map required textbook language to player actions. Scaffold appropriately; use accurate Chinese glosses and evidence-backed student writing.
3. Before scaling, build and test **one finished representative vertical slice** with actual art, scene-specific motion, integrated language action, offline mobile functionality, and visible consequence.
4. Maintain a brief per-task **Tool Selection and Verification Record**: requirement, choice/rationale/cost, acceptance test, observed result, fallback/blocker. Passing a tool call is not acceptance.
5. Prefer no-extra-cost tooling; no paid generation, public deployment, subscription, or irreversible action without teacher approval.
6. Keep a readable, modular codebase with original assets and deterministic offline release packaging. Prefer Phaser and accessible HTML if technical validation supports them; don't force an unsuitable engine.
7. Run actual browser/playthrough tests for all chapters, wrong answers, branches, save/restore, export, and mobile/touch/reduced-motion/offline. Inspect visual screenshots. Do not label an unverified build final.
8. Preserve approved v6 references as immutable benchmarks. Use a distinct working folder/branch and versioned release assets.

## Approval model

Teacher signs off consequential curriculum/creative/cost changes and the first fully playable new-architecture vertical slice. Codex/assistant owns ordinary tool choices, implementation, and QA. Report blockers; never quietly lower the standard.

## Public-repository safeguard

The repository may be public. Never commit identifiable student records, private classroom documents, copyrighted textbook scans, credentials, or other sensitive information. If a required source cannot be shared, record the blocker and request an authorized private source. Reference games remain approved exemplars only; do not edit them in place.


## Canonical shared game-studio contract (2026-11-24)

For **all** school EAL and tutoring game design, changes, audits, QA or releases: read `studio/README.md`, `studio/STUDIO_REGISTRY.md`, `studio/standards/PRODUCTION_CONTRACT.md` and `studio/standards/VISUAL_AND_INTERACTION_GATE.md`, plus the active game's exact source and scoped instructions (`tutoring-games/AGENTS.md` for tutoring). The existing v6 restoration and Section 9 governance requirements above remain in force. Do not assume all learners are secondary-school students.

Start new games from `studio/START_NEW_GAME.md` and the curriculum/asset/audio/QA templates. Author original art in ChatGPT, **transfer the real assets** and provenance into the game source, and use locally packaged Kokoro for **new** dialogue; never replace existing approved Jesse or other voice recordings without permission. Visual acceptance requires actual running screenshots, continuous motion/navigation video and teacher creative approval, **not just tests passing**. Block on missing art or source instead of generating vector placeholders.

**Broken Bridge:** use `studio/checkpoints/BROKEN_BRIDGE_CONTINUE.md` for “continue Broken Bridge” or “continue prototype.” Its v0.4 build is not approved; no reusable, released engine exists yet. Preserve all other releases and avoid paid generation/public deployment without authorization.
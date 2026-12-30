# STRATEGIC ZERO — UNIVERSAL DEVELOPMENT HANDOFF
Updated: 2026-12-30. Repository: https://github.com/pon4ikisdonut/strategiczero
**This is the continuity file for any future AI model or human. No earlier chat history required.**

## Game to build
A working Windows/Linux grand-strategy/strategic-command game: genre hybrid of Command Modern Operations / ICBM / Hearts of Iron IV; real-world temporal geography and any valid starting date 1955–2222 (historical data provenance; future explicitly fictional), playable solo against autonomous bots, observer, full sandbox, multiplayer public/private/dedicated servers through direct IP/LAN and Steamworks legitimate Spacewar AppID 480 **DEV TEST ONLY** (own AppID for shipping). Government decrees/laws, diplomacy treaties alliances and disarmament agreements, economics/budget/industry, research, custom equipment blueprints/production/warehouses/units, abstract strategic forces, dynamic AI, mod support and HOI-style cheat console. No mandatory war/ending; replayable counterfactual history. Game strategic weapons remain abstract, not real launch/targeting instructions.
**Detailed design:** docs/GDD.md. **Agent rules:** AGENTS.md. **Execution order:** docs/ROADMAP.md. **Architecture:** docs/ARCHITECTURE.md. **Decisions:** docs/DECISIONS.md.

## Initial verified baseline
On 2026-12-30 the public repo was main with only a tiny README.md; no verified game code, build, CI or tests. Documentation being added is a SPEC, not a game. **Every new agent MUST re-inspect the live repo** before trusting this snapshot.

## Mandatory continuation workflow
1. Open or clone repository; git status, branch, last ten commits, file tree. Read AGENTS.md, HANDOFF.md, docs/GDD.md, docs/ROADMAP.md, docs/ARCHITECTURE.md, docs/DECISIONS.md, README.md and actual source/tests.
2. Run existing build/tests/headless smoke with exact commands. Record actual output, distinguish planned from implemented.
3. Identify earliest incomplete milestone. Implement one small runnable end-to-end vertical slice, not only documents or an HTML mockup.
4. Preserve authoritative deterministic core, stable IDs, validated resource accounting, saves, explicit networking/permission and mod impact. Add tests.
5. Update this HANDOFF's current state, exact files, tests, blockers, SHA/PR and ONE next specific task. Update roadmap, ADR and GDD where needed. Commit a scoped change or open PR. Do not force push/erase user work or leak secrets.
6. Final report: what actually works, build/tests and results, what remains, and latest commit/PR link. Never invent accomplishments.

## Current state, last update 2026-12-30
- Source code/game executable: NOT IMPLEMENTED at baseline check.
- Documentation: GDD + AGENTS + HANDOFF + ROADMAP + ARCHITECTURE + DECISIONS drafted.
- CI and tests: NOT IMPLEMENTED / NOT RUN.
- Mods, multiplayer, AI, cheats: SPEC ONLY.
- Latest docs commit SHA (2026-12-30): 902aae491407c297034a07379ff6d2f8220b1e19 (check latest HEAD at start of session). No game code commit confirmed.
- Immediate next task: P0 bootstrap **runnable** project: pinned Godot 4 client, C++20 deterministic WorldState/SimClock/CommandBus with CMake/CTest tests and save roundtrip; minimal world start wizard validating 1955–2222 and display map/sample country; Linux/Windows CI and build instructions. Run/build/screenshot or headless test before marking P0.

## Nonnegotiable technical constraints
- Authoritative server core shared with solo. AI, player and cheat commands use one validated transaction handler. No arbitrary remote script execution. Multiplayer cheats admin/GM ACL and logged; taint cheated saves.
- Every factory output consumes real resources; no negative stocks; equipment blueprint versioned; units consume equipment/manpower; monetary units fixed point; save/replay versioned and deterministic.
- Mods data-driven and sandboxed, strict manifest/dependencies/content hashes; server requires matching mod packs.
- Temporal map real and source-labeled; 2027–2222 explicit speculative future. No fabricated daily historical figures.
- Steamworks Spacewar 480 only legitimate testing, never cracked play/release workaround.
- Strategic combat is abstract political/game-level simulation, not operational nuclear targeting or weapon fabrication.
- No copying third-party proprietary game art/code/data.

## Ready-to-use prompt to paste into another model
Continue actual game development in https://github.com/pon4ikisdonut/strategiczero. Read AGENTS.md, HANDOFF.md, docs/GDD.md, docs/ROADMAP.md, docs/ARCHITECTURE.md and docs/DECISIONS.md, inspect current commits/code and run tests. Build the earliest missing milestone as working C++20/Godot software with a reproducible run path, automated tests and updated documentation. Maintain all specified systems (1955–2222 temporal real map, diplomacy, decrees, production/custom equipment, AI, multiplayer dedicated and Steam test, mods, sandbox and console). Never claim documentation alone is implementation. Update HANDOFF with exact completed code, tests/output, blockers, commit and ONE next action. Avoid real-world actionable weapon operations.

## Update this log after every coding session
UTC date:
Agent / model:
Branch and base SHA:
Implemented and verified:
Files changed:
Build steps and result:
Automated tests and result:
Known issues:
Decision/doc updates:
New commit SHA / PR:
ONE next action:

## Documentation expansion — 2026-12-31

Live baseline inspected at `2fe2372a8328005e415abee17d4dc07990d51dfa`: seven Markdown files, no verified source code or test infrastructure. Existing GDD, ARCHITECTURE, ROADMAP and DECISIONS retained byte-for-byte. Added [MASTER_GDD](docs/MASTER_GDD.md) with 47 proposed thematic specs and test/command IDs. No gameplay, Steam session or historical data importer was executed. The next agent must inspect current HEAD rather than relying on this base SHA. The exact SHA of the documentation change is available in the repository history.

**ONE next action:** implement P0 runnable minimal C++20 deterministic WorldState/SimClock/CommandBus (with CMake/CTest), snapshot roundtrip and pinned Godot 4 start wizard; read specs 02, 03, 40, 41, 42, 46 before changing code. Run actual tests and record logs; leave milestone NOT STARTED/IN PROGRESS until verified.


## Full thematic expansion — 2026-12-31

47 specification files now total 641242 UTF-8 bytes, measured excluding MASTER_GDD and original documents. Includes 212 proposed command definitions, 462 typed-parameter contracts and 188 concrete integration scenarios, with unique design sections and standardized validation tables. Status remains PROPOSED / NOT IMPLEMENTED; these are test specifications, not executed tests. Base of this final expansion: `e4b799487165a9685f0061e0f118c6a8680dcf72`. Inspect actual current HEAD to obtain the final commit. No existing source code was removed or modified; original GDD/ROADMAP/ARCHITECTURE/DECISIONS retained.

Continuation contract: read [MASTER_GDD](docs/MASTER_GDD.md) and the relevant 47-system index; all original requirements and pending ADRs remain. The exact prior 47-filename list from earlier discussion was unavailable; the thematic organization follows GDD/ROADMAP coverage. The thematic language is Russian with English identifiers, and original GDD retained in English.

ONE next action: create P0 runnable deterministic C++20 core with pinned CMake/CTest, SimClock Gregorian date, typed CommandBus and versioned snapshot roundtrip, plus minimal pinned Godot 4 date/country wizard. Verify actual Windows/Linux builds and tests; record file paths and exact evidence in this handoff. Do not mark milestones complete from documentation or invent historical data/Steam test results.

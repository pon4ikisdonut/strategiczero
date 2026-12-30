# STRATEGIC ZERO — MASTER GDD

Updated 2026-12-31. [Original GDD](GDD.md) · [Architecture](ARCHITECTURE.md) · [Roadmap](ROADMAP.md) · [Decisions](DECISIONS.md) · [Handoff](../HANDOFF.md) · [Agent instructions](../AGENTS.md)

## Entry point

Read the original GDD in full before implementing. It remains intact. This master indexes 47 proposed thematic specifications; each is a design contract and test plan, not proof of implementation. Start at P0, then follow the earliest unfinished milestone. Use English/Ukrainian/Russian localization; the detailed documents use Russian exposition and English identifiers.

## Cross-cutting contract (proposal)

All commands named in the thematic specifications are logical identifiers, not existing functions. Query-like operations are read-only and cannot change the simulation. Authority, ownership, legislation, visibility, schema/range, expected revision and resource reservations are enforced by the server-side command bus. Amounts use checked fixed-point quantities with explicit canonical units; dates use Gregorian UTC and exclusive upper validity endpoints. A failure changes no authoritative world data. A repeat with the same id and identical payload returns the recorded result, not a second mutation; mismatched payload with reused id is rejected. IDs are stable and namespaced, display strings are localized. Mod dependencies and exact content hashes are saved. All UI names are proposals; original visual design only. No real-world weapon engineering, launch or targeting procedures.

## Source baseline and interpretation

Original GDD remains unchanged and normative for all scope and feature requirements. If a proposed detailed rule differs from original GDD or an accepted ADR, keep the original requirement and record a proposed ADR rather than silently overriding it. The detailed specs are incremental engineering design—not an implemented feature list.

## Specification index

| ID | System | Milestone | Proposed commands |
|---|---|---|---:|
| 01 | [Концепция и цикл игры](specs/01_PRODUCT_VISION.md) | P0/P8 | 3 |
| 02 | [Режимы и мастер кампании](specs/02_CAMPAIGN_MODES.md) | P0/P1/P6 | 3 |
| 03 | [Календарь, время и scheduler](specs/03_CALENDAR_SIMULATION_CLOCK.md) | P0/P1 | 3 |
| 04 | [Исторические данные и происхождение](specs/04_HISTORICAL_DATA_PROVENANCE.md) | P1/P7 | 4 |
| 05 | [GIS и карта Земли](specs/05_EARTH_MAP_GIS.md) | P1/P7 | 4 |
| 06 | [Государства и преемственность](specs/06_COUNTRIES_BORDERS_SUCCESSION.md) | P1/P7 | 4 |
| 07 | [Сценарии и будущее](specs/07_SCENARIOS_FUTURE_GENERATION.md) | P1/P7 | 3 |
| 08 | [Население и общество](specs/08_POPULATION_SOCIETY.md) | P2/P7 | 3 |
| 09 | [Конституция и правительство](specs/09_GOVERNMENT_CONSTITUTION.md) | P3 | 3 |
| 10 | [Парламент и выборы](specs/10_PARLIAMENT_ELECTIONS.md) | P3 | 4 |
| 11 | [Законы, указы и программы](specs/11_LAWS_DECREES.md) | P3 | 5 |
| 12 | [Кабинет и AI-министры](specs/12_CABINET_DELEGATION.md) | P3 | 4 |
| 13 | [Макроэкономика](specs/13_MACROECONOMY.md) | P2/P7 | 4 |
| 14 | [Казна, налоги, долг](specs/14_TREASURY_TAX_DEBT.md) | P2 | 6 |
| 15 | [Труд, образование и кадры](specs/15_LABOR_EDUCATION.md) | P2/P7 | 4 |
| 16 | [Рынки и ресурсы](specs/16_RESOURCES_MARKETS.md) | P2 | 4 |
| 17 | [Торговля, валюта и санкции](specs/17_TRADE_FX_SANCTIONS.md) | P2/P3 | 4 |
| 18 | [Инфраструктура и стройка](specs/18_INFRASTRUCTURE_CONSTRUCTION.md) | P2 | 4 |
| 19 | [Энергетика и коммунальные сети](specs/19_ENERGY_UTILITIES.md) | P2 | 4 |
| 20 | [Фабрики, рецепты и очереди](specs/20_FACTORIES_PRODUCTION.md) | P2/P4 | 6 |
| 21 | [Склады и физическая бухгалтерия](specs/21_WAREHOUSES_INVENTORY.md) | P2/P4 | 6 |
| 22 | [Транспорт и логистика](specs/22_LOGISTICS_TRANSPORT.md) | P2/P4 | 5 |
| 23 | [Наука и технологии](specs/23_RESEARCH_TECHNOLOGY.md) | P3/P4/P7 | 5 |
| 24 | [Конструктор техники](specs/24_EQUIPMENT_DESIGNER.md) | P4 | 5 |
| 25 | [Прототипы, закупки, модернизация](specs/25_PROTOTYPES_PROCUREMENT.md) | P4 | 5 |
| 26 | [Формирования и снабжение](specs/26_UNITS_ORGANIZATION.md) | P4 | 5 |
| 27 | [Абстрактное игровое командование](specs/27_ABSTRACT_MILITARY_COMMAND.md) | P4 | 4 |
| 28 | [Сдерживание и кризисы](specs/28_STRATEGIC_DETERRENCE_CRISIS.md) | P4/P7 | 5 |
| 29 | [Катастрофы и восстановление](specs/29_DISASTERS_RECONSTRUCTION.md) | P4/P7 | 4 |
| 30 | [Дипломатия и отношения](specs/30_DIPLOMACY_RELATIONS.md) | P3 | 4 |
| 31 | [Конструктор договоров](specs/31_TREATY_DESIGNER.md) | P3/P7 | 6 |
| 32 | [Переговоры, ратификация и соблюдение](specs/32_NEGOTIATION_RATIFICATION.md) | P3/P7 | 7 |
| 33 | [Организации и союзы](specs/33_ORGANIZATIONS_ALLIANCES.md) | P3/P7 | 5 |
| 34 | [Боты и планирование](specs/34_AI_BOTS.md) | P1/P8 | 5 |
| 35 | [События, цели и наблюдатель](specs/35_EVENTS_VICTORY_OBSERVER.md) | P1/P8 | 4 |
| 36 | [Sandbox и GOD-редактор](specs/36_SANDBOX_WORLD_EDITOR.md) | P5 | 4 |
| 37 | [Консоль и читы](specs/37_CONSOLE_CHEATS.md) | P5/P6 | 6 |
| 38 | [Моды, манифест и schema](specs/38_MODS_CONTENT_SCHEMA.md) | P5 | 5 |
| 39 | [SDK и sandbox API](specs/39_MOD_RUNTIME_SDK.md) | P5/P8 | 4 |
| 40 | [UI и локализация](specs/40_UI_UX_LOCALIZATION.md) | P0/P8 | 4 |
| 41 | [C++20 core и CommandBus](specs/41_CORE_COMMAND_BUS.md) | P0 | 5 |
| 42 | [Сохранения и реплеи](specs/42_SAVE_REPLAY_MIGRATION.md) | P0/P6 | 5 |
| 43 | [Сеть и мультиплеер](specs/43_NETWORK_MULTIPLAYER.md) | P6 | 6 |
| 44 | [Dedicated server и администрирование](specs/44_DEDICATED_SERVERS_ADMIN.md) | P6 | 5 |
| 45 | [Steamworks и Spacewar 480 test only](specs/45_STEAMWORKS_SPACEWAR.md) | P6 | 4 |
| 46 | [Тесты, CI и производительность](specs/46_TESTING_PERFORMANCE_CI.md) | P0/P8 | 5 |
| 47 | [Релиз и универсальная передача](specs/47_RELEASE_ROADMAP_HANDOFF.md) | P0/P8 | 5 |

## Continuation order

1. Read the repository status and existing files; verify live HEAD and current tests.
2. P0: pinned Godot 4 + C++20 core, CMake/CTest, clock, typed bus, snapshot and UI date wizard. Start with specs 02, 03, 40, 41, 42, 46.
3. P1: temporal geo/history plus scenario, country, bots and basic save; P2: ledger, factories, storage and logistics; P3: domestic and international law; P4: original game equipment and abstract units; P5: sandbox/mods; P6: dedicated server, network and legitimate Steam dev test; P7: sourced data/fiction generation; P8: scale and polish.
4. A feature is DONE only when code, user path, save/replay, permissions, tests, and handoff are verified. No milestone has been marked complete by this documentation update.

## Common test fixture contract

Expanded 2026-12-31. The 47 specifications now include 641,242 UTF-8 bytes (thematic files only), 212 proposed commands, 462 parameter contracts and 188 separately identified end-to-end synthetic test scenarios. This count includes narrative, tables, equations, state models, logical schemas, example JSON payloads and acceptance cases; it is not a count of implemented tests or gameplay features. These designs and fixtures are proposals until code and actual test runs prove them.

- Fixture inputs are synthetic and not verified historical facts, account credentials, real weapon procedures or claims of actual tests. The fixture builder must create correct records for each typed ID and bind actual digests and revisions. Shape examples are not a complete approved wire schema; exact serialization/units/rounding are ADR decisions. Domain-specific authoritative preconditions must be satisfied in the positive case. For source data use the historical provenance rules (specs 04–07). Future 2027–2222 remains fictional.
- Common ID: bounded valid UTF-8 namespace-qualified stable identifier, case-sensitive, no display-name coercion, foreign scope rejected, existing refs checked by declared kind and lifecycle. New request/transaction IDs are unique, repeated same ID+payload idempotent, conflicting reused ID rejected. Exact version refs include positive immutable revision; do not resolve silently to newest.
- Numeric fields use explicit checked widths or fixed-point minor units, canonical dimensions and deterministic conversion/rounding; reject invalid types, NaN/infinity, overflow, forbidden negatives, wrong unit and semantic range. Money is a currency-bearing ledger, not physical stock. Dates are Gregorian UTC for simulation, date-only validity with exclusive upper boundary; intervals nonempty and ordered. Set order canonical; maps bounded typed keys/values. Text bounded valid UTF-8, no code evaluation, no unsafe paths, sanitize logs.
- Proposed error codes in per-field cases (MISSING_FIELD, BAD_TYPE, UNKNOWN_REF, REF_SCOPE_DENIED, RANGE, OVERFLOW, HASH_MISMATCH, STALE_REVISION, etc.) form a logical contract. Implementation shall map them to a canonical error registry, documented with explicit ADR if names differ. For each negative case mutate one field relative to valid baseline, assert error and path, no unintended events, unchanged authoritative revision/hash, and no hidden-data exposure. Optional fields accept absence/null only according to the action's declared semantics. Test the applicable semantic boundary separately from the encoding boundary.
- For each positive intent capture exact state/actor/seed/content lock and expected events, run twice or replay where applicable; physical/money/role/legal invariants must hold. Query/preview operations never mutate authoritative state. Save/load at intermediate state and prove roundtrip for affected stateful subsystem. Cross-system scenarios Gnn are integration acceptance; Cnn/Tnn are original command and expected edge behavior; Pnn parameter tests are supplemental schema/negative coverage. Do not claim execution before code exists and real test output is recorded.
- Ready gate: compile and run the code, reproduce unit/negative/integration cases, playable GUI or meaningful CLI path, permissions/mod impact, save/replay and documented known limits. P0–P8 remain incomplete until evidence. Use earliest incomplete vertical slice; source code takes priority over another documentation-only expansion.

## Current scope and open decisions

Detailed schemas are logical and contract/test proposals, not an approved binary protocol or exact historical dataset. Pending decisions remain in DECISIONS.md. The first implementation must pin Godot 4.x and C++20/CMake/CTest versions, choose binding boundary and initial save format, establish deterministic command bus/clock, and implement a small sample world and start wizard. No actual game executable, historical dataset, Steam session or test run has been asserted by this documentation expansion.

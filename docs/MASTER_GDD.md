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

# SZ-SPEC-46 — Тесты, CI и производительность

**Milestone:** P0/P8 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

CTest, Godot smoke, Linux/Windows CI, deterministic replay, property tests, long-run AI, network cases/profile. 1080p60fps, 200+ countries, 15k regions, 50k aggregated cities aspirational.

## 2. Модель и абстрактные формулы

p95 tick duration; simSpeed=simSeconds/wallSecond; compare same hardware/flags/seed/content.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Case{id,fixture,seed,steps,assertions}`
- `Run{id,commit,platform,compiler,result,artifact}`
- `Benchmark{id,scenario,scale,p50,p95,memory}`
- `Defect{id,seed,trace,expected,actual}`

## 4. Состояния и инварианты

Run queued→building→executing→passed/failed/skipped; defect reported→reproduced→fixed→verified.

Skipped and not-run cannot count as passed; any performance claim identifies hardware, revision and scenario.

## 5. Команды, проверки и UX

### SZ-46-C01 — `QA.RunCore`

- Payload: `suiteId:Id; seed:u64`.
- Предусловия и переход: Build pinned; CTest exact exit/log.
- Граничное условие: Failed build not test pass.
- UI / проверяемый сценарий: Conservation/denial.

### SZ-46-C02 — `QA.RunProperties`

- Payload: `propertyId:Id; seed:u64; iterations:u32`.
- Предусловия и переход: Generate bounded commands, verify invariants.
- Граничное условие: Save minimal repro.
- UI / проверяемый сценарий: No negative stock.

### SZ-46-C03 — `QA.RunSlice`

- Payload: `scenarioId:Id; scriptId:Id`.
- Предусловия и переход: World→factory→stock→save→load; actual UI path.
- Граничное условие: Mock not playable.
- UI / проверяемый сценарий: Hash equal.

### SZ-46-C04 — `QA.RunNetwork`

- Payload: `clients:u32; profile:Id`.
- Предусловия и переход: 2-client handshake, mismatch, ACL, reconnect, secrecy.
- Граничное условие: Retry no duplicate.
- UI / проверяемый сценарий: Network matrix.

### SZ-46-C05 — `QA.RunCentury`

- Payload: `scenarioId:Id; seed:u64; years:u16`.
- Предусловия и переход: Headless centuries, check ledgers, memory, events.
- Граничное условие: No fabricated stability claim.
- UI / проверяемый сценарий: Trend report.

## 6. Межсистемные связи

- [03 Календарь, время и scheduler](03_CALENDAR_SIMULATION_CLOCK.md)
- [20 Фабрики, рецепты и очереди](20_FACTORIES_PRODUCTION.md)
- [21 Склады и физическая бухгалтерия](21_WAREHOUSES_INVENTORY.md)
- [34 Боты и планирование](34_AI_BOTS.md)
- [41 C++20 core и CommandBus](41_CORE_COMMAND_BUS.md)
- [42 Сохранения и реплеи](42_SAVE_REPLAY_MIGRATION.md)
- [43 Сеть и мультиплеер](43_NETWORK_MULTIPLAYER.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: проверены тесты SZ-46-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. QA, coverage matrix, reproducibility and performance gates

| Suite | Fixture | Evidence |
|---|---|---|
| P0 CTest | synthetic country, calendar, command bus, save | build log, exact exit, hashes |
| Calendar/history | valid bounds/leaps, temporal event cutoff | coverage and date tests |
| GIS | antimeridian/enclave/overlap, source labels | geometry QA + UI pick |
| Economy | cash/budget/debt, fixed point rounding | ledger reconciliation |
| Production | full/short BOM, WIP/duplicate QC | stock event traces |
| Logistics | edge capacity, reroute, arrival | transit conservation |
| Government | authority, vote, effective date | legal transition log |
| Diplomacy | rev signatures, ratification, compliance | obligation audit |
| Equipment | immutable version, refit, unit assignment | inventory refs |
| Mods | missing dependency/cycle/override/hash | validator report |
| Console | ACL, parsing, idempotency, taint | denied mutation checks |
| Network | 2 clients, secret views, mod mismatch, reconnect | actual server/client logs |
| Steam test | controlled SDK/dev only | separate manual result |
| Long run | 50/100/200 years with AI | deterministic state & metrics |
| UI | wizard, representative economy/treaty action, save | screenshot/log/actual run |
Acceptance test form: ID, milestone, commit, engine/schema/mod hash, fixture seed, preconditions, steps/command IDs, expected domain events and final invariants, actual, platform/compiler, duration, result PASS/FAIL/SKIP/NOT RUN, log artifact. Reproduce deterministic failures by minimal starting snapshot and command stream. Property test generates bounded legal/invalid commands, checks invariants after each accepted/rejected state; shrink sequence where possible. Failure preserves original seed and event trace. Not-run/skipped cannot count as pass. CTest headless runs on both Linux and Windows via pinned toolchain; Godot client smoke actual run, not static mock. CI build matrix records artifacts and debug/release distinction, warnings, test results. Exact commands and paths documented after implementation; don't fabricate logs.
Performance: aim 1080p60fps on defined midrange GPU, 200+ countries/historical entities, 15k regions, 50k aggregated cities, 100+ resources, 200 plant classes, 1500 techs, 5000 variants, 300 policies, 100 clause types aspirational full scope, not MVP or guaranteed. Profile actual scale: 2 vs 20 vs 200 countries; independent 100/1000/15k region map; 1k/10k queued events; 2/8/16 clients, 32+ later. Record hardware/OS/build flags/content seed and configuration, p50/p95/p99 tick/render ms, sim seconds per wall second, memory peak/growth, queue depth, packet/delta bandwidth, load/save times. Compare same fixture and hardware across changes. UI FPS separate from headless tick rate; requested speed may exceed effective without skipping due events.
Regression properties: all quantities nonnegative except documented signed monetary accounts; doubling command retry no extra mutation; Σ debit=credit per currency; each lot unique place; blueprint refs immutable; legal hash matching; no secrets unauthorized view; save/replay deterministic; mod hash parity; scheduler stable ordering; AI no hidden resources. Stress events can legally collapse economies or states but no arithmetic overflow, unbounded events/memory or impossible physical stock. Do not tune AI difficulty by cheating. Crash test persistence, transaction late rollback, invalid input fuzzing controlled, network message size validation. Golden save fixtures versioned and migration tested, no copyrighted assets.
Definition of done per feature: code compiled, unit/property/integration results, user-facing path, permissions and mod impact, save/replay if stateful, documentation and SHA, known limits. Every milestone READY only when required gates pass; roadmap NOT STARTED/In Progress until evidence. Report exact result independently, never mark complete from proposed documents. Test specs IDs should link to implementation test names and CI artifacts. Performance targets not contractual until benchmark accepted.

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-46-G01 | Same deterministic fixture on Linux and Windows, same schema/content. | Run CTest golden stream. | Same canonical hash; report real compiler/exits. |
| SZ-46-G02 | Generated invalid command sequences, seed17, bounds declared. | Property test. | No negative stock/overflow; failure shrink trace preserved. |
| SZ-46-G03 | Bench 2 clients and 16 clients same hardware/flags/seed. | Compare p95 tick and bandwidth. | Measured numbers, no unverified32+ claim. |
| SZ-46-G04 | CI build failed before running tests. | Mark Run status/report. | Build fail, tests NOT RUN, milestone not DONE. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-46-P01: QA.RunCore

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "suiteId": "fixture:qa_runcore_suiteid_existing",
  "seed": 7
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-46-P01-01 | `suiteId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:qa_runcore_suiteid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-46-P01-02 | `seed: u64` | u64 exact integral value; max 18446744073709551615; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 18446744073709551616 → OVERFLOW/RANGE | — |

### SZ-46-P02: QA.RunProperties

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "propertyId": "fixture:qa_runproperties_propertyid_existing",
  "seed": 7,
  "iterations": 1
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-46-P02-01 | `propertyId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:qa_runproperties_propertyid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-46-P02-02 | `seed: u64` | u64 exact integral value; max 18446744073709551615; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 18446744073709551616 → OVERFLOW/RANGE | — |
| SZ-46-P02-03 | `iterations: u32` | u32 exact integral value; max 4294967295; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 4294967296 → OVERFLOW/RANGE | — |

### SZ-46-P03: QA.RunSlice

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "scenarioId": "fixture:qa_runslice_scenarioid_existing",
  "scriptId": "fixture:qa_runslice_scriptid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-46-P03-01 | `scenarioId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:qa_runslice_scenarioid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-46-P03-02 | `scriptId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:qa_runslice_scriptid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-46-P04: QA.RunNetwork

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "clients": 1,
  "profile": "fixture:qa_runnetwork_profile_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-46-P04-01 | `clients: u32` | u32 exact integral value; max 4294967295; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 4294967296 → OVERFLOW/RANGE | — |
| SZ-46-P04-02 | `profile: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:qa_runnetwork_profile_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-46-P05: QA.RunCentury

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "scenarioId": "fixture:qa_runcentury_scenarioid_existing",
  "seed": 7,
  "years": 50
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-46-P05-01 | `scenarioId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:qa_runcentury_scenarioid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-46-P05-02 | `seed: u64` | u64 exact integral value; max 18446744073709551615; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 18446744073709551616 → OVERFLOW/RANGE | — |
| SZ-46-P05-03 | `years: u16` | u16 exact integral value; max 65535; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 65536 → OVERFLOW/RANGE | — |


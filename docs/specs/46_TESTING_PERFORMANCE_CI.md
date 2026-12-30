# SZ-SPEC-46 — Тесты, CI и производительность

**Milestone:** P0/P8 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

CTest, Godot smoke, Linux/Windows CI, deterministic replay, property tests, long-run AI, network cases/profile. 1080p60fps, 200+ countries, 15k regions, 50k aggregated cities aspirational.

## 2. Модель и абстрактные формулы

p95 tick duration; simSpeed=simSeconds/wallSecond; compare same hardware/flags/seed/content.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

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

Критерий готовности: все SZ-46-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

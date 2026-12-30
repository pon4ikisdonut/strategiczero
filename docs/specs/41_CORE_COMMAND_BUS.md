# SZ-SPEC-41 — C++20 core и CommandBus

**Milestone:** P0 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Godot4 pinned client, portable C++20 CMake/CTest, GDExtension или loopback (ADR pending); solo и dedicated одинаково authoritative. UI не имеет writable WorldState.

## 2. Модель и абстрактные формулы

eventOrder=(tick,phase,sequence,id); fixed-point checked; canonical hash stable ordering; seeded domain RNG.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `WorldState{schema,tick,entities,ledgers,modLock,rng,rev}`
- `Envelope{id,actor,kind,payload,expectedRev,seq}`
- `Result{status,error,events,rev}`
- `Event{id,tick,phase,seq,kind,payload}`

## 4. Состояния и инварианты

Command received→validated→staged→committed/rejected; event queued→applied; world revisions monotonic.

Reject late validation with no partial events/stock changes; stable replay hash across builds of same compatible version.

## 5. Команды, проверки и UX

### SZ-41-C01 — `Core.Validate`

- Payload: `envelope:Typed`.
- Предусловия и переход: Schema, auth, ACL, ownership, fog, law, stock, rev; read-only.
- Граничное условие: No UI authorization.
- UI / проверяемый сценарий: Bad ownership no mutation.

### SZ-41-C02 — `Core.Execute`

- Payload: `envelope:Typed`.
- Предусловия и переход: Stage→invariants→atomic commit events/rev.
- Граничное условие: Late failure rollback all.
- UI / проверяемый сценарий: Resource spend once.

### SZ-41-C03 — `Core.AcceptSequence`

- Payload: `actor:Id; commandId:Id; seq:u64`.
- Предусловия и переход: Track id+payloadHash.
- Граничное условие: Same ID with different payload reject.
- UI / проверяемый сценарий: Duplicate packet returns cached result.

### SZ-41-C04 — `Core.ComputeHash`

- Payload: `revision:u64`.
- Предусловия и переход: Canonical ordered serialize; exclude transient UI.
- Граничное условие: No pointer/unordered iteration dependence.
- UI / проверяемый сценарий: Windows/Linux equal hash.

### SZ-41-C05 — `Core.GetView`

- Payload: `viewer:Id; revision:u64`.
- Предусловия и переход: Immutable projection, ACL.
- Граничное условие: No writable pointer.
- UI / проверяемый сценарий: UI cannot modify stock.

## 6. Межсистемные связи

- [03 Календарь, время и scheduler](03_CALENDAR_SIMULATION_CLOCK.md)
- [14 Казна, налоги, долг](14_TREASURY_TAX_DEBT.md)
- [21 Склады и физическая бухгалтерия](21_WAREHOUSES_INVENTORY.md)
- [34 Боты и планирование](34_AI_BOTS.md)
- [37 Консоль и читы](37_CONSOLE_CHEATS.md)
- [42 Сохранения и реплеи](42_SAVE_REPLAY_MIGRATION.md)
- [43 Сеть и мультиплеер](43_NETWORK_MULTIPLAYER.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-41-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

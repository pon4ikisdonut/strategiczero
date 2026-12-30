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

## 8. Инженерный контракт core: схема пакетов и транзакции

Planned repo layout core/ C++20 portable simulation, client/ Godot4, server/ headless host, content/ namespaced packs, mods/examples, tools/ validators/importers, tests/ fixtures, scripts/ packaging, .github/workflows/ CI. Не утверждать наличие до code. Core не зависит от Godot, SDL, Steam, wall time или filesystem UI. P0 pin compiler/CMake/Godot versions and platform matrix. GDExtension boundary versus loopback unresolved ADR; обе реализации используют authoritative service interface. Wire/save formats independent of in-memory struct layout. C++ compilation uses explicit integer widths, fixed point, no pointer-dependent iteration, checked arithmetic. UI adapters own view models, never pointer to mutable core.
| Module | Owned state | Interface |
|---|---|---|
| WorldRegistry | stable entity IDs/revisions | lookup, staging change |
| SimClock/Scheduler | tick, due queue, phase/sequence | advance, pause |
| CommandRegistry | kind/schema/capability/handler | validate/dispatch |
| Transaction | staged mutations, ledger checks | commit/rollback |
| RNG | domain streams and counters | deterministic bounded values |
| GeoHistory | temporal facts/features | resolve by date |
| Economy/Inventory | money/physical ledgers | reserve/consume/post |
| Domestic/Diplomacy | legal instruments and obligations | typed transitions |
| Design/Production | exact blueprint/recipe versions | immutable refs/jobs |
| AI | memory/plans scoped view | submit intents |
| Content/Mods | locked schema registry | load/validate |
| Persistence | snapshot/event log/migrations | write/load/replay |
| ViewPolicy | roles/fog/export projection | immutable DTOs |
| Transport | auth/session/sequence | submit and subscribe |
Proposed CommandEnvelope includes commandId, actorId, capabilityStamp, commandKind, payloadVersion, typed payload, expectedRevision, clientSeq, desiredTick optional. Server authenticates actor, assigns authoritative sequence and tick; client cannot forge authority or earlier timeline. Validation order parse/schema/size → origin/auth → capability/ownership/visibility → legislation/eligibility → stale revision → unit/range/resource requirements → stage → invariants → commit new revision and ordered event list. Involved domains share transaction scope, no partial side effects if late failure. E.g. factory order reserves treasury and stock; if stock check fails, treasury reservation not left behind. UI ack status accepted/rejected, structured error with argument/entity/expected/current where visible, resulting revision and event IDs. Repeated ID same actor+payloadHash returns recorded outcome; reused ID different payload reject. Keep bounded idempotency cache and durable log policy (ADR). Commands query vs mutate separately. AI, scheduler and cheats get explicitly scoped internal actor/capability; no bypass of invariants.
World revision increases only committed mutation; queries/preview don't alter simulation hash. Canonical hash includes authoritative entities sorted stable ID, quantities, money, time, due events, mod lock, RNG streams, taint; excludes caches/UI/transient logs and nondeterministic platform details. Build version/canonical serialization version included in replay header. RNG keyed seed/domain/event/stream counter, no ambient OS entropy. Map iteration stable sorted keys; use exact fixed decimal scale for finances/resources and rational conversion. Overflow check before commit; error no mutation. Numeric model uses deterministic rounding policy, coupled loops tested on Windows and Linux. No threading race decides authoritative event order; workers can compute pure suggestions, commit serial deterministic order.
P0 slice: WorldFactory.create synthetic country and date; SimClock advance; CommandBus typed treasury add/transfer simulation fixture (not open cheat in normal mode); event journal; Snapshot write/load; headless executable; CTest fixture; Godot minimal wizard and view. Build CMake configurations Debug/Release x64, pin toolchain in CI. Exact commands documented once real code exists. Acceptance: same seed and intents hash twice, negative quantities reject, duplicate event once, late transaction rollback, save/load/replay, platform parity, UI no mutable handle, AI submits same interface, test report tied to commit. Unresolved decisions: Godot boundary, wire format, SQLite/history store, migrations, script sandbox, imagery licenses—update ADRs, not silent commitments.

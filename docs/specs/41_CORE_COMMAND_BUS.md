# SZ-SPEC-41 — C++20 core и CommandBus

**Milestone:** P0 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Godot4 pinned client, portable C++20 CMake/CTest, GDExtension или loopback (ADR pending); solo и dedicated одинаково authoritative. UI не имеет writable WorldState.

## 2. Модель и абстрактные формулы

eventOrder=(tick,phase,sequence,id); fixed-point checked; canonical hash stable ordering; seeded domain RNG.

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

Критерий готовности: проверены тесты SZ-41-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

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

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-41-G01 | Command reserves money then discovers insufficient stock in staged check. | Execute. | Atomic rollback; no reserve or event changes. |
| SZ-41-G02 | Duplicate id K same actor/payload, then id K changed payload. | Execute three times. | Same ack for repeat, conflict for change, one mutation. |
| SZ-41-G03 | Canonical entities inserted different order in two fixtures. | ComputeHash, same events. | Equal hash stable iteration. |
| SZ-41-G04 | AI and player submit equivalent permitted intent, same starting fixtures. | Execute each. | Equivalent rule/ledger result, audit origin differs by design; no bypass. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-41-P01: Core.Validate

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "envelope": {
    "id": "fixture:command",
    "actor": "fixture:authorized_actor",
    "kind": "Inventory.Reserve",
    "payload": {
      "resourceRef": "fixture:steel",
      "qty": "2",
      "purpose": "fixture:order"
    },
    "expectedRev": 1
  }
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-41-P01-01 | `envelope: Typed` | versioned typed schema | MISSING_FIELD | `raw_eval()` → BAD_TYPE; missing nested required field → MISSING_FIELD at nested path | — |

### SZ-41-P02: Core.Execute

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "envelope": {
    "id": "fixture:command",
    "actor": "fixture:authorized_actor",
    "kind": "Inventory.Reserve",
    "payload": {
      "resourceRef": "fixture:steel",
      "qty": "2",
      "purpose": "fixture:order"
    },
    "expectedRev": 1
  }
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-41-P02-01 | `envelope: Typed` | versioned typed schema | MISSING_FIELD | `raw_eval()` → BAD_TYPE; missing nested required field → MISSING_FIELD at nested path | — |

### SZ-41-P03: Core.AcceptSequence

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "actor": "fixture:core_acceptsequence_actor_existing",
  "commandId": "fixture:core_acceptsequence_commandid_new",
  "seq": 1
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-41-P03-01 | `actor: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:core_acceptsequence_actor_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-41-P03-02 | `commandId: Id` | ID ref (common contract) | MISSING_FIELD | reuse same ID with changed payload → ID_CONFLICT | — |
| SZ-41-P03-03 | `seq: u64` | u64 exact integral value; max 18446744073709551615; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 18446744073709551616 → OVERFLOW/RANGE | Sequence checked against session window; retry uses cache. |

### SZ-41-P04: Core.ComputeHash

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "revision": 1
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-41-P04-01 | `revision: u64` | u64 exact integral value; max 18446744073709551615; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 18446744073709551616 → OVERFLOW/RANGE | Compare against consistent authoritative revision; older valid integer may still be STALE_REVISION. |

### SZ-41-P05: Core.GetView

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "viewer": "fixture:core_getview_viewer_existing",
  "revision": 1
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-41-P05-01 | `viewer: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:core_getview_viewer_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-41-P05-02 | `revision: u64` | u64 exact integral value; max 18446744073709551615; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 18446744073709551616 → OVERFLOW/RANGE | Compare against consistent authoritative revision; older valid integer may still be STALE_REVISION. |


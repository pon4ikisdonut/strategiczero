# SZ-SPEC-42 — Сохранения и реплеи

**Milestone:** P0/P6 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Versioned snapshot+event log+mod lock+RNG+seed+tick+rules+taint; atomic write and backups; schema migration and replay checksums.

## 2. Модель и абстрактные формулы

load=checksum∧schemaSupported∧lockMatch∧invariants; replay finalHash=expected.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Header{formatVersion,worldId,tick,contentHash,stateHash,taint}`
- `Chunk{id,type,size,checksum}`
- `ReplayHeader{initialHash,lock,seed,engineVersion}`
- `Migration{id,from,to,transformVersion}`

## 4. Состояния и инварианты

Save staging→verified→committed; load validated→staged→activated; migration staged→verified/failed.

On corrupt header reject before allocating arbitrary chunk sizes; preserve input file and last known good backup.

## 5. Команды, проверки и UX

### SZ-42-C01 — `Save.Write`

- Payload: `slotId:Id; rev:u64`.
- Предусловия и переход: Consistent rev, temp write, verify, atomic replace.
- Граничное условие: Disk fail preserves last good.
- UI / проверяемый сценарий: Progress.

### SZ-42-C02 — `Save.Load`

- Payload: `slotId:Id; expectedLock:Hash`.
- Предусловия и переход: Size/hash/schema/mod validation, staging world.
- Граничное условие: Corrupt/truncated rejected.
- UI / проверяемый сценарий: Compatibility UI.

### SZ-42-C03 — `Replay.Run`

- Payload: `header:Typed; targetTick:Tick`.
- Предусловия и переход: Ordered commands/events; verify checkpoints.
- Граничное условие: Mismatch stops, report domain.
- UI / проверяемый сценарий: Timeline.

### SZ-42-C04 — `Save.Migrate`

- Payload: `slotId:Id; targetSchema:u32`.
- Предусловия и переход: Known chain, backup, staging result.
- Граничное условие: Unsupported migration leaves original.
- UI / проверяемый сценарий: Report.

### SZ-42-C05 — `Save.RotateBackups`

- Payload: `policy:Typed`.
- Предусловия и переход: Retain latest verified snapshots.
- Граничное условие: Never delete last good before new valid.
- UI / проверяемый сценарий: Autosave settings.

## 6. Межсистемные связи

- [03 Календарь, время и scheduler](03_CALENDAR_SIMULATION_CLOCK.md)
- [38 Моды, манифест и schema](38_MODS_CONTENT_SCHEMA.md)
- [39 SDK и sandbox API](39_MOD_RUNTIME_SDK.md)
- [41 C++20 core и CommandBus](41_CORE_COMMAND_BUS.md)
- [43 Сеть и мультиплеер](43_NETWORK_MULTIPLAYER.md)
- [44 Dedicated server и администрирование](44_DEDICATED_SERVERS_ADMIN.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: проверены тесты SZ-42-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. Формат сохранения, аварийная стойкость и миграция

Logical header: magic, formatVersion, engineCompatibility, schemaVersion, worldId, initialDate, currentTick, worldSeed, ruleSetHash, modLockHash, content registry hash, snapshotRevision, canonicalWorldHash, RNG state, taint, chunk directory and limits. Chunks stable type/order/size/checksum: country/territory, political, economic ledgers, inventory/lots/reservations, production/WIP, research/design, treaties/organizations, units/abstract orders, scheduler, bots/memory, mod state, metadata. No pointer dumps or native platform-dependent layouts. Encoding choice ADR; cap sizes and nesting before allocation. Large assets referenced by content hash, not embed copyrighted external material. Private server views not equivalent to full authoritative save; access restricts export.
Write path: acquire consistent committed revision; serialize temp in same approved save directory; compute checksums; flush according platform; verify headers/chunks and invariant load; atomic replace/rename where supported; mark last good; rotate backups only after successful durable snapshot. Failure disk full/permission/interrupt retains original. File name validated as slot ID, not arbitrary path; no path traversal. Server event log append durable order/transaction grouping, periodic snapshot and checkpoint. Durability policy documents what events can be lost on sudden termination without misreporting ack. If journal and snapshot mismatch, recover only validated contiguous chain; report missing tail rather than silently skip.
| Load stage | Validation | Failure outcome |
|---|---|---|
| header | magic/version, bounds | unsupported/corrupt |
| manifest | exact content lock/dependency versions | incompatible |
| checksums | chunks and lengths | reject before activation |
| parse | schema/unit/ref types | invalid report |
| migrations | declared version chain in staging | original untouched |
| invariants | accounts, stock, IDs, due events | reject |
| activate | complete candidate state | replace running world only after success |
ReplayHeader includes initial snapshot hash, engine/canonical schema version, content lock, initial RNG and ruleSet. Records ordered command/accepted event IDs, ticks, phases, payload/result hash. Replay may use accepted commands and verify emitted events against journal; choose canonical event replay design ADR. At checkpoints compare subsystem hashes to localize mismatch. Replaying with different mod content not accepted as same world. Save during pause and at phase boundary captures exact nextDue events and open legal/production orders. Idempotency after reload critical; replaying already consumed batch ID returns outcome. Tainted flag retained in snapshot and event history. Undo doesn't clear.
Migration chain pure/staged transforms versioned schema, maps old refs explicitly, handles renamed/split fields, units/rounding, missing default only declared semantic default; no guessing old quantities. Keep source save and write new slot with report; unsupported future schema blocked. Mod migration matching own namespace and hash. Backups retention by count/age, never remove last verified copy before new one good. UI save list date/tick, world version, content compatibility, tainted, last verified, backup/restore, explicit warning before overwrite; replay timeline and mismatch reason. Server automatic snapshots periodic simulation or wall maintenance policy declared; no credentials in save exports.
Tests: roundtrip each domain state, truncate/flip byte/header size overflow, unknown chunks supported policy, missing mod and wrong hash, migration old fixture and failure input unchanged, crash during temp write before rename, duplicate event after snapshot, corrupt journal tail, replay checkpoint mismatch, backup retention, same command stream Windows/Linux hash equality. Actual run evidence must include commit and file checksum.

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-42-G01 | Snapshot rev R before due event, save/load twice then advance. | Replay both. | Same final hash, event once and nextDue retained. |
| SZ-42-G02 | Temp file interrupted before atomic rename. | Load old slot. | Last good save readable; partial temp not activated. |
| SZ-42-G03 | Corrupt chunk byte/oversized length. | Save.Load. | Checksum/size error before unsafe allocation; running state unchanged. |
| SZ-42-G04 | Migration from known old schema, second fixture missing transform. | Migrate both. | First new slot verified, second original preserved and reason. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-42-P01: Save.Write

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "slotId": "fixture:save_write_slotid_existing",
  "rev": 1
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-42-P01-01 | `slotId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:save_write_slotid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-42-P01-02 | `rev: u64` | u64 exact integral value; max 18446744073709551615; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 18446744073709551616 → OVERFLOW/RANGE | Compare against consistent authoritative revision; older valid integer may still be STALE_REVISION. |

### SZ-42-P02: Save.Load

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "slotId": "fixture:save_load_slotid_existing",
  "expectedLock": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-42-P02-01 | `slotId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:save_load_slotid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-42-P02-02 | `expectedLock: Hash` | digest (hex proposal) | MISSING_FIELD | `xyz` → MALFORMED_HASH; valid different digest → HASH_MISMATCH | — |

### SZ-42-P03: Replay.Run

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "header": {
    "initialHash": "fixture:H0",
    "lock": "fixture:lock",
    "seed": 1,
    "engineVersion": "fixture:engine"
  },
  "targetTick": 100
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-42-P03-01 | `header: Typed` | versioned typed schema | MISSING_FIELD | `raw_eval()` → BAD_TYPE; missing nested required field → MISSING_FIELD at nested path | — |
| SZ-42-P03-02 | `targetTick: Tick` | Tick exact integral value; max 9223372036854775807; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 9223372036854775808 → OVERFLOW/RANGE | Deadline/target/event time checked against simulation UTC and phase, not wall time. |

### SZ-42-P04: Save.Migrate

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "slotId": "fixture:save_migrate_slotid_existing",
  "targetSchema": 1
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-42-P04-01 | `slotId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:save_migrate_slotid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-42-P04-02 | `targetSchema: u32` | u32 exact integral value; max 4294967295; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 4294967296 → OVERFLOW/RANGE | — |

### SZ-42-P05: Save.RotateBackups

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "policy": {
    "keepCount": 5,
    "keepLastVerified": true
  }
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-42-P05-01 | `policy: Typed` | versioned typed schema | MISSING_FIELD | `raw_eval()` → BAD_TYPE; missing nested required field → MISSING_FIELD at nested path | — |


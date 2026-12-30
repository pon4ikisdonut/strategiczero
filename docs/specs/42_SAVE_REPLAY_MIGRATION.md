# SZ-SPEC-42 — Сохранения и реплеи

**Milestone:** P0/P6 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Versioned snapshot+event log+mod lock+RNG+seed+tick+rules+taint; atomic write and backups; schema migration and replay checksums.

## 2. Модель и абстрактные формулы

load=checksum∧schemaSupported∧lockMatch∧invariants; replay finalHash=expected.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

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

Критерий готовности: все SZ-42-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

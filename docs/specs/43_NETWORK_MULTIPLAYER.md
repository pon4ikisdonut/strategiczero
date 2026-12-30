# SZ-SPEC-43 — Сеть и мультиплеер

**Milestone:** P6 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Authoritative server, intents, sequence, ACK, filtered deltas/snapshots, hot join/reconnect, sync checks, ACL, coop ministry roles, observer and AI AFK. 2–16 initial, 32+ after benchmark.

## 2. Модель и абстрактные формулы

accept=auth∧version∧lock∧ACL∧seq∧rateLimit; per-view checksum.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Session{id,actor,transport,auth,roles,lastSeq}`
- `Hello{protocol,engine,modHash,nonce,features}`
- `Intent{session,seq,cmdId,payload}`
- `Delta{baseRev,newRev,ops,viewChecksum}`
- `Grant{id,country,capabilities,expires}`

## 4. Состояния и инварианты

Session connecting→handshake→authed→roleGranted→syncing→active→disconnected/resuming→closed.

Handshake mismatch rejected before snapshot, ACL recheck every command; session tokens never replicated.

## 5. Команды, проверки и UX

### SZ-43-C01 — `Net.Hello`

- Payload: `protocol:Version; contentHash:Hash`.
- Предусловия и переход: Bound message, compatible protocol and mod lock.
- Граничное условие: Mismatch no snapshot.
- UI / проверяемый сценарий: Join error.

### SZ-43-C02 — `Net.Authenticate`

- Payload: `sessionId:Id; proof:Opaque`.
- Предусловия и переход: Verify identity, issue constrained actor.
- Граничное условие: No credential logs, expired proof fail.
- UI / проверяемый сценарий: Login.

### SZ-43-C03 — `Net.GrantRole`

- Payload: `actorId:Id; seatId:Id; permissions:Set`.
- Предусловия и переход: Admin capability, rules; expiry/revoke.
- Граничное условие: Economy role cannot issue defense order.
- UI / проверяемый сценарий: Role lobby.

### SZ-43-C04 — `Net.Submit`

- Payload: `seq:u64; cmdId:Id; payload:Typed`.
- Предусловия и переход: Auth+rate+ACL; command bus; ACK.
- Граничное условие: Retry idempotent.
- UI / проверяемый сценарий: Pending.

### SZ-43-C05 — `Net.Subscribe`

- Payload: `viewId:Id; lastRev:u64?`.
- Предусловия и переход: Filtered snapshot/delta.
- Граничное условие: Gap resync; secret clause absent in binary.
- UI / проверяемый сценарий: Sync progress.

### SZ-43-C06 — `Net.Resume`

- Payload: `token:Opaque; lastAck:u64`.
- Предусловия и переход: Authenticated actor; valid current seat and roles.
- Граничное условие: Revoke persists; AI fallback release atomic.
- UI / проверяемый сценарий: Reconnect.

## 6. Межсистемные связи

- [02 Режимы и мастер кампании](02_CAMPAIGN_MODES.md)
- [12 Кабинет и AI-министры](12_CABINET_DELEGATION.md)
- [34 Боты и планирование](34_AI_BOTS.md)
- [38 Моды, манифест и schema](38_MODS_CONTENT_SCHEMA.md)
- [41 C++20 core и CommandBus](41_CORE_COMMAND_BUS.md)
- [42 Сохранения и реплеи](42_SAVE_REPLAY_MIGRATION.md)
- [44 Dedicated server и администрирование](44_DEDICATED_SERVERS_ADMIN.md)
- [45 Steamworks и Spacewar 480 test only](45_STEAMWORKS_SPACEWAR.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-43-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

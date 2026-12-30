# SZ-SPEC-43 — Сеть и мультиплеер

**Milestone:** P6 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Authoritative server, intents, sequence, ACK, filtered deltas/snapshots, hot join/reconnect, sync checks, ACL, coop ministry roles, observer and AI AFK. 2–16 initial, 32+ after benchmark.

## 2. Модель и абстрактные формулы

accept=auth∧version∧lock∧ACL∧seq∧rateLimit; per-view checksum.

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

Критерий готовности: проверены тесты SZ-43-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. Протокол, роли и синхронизация авторитетного сервера

| Message | Direction | Order/reliability | Required fields |
|---|---|---|---|
| Hello | C→S | first reliable | protocolVersion,engineVersion,lockHash,features,nonce |
| HelloAck/Reject | S→C | reliable | requirements/error, session pending |
| AuthProof | C→S | secure transport | identity proof and fresh context |
| SeatRequest/Grant | C↔S | reliable | country, roles, expiry, capabilities |
| SnapshotBegin | S→C | ordered | viewId,revision,total bounds,checksum |
| SnapshotChunk/End | S→C | ordered/checksummed | chunk index,length,hash |
| Intent | C→S | reliable seq | cmdId,seq,payloadVersion,expectedRev,typed args |
| Ack/Reject | S→C | reliable | cmdId,result,event refs,revision |
| ViewDelta | S→C | revision chain | baseRev,newRev,ops,viewChecksum |
| Resume | C→S | secure | token,lastAck,viewRev |
| ResyncRequest | C→S | rate-limited | viewRev,checksum,error |
| Heartbeat | both | periodic | transport health only |
No final wire encoding chosen; ADR versioned binary/structured canonical messages, max size/chunk/schema, backwards compatibility. Server clock authoritative; packet arrival order within tick normalized by recorded sequence policy; different network conditions don't allow duplicate effects. Malformed length/range/type rejected before allocation. Transport abstraction supports offline loopback, LAN/direct IP, optional Steam. Server auth verifies actor; player cannot claim arbitrary country/role. Role grant scope: head of state, diplomacy, defense abstract, economy, industry, science, observer, moderator/GM (separate). Capability = grant∩game jurisdiction∩current state; role revoke applied at next validation. Never rely on hidden buttons or lobby metadata for auth.
Hot join handshake first content parity/version/identity, then seat reservation and filtered snapshot at revision R. Buffer deltas after R, apply strictly base match; gap/overflow/drop → resync new snapshot. Checksum per authorized view, not full hidden world hash; otherwise secret event leak. Server internal canonical hash used diagnostics. Secret treaty fields omitted from all serializers, search indexes, summaries, logs accessible to unrelated users, cache and predicted views. No full snapshot first then mask client side. Observer view separate delay/scope policy. Clients submit intents rather than mutate stocks; Ack binds exact command ID. Pending UI remains until result; no optimistic money/stock changes.
Reconnect: server issues time-limited actor-bound token, records last accepted seq; reauthenticate/validate current grants and world. Resume may reapply missing acks/deltas or full snapshot; duplicate intents idempotent. Revoked role not restored. AFK fallback controller assigned after timeout, returning human atomically takes role and old AI intents revalidated. Multiple users can manage different ministries same country, shared ledger reserves prevent races. Pause/speed votes per config (eligible seats/quorum/tie rule), wall heartbeat remains during pause.
Security and resource limits: secure auth proof, no secrets in logs, reject unknown message kinds and unexpected state, rate-limit by session/identity, max pending intents, bounded snapshot chunks/delta buffers, disconnect abuse, structured mismatch without leaking data. Reconnect token opaque no public display. Administrative actions separate scoped capabilities. Connection errors never bypass server permissions. LAN/direct IP independent from Steam; offline no mandatory external service.
Network fixtures: two clients equal lock, wrong protocol, differing one mod byte, invalid/expired auth proof, same ID same payload vs different, unauthorized economy role attempts defense order, stale revision resource conflict, secret clause absent from serialized byte fields, dropped delta, duplicate packet, mid-snapshot disconnect, reconnect after revoke, AI fallback race, pause during connection, oversized message, rate limiting, admin-only cheats. Metrics p50/p95 latency and bandwidth/delta size, tick lag and max clients 2–16 initial; 32+ only benchmark evidence. Full server integration saves and replay after two clients send validated actions.

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-43-G01 | Two clients same lock, authorized economy and diplomacy roles. | Connect, snapshot, each submits valid command. | Same authoritative ledger, filtered views differ per role. |
| SZ-43-G02 | Client wrong content hash, malformed payload length. | Hello then rejected input. | No snapshot; bounded diagnostic, no allocation overflow. |
| SZ-43-G03 | Client loses delta R→R+1, receives R+1→R+2. | Apply delta then resync. | Gap detection, snapshot refresh, correct view checksum. |
| SZ-43-G04 | Reconnect token valid but role revoked while disconnected. | Resume, submit old intent. | Only current permitted view, old role denied, AI fallback handled. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-43-P01: Net.Hello

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "protocol": "1.0.0",
  "contentHash": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-43-P01-01 | `protocol: Version` | declared protocol version structure | MISSING_FIELD | `unknown` → BAD_VERSION; incompatible valid version → VERSION_MISMATCH | Handshake checks compatibility before sending snapshot. |
| SZ-43-P01-02 | `contentHash: Hash` | digest (hex proposal) | MISSING_FIELD | `xyz` → MALFORMED_HASH; valid different digest → HASH_MISMATCH | — |

### SZ-43-P02: Net.Authenticate

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "sessionId": "fixture:net_authenticate_sessionid_existing",
  "proof": "fixture:opaque_test_token"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-43-P02-01 | `sessionId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:net_authenticate_sessionid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-43-P02-02 | `proof: Opaque` | bounded opaque bytes/string; secured transport/auth verifier | MISSING_FIELD | `` → INVALID_PROOF; expired or wrong actor proof → AUTH_DENIED | Use synthetic verifier fixture—not a real credential; never echo token in log. |

### SZ-43-P03: Net.GrantRole

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "actorId": "fixture:net_grantrole_actorid_existing",
  "seatId": "fixture:net_grantrole_seatid_existing",
  "permissions": [
    "economy"
  ]
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-43-P03-01 | `actorId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:net_grantrole_actorid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-43-P03-02 | `seatId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:net_grantrole_seatid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-43-P03-03 | `permissions: Set` | bounded distinct typed IDs/enum values, canonicalize ordering | MISSING_FIELD | `["economy","economy"]` → DUPLICATE_MEMBER or explicit canonical policy; `["fixture:unknown"]` → UNKNOWN_REF | — |

### SZ-43-P04: Net.Submit

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "seq": 1,
  "cmdId": "fixture:net_submit_cmdid_new",
  "payload": {
    "kind": "Inventory.Reserve",
    "payload": {
      "resourceRef": "fixture:steel",
      "qty": "2",
      "purpose": "fixture:order"
    }
  }
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-43-P04-01 | `seq: u64` | u64 exact integral value; max 18446744073709551615; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 18446744073709551616 → OVERFLOW/RANGE | Sequence checked against session window; retry uses cache. |
| SZ-43-P04-02 | `cmdId: Id` | ID ref (common contract) | MISSING_FIELD | reuse same ID with changed payload → ID_CONFLICT | — |
| SZ-43-P04-03 | `payload: Typed` | versioned typed schema | MISSING_FIELD | `raw_eval()` → BAD_TYPE; missing nested required field → MISSING_FIELD at nested path | — |

### SZ-43-P05: Net.Subscribe

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "viewId": "fixture:net_subscribe_viewid_existing",
  "lastRev": 1
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-43-P05-01 | `viewId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:net_subscribe_viewid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-43-P05-02 | `lastRev: u64?` | u64 exact integral value; max 18446744073709551615; domain constraints before commit | optional absent/null | `1.5` → BAD_TYPE; 18446744073709551616 → OVERFLOW/RANGE | Compare against consistent authoritative revision; older valid integer may still be STALE_REVISION. |

### SZ-43-P06: Net.Resume

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "token": "fixture:opaque_test_token",
  "lastAck": 1
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-43-P06-01 | `token: Opaque` | bounded opaque bytes/string; secured transport/auth verifier | MISSING_FIELD | `` → INVALID_PROOF; expired or wrong actor proof → AUTH_DENIED | Use synthetic verifier fixture—not a real credential; never echo token in log. |
| SZ-43-P06-02 | `lastAck: u64` | u64 exact integral value; max 18446744073709551615; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 18446744073709551616 → OVERFLOW/RANGE | Sequence checked against session window; retry uses cache. |


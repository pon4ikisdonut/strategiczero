# SZ-SPEC-44 — Dedicated server и администрирование

**Milestone:** P6 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Windows/Linux headless; IP/LAN, public/private, passwords hash, whitelist, admins, ban/mute, logs, speed policy, mods, autosave, service/container docs. No secrets committed.

## 2. Модель и абстрактные формулы

maxClients=measured budget capped config; ready=registry∧world∧transport healthy.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Config{bind,port,visibility,maxPlayers,saveDir,mods,auth,cheatPolicy,speedPolicy}`
- `Admin{id,capabilities,scope}`
- `Audit{id,actor,action,result,reason,tick}`
- `Health{ready,tickLag,memory,clients}`

## 4. Состояния и инварианты

Server starting→loading→ready→draining→stopped/failed; moderation active→expired/revoked.

Graceful shutdown stops new joins, drains accepted events, checks save and reports failures before exit.

## 5. Команды, проверки и UX

### SZ-44-C01 — `Server.ValidateConfig`

- Payload: `config:Typed`.
- Предусловия и переход: Порт, path, limits, references secrets.
- Граничное условие: Invalid→exit nonzero no mutation.
- UI / проверяемый сценарий: Dry run.

### SZ-44-C02 — `Server.Start`

- Payload: `configPath:Path; slotId:Id?`.
- Предусловия и переход: Load world/lock; open transport; readiness.
- Граничное условие: Port busy clean error, не перезаписывать save.
- UI / проверяемый сценарий: Health log.

### SZ-44-C03 — `Admin.Ban`

- Payload: `identityId:Id; expiry:Date?; reason:Text`.
- Предусловия и переход: Capability; revoke session+admission.
- Граничное условие: No tokens logged.
- UI / проверяемый сценарий: Ban list.

### SZ-44-C04 — `Admin.Mute`

- Payload: `actorId:Id; until:Tick`.
- Предусловия и переход: Moderation scope, expiry.
- Граничное условие: Не отнимает экономические права.
- UI / проверяемый сценарий: Moderation.

### SZ-44-C05 — `Server.Shutdown`

- Payload: `mode:Enum; reason:Text`.
- Предусловия и переход: Close admission, flush events, verified save.
- Граничное условие: Fail preserves last good.
- UI / проверяемый сценарий: Restart same durable rev.

## 6. Межсистемные связи

- [37 Консоль и читы](37_CONSOLE_CHEATS.md)
- [38 Моды, манифест и schema](38_MODS_CONTENT_SCHEMA.md)
- [42 Сохранения и реплеи](42_SAVE_REPLAY_MIGRATION.md)
- [43 Сеть и мультиплеер](43_NETWORK_MULTIPLAYER.md)
- [45 Steamworks и Spacewar 480 test only](45_STEAMWORKS_SPACEWAR.md)
- [46 Тесты, CI и производительность](46_TESTING_PERFORMANCE_CI.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: проверены тесты SZ-44-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. Операционная спецификация выделенного сервера

Proposed configuration: bind address, port, visibility public/private/LAN, region/scenario/startDate/seed, maxPlayers, saveDir, autosaveSimHours, backupCount, modLock, auth mode/password hash/allowlist, admin identities/capabilities, moderation, cheat policy, speed/vote policy, logging, rate and message limits. Actual secrets through restricted environment/config secret references, never Git. Local developer smoke bind loopback by default; LAN opt-in, public requires explicit secure auth/transport and deliberate firewall setup. No arbitrary filesystem or native script over admin API. Do not add guessed real account credentials.
| Config item | Validation | Failure |
|---|---|---|
| bind/port | syntactically valid, allowed profile | startup fail |
| maxPlayers | positive measured bound | invalid config |
| visibility | public/private/LAN | unsupported |
| auth | explicit mode, secret reference | public fail if weak/missing |
| scenario/date | calendar/content valid | no loaded world |
| save directory | approved root writable | fail without overwriting |
| mod lock | exact compatible files | mismatch report |
| autosave retention | bounded positive policy | reject unsafe value |
| cheat policy | role-scoped or disabled | unauthorized deny |
| speed policy | host/vote, cap | invalid controls denied |
Planned CLI commands validate-config (dry run), run, load selected slot, list sessions, save, graceful shutdown; game administrative actions through typed registry. Startup: validate config/license/content lock, load or create world, verify state, initialize transport, set readiness, publish allowed listing. Failure closes open resources, doesn't mutate previous save. Port busy clear error. Health outputs ready, build/version, content hash, scenario not secrets, tick lag, memory, clients, last save and error codes. Public browser doesn’t list private servers except invited/authorized discovery. Master server listing and Steam discovery are optional transport adapters, not mandatory.
Deployment docs when implemented: Linux systemd (least privilege, working dir, restart, persistent saves and mods), container (pinned base/binary/version and volume permissions, no SDK unless legitimate review), Windows service (service account, log and save paths, orderly shutdown). Firewall only intended game ports with secure network profile; recommend local test before public. Do not promise port values before transport decision. Upgrade plan stop admission, verified backup, compatibility and migrations, deploy new binary, verify readiness, rollback to old binary/save if unsupported. Preserve user content and no forced upgrades.
Admin/moderation: player session aliases, role grants, whitelist, bans with expiry/reason, mute/chat scope, audit actor action outcome, reconnect policy. Ban revokes connection and admission; mute only communication scope, not economics. Server rate limits abuse. GM console only explicit capability, taint on mutating cheat. Speed vote records eligible voters and deadline, no silent results with missing quorum. Admin dashboard tick/render? headless no render; actual simulation tick lag, queue depth, bandwidth, memory and current speed cap. Overload reduces speed rather than skipping events.
Persistence: periodic verified snapshots, event log, rotation retain last good, crash recovery contiguous journal. Shutdown: close new admissions, drain accepted transactions, stop scheduler at boundary, flush logs, write verified save, close transport, report exit status. Failure keeps last durable state and sanitized diagnostic. Tests invalid config no world mutation, port conflict, interrupted temp save, restart roundtrip, role/audit deny, banned rejoin, mute expiry, public hidden private sessions, content mismatch, overload cap, backup rotation, config secrets absent in logs/repo. Dedicated tests Linux/Windows actual artifacts, 2–16 initial clients.

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-44-G01 | Config bind localhost port already occupied. | Validate then Start. | Clean startup error, no altered save or lingering partial service. |
| SZ-44-G02 | Public configuration lacks secure auth/secret reference. | ValidateConfig. | Reject before listen, no world mutation. |
| SZ-44-G03 | Admin mutes actor for one period then expiry. | Advance; actor submits economy cmd and chat. | Economy permission unaffected, chat restored after expiry. |
| SZ-44-G04 | Graceful shutdown at durable checkpoint and restart. | Flush accepted events, verify save, load. | World rev and hash match checkpoint, no double event. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-44-P01: Server.ValidateConfig

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "config": {
    "bind": "127.0.0.1",
    "port": 27075,
    "visibility": "private",
    "maxPlayers": 2,
    "authMode": "local_test",
    "saveDir": "saves",
    "modLock": "mod.lock"
  }
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-44-P01-01 | `config: Typed` | versioned typed schema | MISSING_FIELD | `raw_eval()` → BAD_TYPE; missing nested required field → MISSING_FIELD at nested path | — |

### SZ-44-P02: Server.Start

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "configPath": "./config/server.toml",
  "slotId": "fixture:server_start_slotid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-44-P02-01 | `configPath: Path` | approved relative path under designated root; normalize safely | MISSING_FIELD | `../private` → PATH_ESCAPE; symlink escaping root → PATH_ESCAPE | No arbitrary external file read/write or execution; permission and root policy enforced. |
| SZ-44-P02-02 | `slotId: Id?` | ID ref (common contract) | optional absent/null | `fixture:server_start_slotid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-44-P03: Admin.Ban

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "identityId": "fixture:admin_ban_identityid_existing",
  "expiry": "2000-02-29",
  "reason": "fixture review reason"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-44-P03-01 | `identityId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:admin_ban_identityid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-44-P03-02 | `expiry: Date?` | ISO YYYY-MM-DD; valid Gregorian date; campaign range when relevant | optional absent/null | `2100-02-29` → INVALID_DATE; `2222-13-01` → INVALID_DATE | — |
| SZ-44-P03-03 | `reason: Text` | bounded UTF8 text | MISSING_FIELD | `17` → BAD_TYPE; invalid UTF8 / over length → TEXT_LIMIT | — |

### SZ-44-P04: Admin.Mute

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "actorId": "fixture:admin_mute_actorid_existing",
  "until": 100
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-44-P04-01 | `actorId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:admin_mute_actorid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-44-P04-02 | `until: Tick` | Tick exact integral value; max 9223372036854775807; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 9223372036854775808 → OVERFLOW/RANGE | Deadline/target/event time checked against simulation UTC and phase, not wall time. |

### SZ-44-P05: Server.Shutdown

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "mode": "graceful",
  "reason": "fixture review reason"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-44-P05-01 | `mode: Enum` | closed registry enum, case-sensitive; declared allowed values graceful, maintenance | MISSING_FIELD | `__unknown__` → UNKNOWN_ENUM; numeric ordinal not accepted | — |
| SZ-44-P05-02 | `reason: Text` | bounded UTF8 text | MISSING_FIELD | `17` → BAD_TYPE; invalid UTF8 / over length → TEXT_LIMIT | — |


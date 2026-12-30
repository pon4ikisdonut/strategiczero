# SZ-SPEC-44 — Dedicated server и администрирование

**Milestone:** P6 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Windows/Linux headless; IP/LAN, public/private, passwords hash, whitelist, admins, ban/mute, logs, speed policy, mods, autosave, service/container docs. No secrets committed.

## 2. Модель и абстрактные формулы

maxClients=measured budget capped config; ready=registry∧world∧transport healthy.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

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

Критерий готовности: все SZ-44-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

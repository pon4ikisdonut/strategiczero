# SZ-SPEC-45 — Steamworks и Spacewar 480 test only

**Milestone:** P6 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Steam опциональный transport/discovery/auth; Valve example AppID480 только legit dev/test с законным SDK, не release, пиратство, обход владения или сторонние лобби. Собственный AppID для shipping; offline/IP независимы.

## 2. Модель и абстрактные формулы

ready=SDKInit∧devProfileAllowed∧appIdPolicy∧transportReady; release=ownAssignedAppId∧no480Config.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `DevProfile{enabled,appId,buildFlavor,environment}`
- `Connection{id,peerIdentity,status}`
- `LobbyMeta{projectTag,protocol,lockHash,private}`
- `ReleasePolicy{ownAppId,allow480:false}`

## 4. Состояния и инварианты

Adapter disabled→initializing→ready/unavailable→closing; dev lobby private→active→closed.

AppID480 is only Valve example number and test profile; no public release, no entitlement bypass, no modified third-party games.

## 5. Команды, проверки и UX

### SZ-45-C01 — `Steam.Init`

- Payload: `profileId:Id; appId:u32`.
- Предусловия и переход: SDK законный; 480 только dev/test; documented init/callback pump.
- Граничное условие: Steam absent→fallback offline/IP.
- UI / проверяемый сценарий: Adapter health.

### SZ-45-C02 — `Steam.CreateLobby`

- Payload: `metadata:Typed; invitees:Set`.
- Предусловия и переход: Контролируемый приватный тест; projectTag/version/lock.
- Граничное условие: Не подключаться к чужим Spacewar lobbies.
- UI / проверяемый сценарий: Invite UI.

### SZ-45-C03 — `Steam.Connect`

- Payload: `lobbyId:Id; peer:Opaque`.
- Предусловия и переход: ISteamNetworkingSockets adapter обычного game protocol; auth отдельная.
- Граничное условие: Steam identity не admin permission.
- UI / проверяемый сценарий: Handshake.

### SZ-45-C04 — `Steam.CheckRelease`

- Payload: `manifest:Typed; appId:u32`.
- Предусловия и переход: Own assigned ID, no 480 or steam_appid.txt in release, review лицензии.
- Граничное условие: Dev success≠release proof.
- UI / проверяемый сценарий: CI gate; release с test config rejected.

## 6. Межсистемные связи

- [43 Сеть и мультиплеер](43_NETWORK_MULTIPLAYER.md)
- [44 Dedicated server и администрирование](44_DEDICATED_SERVERS_ADMIN.md)
- [46 Тесты, CI и производительность](46_TESTING_PERFORMANCE_CI.md)
- [47 Релиз и универсальная передача](47_RELEASE_ROADMAP_HANDOFF.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-45-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

## Official Valve SDK references

- [Spacewar SDK example and AppID 480](https://partner.steamgames.com/doc/sdk/api/example): Valve identifies 480 as its example AppID; it is not a release entitlement for STRATEGIC ZERO.
- [Steam Networking](https://partner.steamgames.com/doc/features/multiplayer/networking): use the documented modern networking interface behind our transport abstraction.
- [Steamworks API overview](https://partner.steamgames.com/doc/sdk/api): initialization, developer-only app ID configuration, and release responsibilities.

Manual test requirements: use authorized test accounts and a legally obtained SDK, verify private lobby creation and same-version invite/reconnect, test mismatched project/protocol/lock, disconnect Steam and verify independent IP/offline behavior, inspect release package for prohibited development-only configuration. Report exact SDK version and logs without secrets. This spec does not assert that any Steam test has actually been carried out.

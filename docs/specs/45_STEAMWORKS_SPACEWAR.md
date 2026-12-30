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

## 9. Легитимный Steamworks development-only тестовый план

Steam adapter is optional transport, matchmaking/discovery and identity integration. Spacewar is Valve's SDK example application, AppID 480. Use only authorized, controlled development/testing under applicable Steamworks terms and lawfully obtained SDK; no shipping STRATEGIC ZERO under 480, no ownership/entitlement bypass, piracy, modified third-party games, public release, or joining unrelated Spacewar lobbies. Release requires own assigned AppID, release entitlement/config review. Offline and direct-IP independent and must remain functional without Steam or SDK. Do not distribute sample assets as original game content.
Implementation boundary: build feature flag optional adapter, OS supported SDK, documented initialization and callback pump, application identity supplied by development profile, lobby metadata projectTag/protocolVersion/content hash/private scope, SteamNetworkingSockets-like transport adapter per official docs, normal authenticated game handshake/roles on top. Steam identity doesn't automatically grant gameplay capability or admin permissions. Adapter cannot override core auth/ledger; callbacks queue transport events, not direct world writes. Discovery filters unrelated projectTag before join; private controlled sessions only. Missing Steam or SDK gives adapter unavailable with detailed diagnostic; offline and IP still launch. Errors not workarounds to spoof license.
| Case | Development procedure | Expected |
|---|---|---|
| S01 | start independent build without Steam | offline/IP smoke works |
| S02 | initialize lawful SDK and controlled dev profile | adapter ready or documented error |
| S03 | own private project-tagged lobby, authorized tester invite | same version and mod lock |
| S04 | synthetic unrelated lobby metadata in fixture | reject before join |
| S05 | mismatch protocol/content versions | reject before snapshot |
| S06 | duplicate game intent in own test connection | same ack, no repeated stock/money |
| S07 | disconnect/reconnect adapter | proper role/resume rules |
| S08 | wrong or expired auth context | denied, no role grant |
| S09 | release build manifest contains test app ID/config | packaging gate fails |
| S10 | own assigned AppID + proper entitlement/license review | proceed only after release approval |
Valve official developer documentation describes local developer-only steam_appid.txt and states not to ship it with builds. Keep it outside committed release artifacts; no secrets, user credentials, app ownership hacks or unauthorized game files. Build flavors core-only, developer with optional SDK, release own ID. The CI release gate explicitly checks test app ID and prohibited developer config, SDK redistribution compliance and licensed assets. Passing 480 isolated test does not demonstrate release eligibility, official listing, player ownership, or successful shipping; distinguish dev/test from own-AppID verification.
Test report fields: SDK version and lawful source, build SHA, platform, test date, tester authorization/context (no private IDs in public logs), transport mode, project protocol, mod hash, expected/actual, sanitized diagnostics, unresolved blockers. Implement tests in own controlled lobby only. No Steamworks tests actually executed by this documentation work. Official links in section 8 are reference for implementation, review current API version at P6.

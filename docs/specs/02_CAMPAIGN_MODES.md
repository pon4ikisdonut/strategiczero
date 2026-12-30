# SZ-SPEC-02 — Режимы и мастер кампании

**Milestone:** P0/P1/P6 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Comprehensive, Command, Statecraft, Sandbox, Observer, FFA, team, shared-country; разные роли, но один симулятор. Делегирование экономики/сил не дает бонусных ресурсов.

## 2. Модель и абстрактные формулы

Eligible=dateValid∧contentMatch∧seatFree∧rulesCompatible.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `CampaignDraft{date,seed,country,mode,rules,lock}`
- `Seat{country,roles,controller,status}`
- `LobbyRules{visibility,teams,speedPolicy,maxPlayers}`

## 4. Состояния и инварианты

Draft: incomplete→validated→materialized; seat: open→reserved→occupied→disconnected→fallback/open.

Reserve timeout uses server admission time, not accelerated game clock; a disconnected role cannot keep authoring commands.

## 5. Команды, проверки и UX

### SZ-02-C01 — `Campaign.Create`

- Payload: `draft:CampaignDraft; expectedHash:Hash`.
- Предусловия и переход: Валидировать дату, страну, моды; получить исходный snapshot.
- Граничное условие: Ошибка покрытия явно отображена, не silently заменяется современной картой.
- UI / проверяемый сценарий: Мастер дата→правила→страна→проверка; одинаковый seed и lock дают один hash.

### SZ-02-C02 — `Lobby.ReserveSeat`

- Payload: `seatId:Id; roles:Set`.
- Предусловия и переход: Атомарная бронь с TTL; сервер подтверждает роль.
- Граничное условие: Два клиента на один слот — ровно один успех.
- UI / проверяемый сценарий: Список мест и статусы.

### SZ-02-C03 — `Campaign.ApplyMode`

- Payload: `mode:Enum; delegated:Set`.
- Предусловия и переход: Проверить правила сессии; переназначить контроллеров доменов.
- Граничное условие: Observer не изменяет мир; смена режима не отменяет контракты.
- UI / проверяемый сценарий: Выбор режима; бот и игрок используют одинаковый bus.

## 6. Межсистемные связи

- [01 Концепция и цикл игры](01_PRODUCT_VISION.md)
- [03 Календарь, время и scheduler](03_CALENDAR_SIMULATION_CLOCK.md)
- [07 Сценарии и будущее](07_SCENARIOS_FUTURE_GENERATION.md)
- [12 Кабинет и AI-министры](12_CABINET_DELEGATION.md)
- [43 Сеть и мультиплеер](43_NETWORK_MULTIPLAYER.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-02-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

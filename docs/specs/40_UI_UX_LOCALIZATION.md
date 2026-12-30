# SZ-SPEC-40 — UI и локализация

**Milestone:** P0/P8 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Оригинальный темный map-first центр: дата/пауза/бюджет/tension, ministries, map, inspector, event feed. Dockable/multi-monitor; поиск, фильтры, контраст, colorblind, remap, EN/UK/RU; ключевые действия через GUI.

## 2. Модель и абстрактные формулы

ViewModel=project(authorizedView,locale,filters); UI state separate from world hash.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Workspace{id,docks,viewport,theme,scale}`
- `Window{id,domain,actions,capabilities}`
- `Loc{key,locale,text,placeholders}`
- `Binding{action,chord,context}`

## 4. Состояния и инварианты

Intent idle→pending→ack/rejected; panels opened/docked/hidden; view ready/stale/refreshing.

Accessibility and localization can change rendering but not calculations, permissions or deterministic state.

## 5. Команды, проверки и UX

### SZ-40-C01 — `UI.OpenWindow`

- Payload: `windowId:Id; ref:Id?`.
- Предусловия и переход: Check visible domain, immutable view.
- Граничное условие: Недоступная вкладка не получает secret.
- UI / проверяемый сценарий: Меню.

### SZ-40-C02 — `UI.SubmitIntent`

- Payload: `actionId:Id; payload:Typed; revision:u64`.
- Предусловия и переход: Pending until server ACK.
- Граничное условие: Denied не отображается done.
- UI / проверяемый сценарий: Ошибки и retry.

### SZ-40-C03 — `UI.SaveLayout`

- Payload: `layout:Typed`.
- Предусловия и переход: Локальные docks/scale; clamp visible positions.
- Граничное условие: Отсоединение монитора не теряет окна.
- UI / проверяемый сценарий: Reset layout.

### SZ-40-C04 — `UI.SetLocale`

- Payload: `locale:Enum`.
- Предусловия и переход: Valid pack, placeholder check, fallback EN.
- Граничное условие: Не меняет UTC/IDs/hash.
- UI / проверяемый сценарий: Языковые настройки.

## 6. Межсистемные связи

- [05 GIS и карта Земли](05_EARTH_MAP_GIS.md)
- [11 Законы, указы и программы](11_LAWS_DECREES.md)
- [20 Фабрики, рецепты и очереди](20_FACTORIES_PRODUCTION.md)
- [21 Склады и физическая бухгалтерия](21_WAREHOUSES_INVENTORY.md)
- [24 Конструктор техники](24_EQUIPMENT_DESIGNER.md)
- [31 Конструктор договоров](31_TREATY_DESIGNER.md)
- [43 Сеть и мультиплеер](43_NETWORK_MULTIPLAYER.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-40-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

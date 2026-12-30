# SZ-SPEC-22 — Транспорт и логистика

**Milestone:** P2/P4 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Граф road/rail/sea/air, capacity/time/cost/access, гражданские и агрегированные поставки. Не реальные оперативные маршруты атак.

## 2. Модель и абстрактные формулы

available=capacity×condition−reserved; route cost=fees+delay+reliability penalty; flow≤min edge capacity.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Node{id,region,mode,warehouse}`
- `Edge{id,from,to,mode,capacity,condition,access}`
- `Shipment{id,lots,source,dest,route,status}`
- `CapacityReservation{id,edge,period,qty}`

## 4. Состояния и инварианты

Shipment: planned→reserved→dispatched→inTransit→waiting→arrived/returned/lost; edge reservation held→used/released.

A capacity reservation is for a time period, not all future time; reroute retains already traversed history.

## 5. Команды, проверки и UX

### SZ-22-C01 — `Logistics.Quote`

- Payload: `source:Id; dest:Id; qty:Qty`.
- Предусловия и переход: Вычислить допустимый гражданский/игровой маршрут, не резервировать.
- Граничное условие: Нет пути→unknown/delayed.
- UI / проверяемый сценарий: Варианты ETA и стоимость.

### SZ-22-C02 — `Logistics.ReserveRoute`

- Payload: `quoteId:Id; shipmentId:Id`.
- Предусловия и переход: Атомарная бронь всех будущих edge periods.
- Граничное условие: Последнее ребро занято→откат предыдущих.
- UI / проверяемый сценарий: Тест orphan reservations.

### SZ-22-C03 — `Logistics.Dispatch`

- Payload: `shipmentId:Id; reserveId:Id`.
- Предусловия и переход: Склад→transit, запланировать milestones.
- Граничное условие: Нет capacity назначения→wait/reject.
- UI / проверяемый сценарий: Карточка груза.

### SZ-22-C04 — `Logistics.Reroute`

- Payload: `shipmentId:Id; quoteId:Id`.
- Предусловия и переход: Заменить будущие брони после успеха новой.
- Граничное условие: Нет пути→waiting, не teleport.
- UI / проверяемый сценарий: Показать причину задержки.

### SZ-22-C05 — `Logistics.RecordLoss`

- Payload: `shipmentId:Id; qty:Qty; eventId:Id`.
- Предусловия и переход: Абстрактное событие loss, qty≤remaining.
- Граничное условие: Повтор event idempotent.
- UI / проверяемый сценарий: 10−2=8.

## 6. Межсистемные связи

- [05 GIS и карта Земли](05_EARTH_MAP_GIS.md)
- [17 Торговля, валюта и санкции](17_TRADE_FX_SANCTIONS.md)
- [18 Инфраструктура и стройка](18_INFRASTRUCTURE_CONSTRUCTION.md)
- [21 Склады и физическая бухгалтерия](21_WAREHOUSES_INVENTORY.md)
- [26 Формирования и снабжение](26_UNITS_ORGANIZATION.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-22-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

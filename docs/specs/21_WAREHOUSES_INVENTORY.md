# SZ-SPEC-21 — Склады и физическая бухгалтерия

**Milestone:** P2/P4 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Лоты по месту, владельцу, типу/версии, качеству, состоянию; free usable, reserved, damaged, transit, destroyed. Товар не находится в двух местах.

## 2. Модель и абстрактные формулы

onHand=free+reserved+damaged; global=opening+production+import−consumed−export−destroyed; transit отдельно от onHand.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Warehouse{id,location,owner,capacityByClass}`
- `Lot{id,resourceRef,qty,quality,owner,location,status}`
- `Reservation{id,lotIds,qty,purpose,expiry}`
- `Movement{id,tx,from,to,qty,cause}`

## 4. Состояния и инварианты

Lot: storedFree↔reserved→transit→storedFree; quality usable/damaged; destroyed terminal; reservation held→consumed/released.

Usable and reserved must be disjoint projections; quantity never negative, owner and physical location separate.

## 5. Команды, проверки и UX

### SZ-21-C01 — `Inventory.Receive`

- Payload: `warehouseId:Id; shipmentId:Id; qty:Qty`.
- Предусловия и переход: Прибытие и capacity; transit→stored.
- Граничное условие: Partial receipt сохраняет остаток.
- UI / проверяемый сценарий: Док; повтор shipment не дублирует.

### SZ-21-C02 — `Inventory.Reserve`

- Payload: `resourceRef:Id; qty:Qty; purpose:Id`.
- Предусловия и переход: Выбирать free usable by expiry then stable ID.
- Граничное условие: Damaged не usable; два reserve 7 при stock10 не оба.
- UI / проверяемый сценарий: Панель available/reserved.

### SZ-21-C03 — `Inventory.Consume`

- Payload: `reserveId:Id; qty:Qty; cause:Id`.
- Предусловия и переход: Достаточный остаток; movement атомарно.
- Граничное условие: Нет отрицательных stocks.
- UI / проверяемый сценарий: 10−4=6.

### SZ-21-C04 — `Inventory.Send`

- Payload: `reserveId:Id; destination:Id`.
- Предусловия и переход: Транзит и маршрут; сменить location/status.
- Граничное условие: Не считать в обоих складах.
- UI / проверяемый сценарий: 10 transit=0 stored+10 transit.

### SZ-21-C05 — `Inventory.Regrade`

- Payload: `lotId:Id; qty:Qty; quality:Enum`.
- Предусловия и переход: Разделить лот, изменить состояние по событию.
- Граничное условие: Ремонт не создает предметы; destroyed отдельный ledger.
- UI / проверяемый сценарий: 10→7 usable+3 damaged.

### SZ-21-C06 — `Inventory.Reconcile`

- Payload: `warehouseId:Id; period:Period`.
- Предусловия и переход: Сверить opening/receipts/issues/closing.
- Граничное условие: Mismatch не исправлять молча.
- UI / проверяемый сценарий: Ошибка 1 единица обнаружена.

## 6. Межсистемные связи

- [16 Рынки и ресурсы](16_RESOURCES_MARKETS.md)
- [20 Фабрики, рецепты и очереди](20_FACTORIES_PRODUCTION.md)
- [22 Транспорт и логистика](22_LOGISTICS_TRANSPORT.md)
- [25 Прототипы, закупки, модернизация](25_PROTOTYPES_PROCUREMENT.md)
- [26 Формирования и снабжение](26_UNITS_ORGANIZATION.md)
- [37 Консоль и читы](37_CONSOLE_CHEATS.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-21-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

## 8. Физический ledger, лоты и сверка запасов

Нормализованная схема: Warehouse{id,owner,regionId,capacityByClass,condition,allowedClasses}; Lot{id,resourceVersion,owner,locator,qty,quality,createdEvent,expiryTick}; Reservation{id,purpose,allocations[{lotId,qty}],remaining,expiry,state}; Movement{id,txId,fromLocator,toLocator,qty,resourceVersion,qualityBefore,qualityAfter,causeEvent}. Locator — tagged union warehouse/shipment/unit/WIP, ровно одно фактическое место. Не хранить три независимо изменяемых location refs. Reservation распределяется между партиями, каждая единица free или held, качество usable/damaged ортогонально location. Destroyed — историческая проводка, не доступная партия.
| Action | Free | Reserved | Transit | Damaged | Consumed |
|---|---:|---:|---:|---:|---:|
| opening 10 usable | 10 | 0 | 0 | 0 | 0 |
| reserve 6 | 4 | 6 | 0 | 0 | 0 |
| dispatch held4 | 4 | 2 | 4 | 0 | 0 |
| receive3 usable+1 damaged | 7 | 2 | 0 | 1 | 0 |
| consume held2 | 7 | 0 | 0 | 1 | 2 |
Итог 10 = active8 + consumed2. Таблица глобального reconciliation, на UI split by owner/location. Stockpile по стране не включает чужие товары в ее складах без ownership filter. OnHand: в location; transit: отдельный shipment; damaged не доступно обычным рецептам. Unit assignment переносит физический locator либо закрепляет in-use, не создает копию в stockpile. Зарезервированный лот может быть split to sublot с parent ID; quantity conservation and traceability. Merge разрешен только identical resource version, owner, quality class, compatible expiry/source policy.
Capacity сравнивает qty×spacePerUnit по storage class; тонны, штуки и объемы не складываются без формулы. Если временный overflow поддержан, отдельное waiting/overflow состояние с явным ограничением, не silent unlimited capacity. Storage condition/shelf life зависят от resource definition. Истечение годности создает spoilage/downgrade event с qty и cause. Детерминированный FIFO/FEFO: earliest expiry, creation tick, stable ID. Частичная бронь допустима только если вызывающий запрос явный partial flag; иначе rollback. Expiry release только unconsumed remaining. После dispatch cancel не переносит товар назад мгновенно: нужен маршрут/приемка.
Сверка: opening + receipts + output + cheatAdjustments − consumption − shipmentOut − disposal = closing per owner/resource version/location; отдельно transit subledger и global sum. Несовпадение даже 1 minor unit — ошибка, не подправлять ledger без audit. Movement immutable, correction compensating entry. Duplicate shipment receipt idempotent; split quality total conserved; damaged repair consumes inputs and only changes quality. В destructive sandbox patch audit и taint сохраняются.
GUI: складские таблицы free/held/damaged/transit и capacity; lot inspector provenance, expiry, holder, reservation/purpose и movement history; transfer modal amount+destination+route+ETA+cost+capacity; inventory audit tab с unmatched events; equipment stock filter exact variant and tech license. Tests: два reserve последних 6 из 10; одна невалидная партия в multi-reserve; partial receipt; storage full; repeat arrival; cancel after depart; split/merge; expiry while processing; unit assignment/dissolve; negative qty; save after every movement and verify conservation.

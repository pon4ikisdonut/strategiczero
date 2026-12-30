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

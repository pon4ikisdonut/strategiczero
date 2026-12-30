# SZ-SPEC-21 — Склады и физическая бухгалтерия

**Milestone:** P2/P4 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Лоты по месту, владельцу, типу/версии, качеству, состоянию; free usable, reserved, damaged, transit, destroyed. Товар не находится в двух местах.

## 2. Модель и абстрактные формулы

onHand=free+reserved+damaged; global=opening+production+import−consumed−export−destroyed; transit отдельно от onHand.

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

Критерий готовности: проверены тесты SZ-21-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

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

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-21-G01 | Opening10 usable, reserve6, dispatch4, receive3 usable/1 damaged, consume2. | Inventory events then reconcile. | Free7 damaged1 consumed2, total10, transit0. |
| SZ-21-G02 | Stock10, two commands reserve7 each, full only. | Run both same revision. | At most one held7; no partial orphan. |
| SZ-21-G03 | Old lot expiry earlier than new; both usable, qty5 each. | Reserve6 FIFO/FEFO. | Old5 and new1, deterministic list. |
| SZ-21-G04 | Receipt event S id already applied, repeated qty. | Inventory.Receive same payload then different qty same ID. | First cached result, mismatched payload denied; qty unchanged. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-21-P01: Inventory.Receive

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "warehouseId": "fixture:inventory_receive_warehouseid_existing",
  "shipmentId": "fixture:inventory_receive_shipmentid_existing",
  "qty": "10"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-21-P01-01 | `warehouseId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:inventory_receive_warehouseid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-21-P01-02 | `shipmentId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:inventory_receive_shipmentid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-21-P01-03 | `qty: Qty` | canonical Qty | MISSING_FIELD | `NaN` → BAD_NUMBER; `99999999999999999999999999999999` → OVERFLOW; negative → RANGE | — |

### SZ-21-P02: Inventory.Reserve

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "resourceRef": "fixture:inventory_reserve_resourceref_existing",
  "qty": "10",
  "purpose": "fixture:inventory_reserve_purpose_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-21-P02-01 | `resourceRef: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:inventory_reserve_resourceref_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-21-P02-02 | `qty: Qty` | canonical Qty | MISSING_FIELD | `NaN` → BAD_NUMBER; `99999999999999999999999999999999` → OVERFLOW; negative → RANGE | — |
| SZ-21-P02-03 | `purpose: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:inventory_reserve_purpose_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-21-P03: Inventory.Consume

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "reserveId": "fixture:inventory_consume_reserveid_existing",
  "qty": "10",
  "cause": "fixture:inventory_consume_cause_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-21-P03-01 | `reserveId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:inventory_consume_reserveid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-21-P03-02 | `qty: Qty` | canonical Qty | MISSING_FIELD | `NaN` → BAD_NUMBER; `99999999999999999999999999999999` → OVERFLOW; negative → RANGE | — |
| SZ-21-P03-03 | `cause: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:inventory_consume_cause_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-21-P04: Inventory.Send

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "reserveId": "fixture:inventory_send_reserveid_existing",
  "destination": "fixture:inventory_send_destination_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-21-P04-01 | `reserveId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:inventory_send_reserveid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-21-P04-02 | `destination: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:inventory_send_destination_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-21-P05: Inventory.Regrade

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "lotId": "fixture:inventory_regrade_lotid_existing",
  "qty": "10",
  "quality": "usable"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-21-P05-01 | `lotId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:inventory_regrade_lotid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-21-P05-02 | `qty: Qty` | canonical Qty | MISSING_FIELD | `NaN` → BAD_NUMBER; `99999999999999999999999999999999` → OVERFLOW; negative → RANGE | — |
| SZ-21-P05-03 | `quality: Enum` | closed registry enum, case-sensitive; declared allowed values usable, damaged | MISSING_FIELD | `__unknown__` → UNKNOWN_ENUM; numeric ordinal not accepted | — |

### SZ-21-P06: Inventory.Reconcile

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "warehouseId": "fixture:inventory_reconcile_warehouseid_existing",
  "period": {
    "start": "2000-02-01",
    "end": "2000-03-01"
  }
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-21-P06-01 | `warehouseId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:inventory_reconcile_warehouseid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-21-P06-02 | `period: Period` | typed nonempty interval [start,end), declared cadence | MISSING_FIELD | `{"start":"2000-03-01","end":"2000-02-01"}` → INVALID_INTERVAL | Close/query only appropriate past/current periods; no duplicate close and no unit mixing. |


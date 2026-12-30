# SZ-SPEC-25 — Прототипы, закупки, модернизация

**Milestone:** P4 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Candidate→prototype→abstract tests→certificate→license→line setup→batch→QC→stock. Импорт, joint production, refit, scrap.

## 2. Модель и абстрактные формулы

cost=purchase+support+training+refit; quality band seeded generic test; BOM consumed.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Prototype{id,blueprintRef,facility,testPlan,status}`
- `Certificate{id,variant,criteria,result,scope}`
- `Procurement{id,buyer,seller,variant,qty,contract}`
- `Refit{id,sourceLots,target,inputs,status}`

## 4. Состояния и инварианты

Prototype queued→building→tested→passed/failed; certification valid/suspended/expired; refit pending→processing→QC→complete.

Cancellation of partially consumed refit preserves WIP accounting; never regenerate old source equipment without a transaction.

## 5. Команды, проверки и UX

### SZ-25-C01 — `Prototype.Queue`

- Payload: `variant:VersionedId; facilityId:Id`.
- Предусловия и переход: Frozen design, средства, abstract BOM.
- Граничное условие: Прототип не автоматически серийный stock.
- UI / проверяемый сценарий: Очередь.

### SZ-25-C02 — `Prototype.Test`

- Payload: `prototypeId:Id; profileId:Id`.
- Предусловия и переход: Готов и безопасный профиль; игровая reliability/cost оценка.
- Граничное условие: Повтор seed/checkpoint тот же результат.
- UI / проверяемый сценарий: Отчет.

### SZ-25-C03 — `Prototype.Certify`

- Payload: `prototypeId:Id; resultId:Id`.
- Предусловия и переход: Порог и орган компетенции; допуск scope.
- Граничное условие: Fail не допускает серийную очередь.
- UI / проверяемый сценарий: Сертификат.

### SZ-25-C04 — `Procurement.Place`

- Payload: `contractId:Id; variant:Id; qty:Qty`.
- Предусловия и переход: Бюджет и лицензия; obligation.
- Граничное условие: Заказ≠наличие.
- UI / проверяемый сценарий: 20 заказано, 5 доставлено→5 stock.

### SZ-25-C05 — `Equipment.Refit`

- Payload: `lotId:Id; target:VersionedId; qty:Qty`.
- Предусловия и переход: Рецепт, reserve старой версии и материалов; consume→new.
- Граничное условие: QC damaged не дублирует исходную.
- UI / проверяемый сценарий: 10 v1→8 v2+2 damaged.

## 6. Межсистемные связи

- [20 Фабрики, рецепты и очереди](20_FACTORIES_PRODUCTION.md)
- [21 Склады и физическая бухгалтерия](21_WAREHOUSES_INVENTORY.md)
- [23 Наука и технологии](23_RESEARCH_TECHNOLOGY.md)
- [24 Конструктор техники](24_EQUIPMENT_DESIGNER.md)
- [26 Формирования и снабжение](26_UNITS_ORGANIZATION.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: проверены тесты SZ-25-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. Прототипы, сертификация, закупки и рефит

Prototype record exact blueprintRef, prototype lot/project, R&D facility, budget/material/labor reservations, work schedule, testProfile, testResult, certification gate, status. A prototype is experimental, not automatically certified production stock. It consumes abstract recipe inputs once. Tests use dimensionless game indices such as reliability, support cost class, compatibility, general quality; no real weapon design/testing procedures. Profile can specify min generic condition and price threshold. Seeded QC deterministic by prototype event. A failed result records dimensionless reason and changes draft candidate only via new revision. No real engineering advice.
| Gate | Conditions | Output |
|---|---|---|
| candidate freeze | required slots, refs, tech | exact blueprint hash |
| prototype queue | R&D facility, funds, BOM | experiment order |
| test | complete prototype and allowed profile | result bands |
| certificate | pass and competent authority | scope/version |
| manufacture license | valid certification and rights | permitted factory class |
| line setup | compatible capacity and inputs | production-ready line |
| batch QC | generic quality model | usable/damaged output |
| stock receipt | arrival and space | warehouse lot |
| refit | source variants and recipe | new version after WIP/QC |
Procurement order contract: buyer, seller, exact variant, targetQty, quality acceptance, unit price, currency, payment steps, license/use restrictions, delivery windows, warranty/support, outstanding, state. Buyer reserves money, seller reserves existing stock or manufacturing capacity depending on agreement. Placing order does not increase buyer inventory. Receipt event decreases outstanding and settles agreed payment; partial quality failure enters dispute/reject/damaged state. Joint manufacture requires effective rights and declared share of output; don't count one lot belonging to two parties.
Refit consumes original lot plus declared abstract materials/work and capacity. Version conversion recipe explicit from/to; requires compatible certified design and rights. WIP preserves source lot identity lineage. Example source10 v1, required inputs present, generic QC returns8 usable v2+2 damaged v2; original10 v1 removed from free inventory. Cancel before start releases source reservation; cancel after consumption follows salvage/damaged policy, never silently recreates old units. Scrap removes exact qty and condition, creates bounded salvage via recipe; cannot scrap assigned unit equipment without release. Retirement policy stops new purchase or production but existing equipment can be stored/used if allowed.
UI prototype queue and criteria, certification validity and blockers; procurement contract builder with unit/version and cost; delivery timeline, stock acceptance and unresolved warranty; refit compare version cost/availability, input list, old-lot lineage and expected downtime; scrap preview salvage. Tests prototype repeated finish, failed certification rejects mass order, license expiry after order, partial delivery, QC damaged, cancellation before/after WIP, refit quantity conservation, assigned lot scrap denied, old version load.

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-25-G01 | Candidate frozen, prototype QC reliability below game threshold. | Certify then enqueue serial production. | Certificate fail, production denied, prototype remains accounted. |
| SZ-25-G02 | Procurement20 items, only5 delivered. | AcceptDelivery and payment. | On hand +5, outstanding15, not +20. |
| SZ-25-G03 | Refit source10 v1, required inputs present, QC8 usable2 damaged. | Complete refit twice. | v1 free−10, v2 totals10 once; no old duplicate. |
| SZ-25-G04 | Lot assigned to unit, player requests scrap. | Equipment.Scrap. | Reject assignment conflict; no salvage created. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-25-P01: Prototype.Queue

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "variant": {
    "id": "fixture:prototype_queue_variant",
    "revision": 1
  },
  "facilityId": "fixture:prototype_queue_facilityid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-25-P01-01 | `variant: VersionedId` | ID + positive immutable revision; no latest-version alias | MISSING_FIELD | `{"id":"fixture:prototype_queue_variant","revision":999}` → UNKNOWN_VERSION; revision 0 → RANGE | Fixture includes v1/v2 with different content hashes; ensure exact v1 is resolved. |
| SZ-25-P01-02 | `facilityId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:prototype_queue_facilityid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-25-P02: Prototype.Test

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "prototypeId": "fixture:prototype_test_prototypeid_existing",
  "profileId": "fixture:prototype_test_profileid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-25-P02-01 | `prototypeId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:prototype_test_prototypeid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-25-P02-02 | `profileId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:prototype_test_profileid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-25-P03: Prototype.Certify

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "prototypeId": "fixture:prototype_certify_prototypeid_existing",
  "resultId": "fixture:prototype_certify_resultid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-25-P03-01 | `prototypeId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:prototype_certify_prototypeid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-25-P03-02 | `resultId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:prototype_certify_resultid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-25-P04: Procurement.Place

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "contractId": "fixture:procurement_place_contractid_existing",
  "variant": "fixture:procurement_place_variant_existing",
  "qty": "10"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-25-P04-01 | `contractId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:procurement_place_contractid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-25-P04-02 | `variant: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:procurement_place_variant_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-25-P04-03 | `qty: Qty` | canonical Qty | MISSING_FIELD | `NaN` → BAD_NUMBER; `99999999999999999999999999999999` → OVERFLOW; negative → RANGE | — |

### SZ-25-P05: Equipment.Refit

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "lotId": "fixture:equipment_refit_lotid_existing",
  "target": {
    "id": "fixture:equipment_refit_target",
    "revision": 1
  },
  "qty": "10"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-25-P05-01 | `lotId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:equipment_refit_lotid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-25-P05-02 | `target: VersionedId` | ID + positive immutable revision; no latest-version alias | MISSING_FIELD | `{"id":"fixture:equipment_refit_target","revision":999}` → UNKNOWN_VERSION; revision 0 → RANGE | Fixture includes v1/v2 with different content hashes; ensure exact v1 is resolved. |
| SZ-25-P05-03 | `qty: Qty` | canonical Qty | MISSING_FIELD | `NaN` → BAD_NUMBER; `99999999999999999999999999999999` → OVERFLOW; negative → RANGE | — |


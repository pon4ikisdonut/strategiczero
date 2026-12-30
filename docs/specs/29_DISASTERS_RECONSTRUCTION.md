# SZ-SPEC-29 — Катастрофы и восстановление

**Milestone:** P4/P7 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Агрегированные инфраструктурные/экономические/социальные нарушения, миграция и среда; не реальные модели поражения. Мир продолжает игру; восстановление требует ресурсов.

## 2. Модель и абстрактные формулы

Δrecover=min(fundedWork,materials,staff,access)×quality; need'=max(0,need+new−delivered).

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Disaster{id,region,kind,severityBand,status}`
- `Damage{id,asset,conditionDelta,source}`
- `AidRequest{id,region,resource,need,fulfilled}`
- `Recovery{id,damageRef,cost,progress}`

## 4. Состояния и инварианты

Disaster active→stabilized→recovery→closed; aid requested→offered→allocated→shipped→delivered; project phases tracked.

Reconstruction doesn't erase migration or debt; report residual unmet need and repair cost.

## 5. Команды, проверки и UX

### SZ-29-C01 — `Disaster.Record`

- Payload: `eventId:Id; regionId:Id; band:Id`.
- Предусловия и переход: Ограниченные эффекты и спрос помощи.
- Граничное условие: Событие единожды.
- UI / проверяемый сценарий: Карта.

### SZ-29-C02 — `Aid.Offer`

- Payload: `requestId:Id; donor:Id; qty:Qty`.
- Предусловия и переход: Reserve stock/permission; pending.
- Граничное условие: Обещание≠доставка.
- UI / проверяемый сценарий: Предложения помощи.

### SZ-29-C03 — `Aid.Deliver`

- Payload: `shipmentId:Id; requestId:Id; qty:Qty`.
- Предусловия и переход: Receipt confirmed, списать и уменьшить need.
- Граничное условие: Не засчитать дважды.
- UI / проверяемый сценарий: Поставки.

### SZ-29-C04 — `Recovery.Plan`

- Payload: `damageId:Id; template:Id`.
- Предусловия и переход: Резервы, зависимости и очередь ремонта.
- Граничное условие: Завод без энергосети может не работать.
- UI / проверяемый сценарий: План восстановления.

## 6. Межсистемные связи

- [08 Население и общество](08_POPULATION_SOCIETY.md)
- [18 Инфраструктура и стройка](18_INFRASTRUCTURE_CONSTRUCTION.md)
- [19 Энергетика и коммунальные сети](19_ENERGY_UTILITIES.md)
- [21 Склады и физическая бухгалтерия](21_WAREHOUSES_INVENTORY.md)
- [22 Транспорт и логистика](22_LOGISTICS_TRANSPORT.md)
- [28 Сдерживание и кризисы](28_STRATEGIC_DETERRENCE_CRISIS.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: проверены тесты SZ-29-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. Гуманитарная и восстановительная экономика

DisasterDefinition содержит fictional category, affected region class, severity band, allowed effect variables, duration/recovery rules, source if historical. Эффекты стилизованы: accessibility, infrastructure condition, service capacity, food/housing demand, aggregate displaced population, environmental index; не моделируют точные последствия реального оружия. При event create DamageRecord per asset/category, NeedRequest per resource/service, possible MigrationFlow, economic shortfall and recovery work. Versioned effects applied once. Affected asset remains existing ID even offline. No direct deletion of debts or population without separate canonical transition.
| Need | Unit | Consumer | Fulfillment |
|---|---|---|---|
| food/water | canonical resource qty | region aid pool | delivered usable stock |
| shelter | household/capacity units | displaced cohorts | completed sites/services |
| health services | service capacity | region demand | staffed and powered |
| power restoration | game work/capacity | grid node | repair phases |
| transport | throughput | logistics users | repaired edge |
| reconstruction | project work units | damaged assets | commissioning |
Aid offer creates prospective obligation or reservation only, not arrival. Donor has stock and authority; recipient accepts if rule requires; transport reserves capacity; shipment arrives; receipt consumes/delivers; fulfillment decreases need. Additional need may accrue each period. Example initial need100, new demand20, verified delivery35 → remaining85; duplicate delivery no double reduction. Overdelivery can enter reserve/redirect only according to policy. Funding transfer is separate monetary transaction, not delivered goods. Aid priority policy includes urgency and capacity, no real disaster prediction.
Recovery project dependencies: utility access may be needed before factory restart, infrastructure repaired before regular transport, housing before reducing temporary displacement. Work formula min(allocated labor, material, budget, access) and quality. If condition initial .3, funded phase restores .2, new .5, never >1. After project completion, outstanding aid debt, social consequences and changed population persist. Region must proceed with normal economy; no hard-coded restart. Regime succession after catastrophe follows legal/scenario matrix.
UI humanitarian map with unmet need bands and uncertainty, eligible donors, supplies/reservations/transit, aid acceptance, recovery dependencies in project graph, actual versus estimated costs, service availability over time. No graphic casualty detail. Tests duplicate disaster/aid event, invalid severity, insufficient stock, route unavailable, partial aid, storage full, repair blocked on grid, repeated commissioning, ongoing displacement, region succession and save/load reconstruction. Goal recovery uses sustained service indices, not forced end.

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-29-G01 | Need100, new demand20, verified delivery35. | Record needs and Deliver, repeat receipt. | Remaining85 once, consumed aid35. |
| SZ-29-G02 | Damage condition .3, repair restores .2, grid unavailable. | Plan recovery and advance dependent factory. | Asset condition .5; factory remains blocked grid. |
| SZ-29-G03 | Donor offers50 food, recipient no accepting storage capacity. | Reserve then attempt dispatch. | Prospective obligation/delayed, not delivered stock. |
| SZ-29-G04 | Disaster reduces infrastructure and creates displacement/debt. | Restore facility and close phase. | Condition recovered; debt/displacement still explicit, campaign continues. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-29-P01: Disaster.Record

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "eventId": "fixture:disaster_record_eventid_existing",
  "regionId": "fixture:disaster_record_regionid_existing",
  "band": "fixture:disaster_record_band_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-29-P01-01 | `eventId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:disaster_record_eventid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-29-P01-02 | `regionId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:disaster_record_regionid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-29-P01-03 | `band: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:disaster_record_band_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-29-P02: Aid.Offer

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "requestId": "fixture:aid_offer_requestid_existing",
  "donor": "fixture:aid_offer_donor_existing",
  "qty": "10"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-29-P02-01 | `requestId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:aid_offer_requestid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-29-P02-02 | `donor: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:aid_offer_donor_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-29-P02-03 | `qty: Qty` | canonical Qty | MISSING_FIELD | `NaN` → BAD_NUMBER; `99999999999999999999999999999999` → OVERFLOW; negative → RANGE | — |

### SZ-29-P03: Aid.Deliver

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "shipmentId": "fixture:aid_deliver_shipmentid_existing",
  "requestId": "fixture:aid_deliver_requestid_existing",
  "qty": "10"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-29-P03-01 | `shipmentId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:aid_deliver_shipmentid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-29-P03-02 | `requestId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:aid_deliver_requestid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-29-P03-03 | `qty: Qty` | canonical Qty | MISSING_FIELD | `NaN` → BAD_NUMBER; `99999999999999999999999999999999` → OVERFLOW; negative → RANGE | — |

### SZ-29-P04: Recovery.Plan

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "damageId": "fixture:recovery_plan_damageid_existing",
  "template": "fixture:recovery_plan_template_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-29-P04-01 | `damageId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:recovery_plan_damageid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-29-P04-02 | `template: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:recovery_plan_template_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |


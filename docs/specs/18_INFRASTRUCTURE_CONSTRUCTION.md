# SZ-SPEC-18 — Инфраструктура и стройка

**Milestone:** P2 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Участки, разрешения, бюджет, материалы, труд, сети; строительство → commissioning → эксплуатация → maintenance → retire.

## 2. Модель и абстрактные формулы

Δprogress=min(materialFrac,laborFrac,budgetFrac,capacityFrac)×work; capacityEffective=capacity×condition.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Site{id,region,landUse,access}`
- `Project{id,site,template,phase,required,reserved,progress}`
- `Asset{id,type,capacity,condition}`
- `Permit{id,scope,expiry}`

## 4. Состояния и инварианты

Project: proposed→permitted→funded→building→inspection→commissioned/failed; asset active→maintenance→retired.

Cancellation releases unused materials only; spent inputs are sunk costs with explicit salvage if supported.

## 5. Команды, проверки и UX

### SZ-18-C01 — `Construction.SelectSite`

- Payload: `regionId:Id; templateId:Id`.
- Предусловия и переход: Проверить land use, участок, доступ.
- Граничное условие: Участок не занят двумя.
- UI / проверяемый сценарий: Карта и смета.

### SZ-18-C02 — `Construction.Reserve`

- Payload: `projectId:Id; trancheId:Id`.
- Предусловия и переход: Бюджет/материалы/часы; резерв фазы.
- Граничное условие: Частичная бронь не запускает неделимую работу.
- UI / проверяемый сценарий: Смета; доступный stock уменьшается.

### SZ-18-C03 — `Construction.Advance`

- Payload: `projectId:Id; work:Qty`.
- Предусловия и переход: Списать входы, увеличить progress.
- Граничное условие: Outage снижает выполнение.
- UI / проверяемый сценарий: ETA; одинаковый event ID не удваивает.

### SZ-18-C04 — `Construction.Commission`

- Payload: `projectId:Id; inspectionId:Id`.
- Предусловия и переход: Все фазы и проверка; создать объект once.
- Граничное условие: Повтор возвращает существующий ID.
- UI / проверяемый сценарий: Один проект — один завод.

## 6. Межсистемные связи

- [05 GIS и карта Земли](05_EARTH_MAP_GIS.md)
- [14 Казна, налоги, долг](14_TREASURY_TAX_DEBT.md)
- [15 Труд, образование и кадры](15_LABOR_EDUCATION.md)
- [19 Энергетика и коммунальные сети](19_ENERGY_UTILITIES.md)
- [20 Фабрики, рецепты и очереди](20_FACTORIES_PRODUCTION.md)
- [22 Транспорт и логистика](22_LOGISTICS_TRANSPORT.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: проверены тесты SZ-18-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. Объекты, земельные участки, стройка и эксплуатация

Площадка Site хранит region/geometryRef, zoning/use, ownership/control, max footprint, access to road/rail/grid/water, environmental tag, occupancy by project/asset. Проект задает template version, required work by phase, materials BOM, qualified labor, cost appropriations, utility needs, permits, milestones, commissioning checklist. Fixed capital cannot be duplicated by editing same site. Historical buildings have source/provenance; projected builds fiction/sim-generated.
| Phase | Entry requirements | Outputs | Interruption |
|---|---|---|---|
| proposal | valid site/template | estimate, no reserve | discard draft |
| permit | jurisdiction, site rule | legal permit | expiry/review |
| funding | appropriation and cash limits | reserve tranche | release unspent |
| preparation | access/materials/labor | site ready | paused WIP |
| construction | phase inputs | progress, consumed resources | shortage |
| inspection | phases complete | pass/fail report | corrective work |
| commissioning | pass, utilities/staff | asset ID and operating capacity | awaiting prerequisites |
| operation | maintenance/staff | throughput | limited/offline |
| retirement | authorized plan | deactivated asset, salvage | reroute users |
Construction work = min(material, labor, funding, utility, site condition components), with progress bounded by required work. Example phase requires 100 work units, materials permit60, labor40, utility80, budget100 → advance≤40; consume per actual performed work. In staged payment model reserve does not count as consumption until milestone. Cancellation after 40 leaves sunk inputs and WIP condition; recovery/salvage declared explicit ratio. New project to reuse site waits until decommission or transfer processed.
Infrastructure contributes graph edge/nodal capacity and services. Bridge/rail/port/airport water/generic transport assets, grid nodes and warehouses have condition, nominal capacity, operating costs, maintenance due and owner/control. Effective capacity nominal×condition×availability. Degradation from usage and missed maintenance via bounded game rules; no real engineering design. Upgrade creates phased project with compatibility and downtime, not instant capacity. Removal checks dependent shipments and demands; reroute or waiting states, no teleport.
Construction planner UI: potential sites map, permit/land use compatibility, cost and material/labor forecast, existing utility/transport access, phase progress, reserve versus spent, conditions, ETA and blockers. In inspection report, explain pass/fail with measurable checklist. Asset inspector shows throughput, condition, maintenance cost, associated routes and services. Time warp advances every phase event in order.
Tests: same site double reservation, invalid permit, permit expiry mid-project, 0 steel, 0 qualified labor, outage, partial funding, canceled WIP, inspection failure, repeated commissioning idempotent, capacity zero after retirement and active shipment delayed, load mid-construction preserves consumed and reserve amounts.

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-18-G01 | Project requires100 work, materials60, labor40, funding100, utilities80. | Advance phase. | ≤40 work performed, consumed inputs exactly mapping, remainder60. |
| SZ-18-G02 | One free Site, two proposals same footprint. | Reserve both. | One succeeds; other blocked occupied, no duplicated structure. |
| SZ-18-G03 | Inspection passed, repeated Commission same event. | Apply twice, reload. | Exactly one asset ID and capacity. |
| SZ-18-G04 | Infrastructure retired with active shipment dependent route. | Retire and advance shipment. | Future route revalidated/delayed; cargo preserved, not teleported. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-18-P01: Construction.SelectSite

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "regionId": "fixture:construction_selectsite_regionid_existing",
  "templateId": "fixture:construction_selectsite_templateid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-18-P01-01 | `regionId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:construction_selectsite_regionid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-18-P01-02 | `templateId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:construction_selectsite_templateid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-18-P02: Construction.Reserve

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "projectId": "fixture:construction_reserve_projectid_existing",
  "trancheId": "fixture:construction_reserve_trancheid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-18-P02-01 | `projectId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:construction_reserve_projectid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-18-P02-02 | `trancheId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:construction_reserve_trancheid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-18-P03: Construction.Advance

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "projectId": "fixture:construction_advance_projectid_existing",
  "work": "10"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-18-P03-01 | `projectId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:construction_advance_projectid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-18-P03-02 | `work: Qty` | canonical Qty | MISSING_FIELD | `NaN` → BAD_NUMBER; `99999999999999999999999999999999` → OVERFLOW; negative → RANGE | — |

### SZ-18-P04: Construction.Commission

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "projectId": "fixture:construction_commission_projectid_existing",
  "inspectionId": "fixture:construction_commission_inspectionid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-18-P04-01 | `projectId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:construction_commission_projectid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-18-P04-02 | `inspectionId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:construction_commission_inspectionid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |


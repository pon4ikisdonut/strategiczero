# SZ-SPEC-19 — Энергетика и коммунальные сети

**Milestone:** P2 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Потоки MW/MWh, вода, отопление; ограниченная сеть и supply; потребление населения и заводов.

## 2. Модель и абстрактные формулы

delivered≤min(generation+netImports+discharge,networkMW×hours,demand); storage efficiency≤1.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `GridNode{id,region,capacity,availability}`
- `Generator{id,recipe,maxMW,condition}`
- `Demand{id,consumer,qty,priority}`
- `Buffer{id,capacity,stored,efficiency}`

## 4. Состояния и инварианты

Utility asset: available/limited/offline→repairing→available; allocation: requested→delivered/shortfall.

MWh flows cannot be stored without buffer; separate capacity reserve from actual draw.

## 5. Команды, проверки и UX

### SZ-19-C01 — `Power.Dispatch`

- Payload: `gridId:Id; period:Period`.
- Предусловия и переход: Топливо, мощности, приоритеты; распределить энергию.
- Граничное условие: Нулевое топливо не дает выпуск.
- UI / проверяемый сценарий: 100 supply/120 demand→≤100.

### SZ-19-C02 — `Utility.SetPriority`

- Payload: `consumerId:Id; level:Enum`.
- Предусловия и переход: Право политики и допустимый приоритет.
- Граничное условие: Не создает мощность.
- UI / проверяемый сценарий: Панель дефицита.

### SZ-19-C03 — `Power.Charge`

- Payload: `bufferId:Id; inputMWh:Qty`.
- Предусловия и переход: Surplus, свободная емкость; списать поток.
- Граничное условие: Efficiency 0.8:10→8.
- UI / проверяемый сценарий: График; без переполнения.

### SZ-19-C04 — `Utility.Maintain`

- Payload: `assetId:Id; orderId:Id`.
- Предусловия и переход: Детали, часы, доступ, ремонт.
- Граничное условие: Condition≤1.
- UI / проверяемый сценарий: График обслуживания.

## 6. Межсистемные связи

- [16 Рынки и ресурсы](16_RESOURCES_MARKETS.md)
- [18 Инфраструктура и стройка](18_INFRASTRUCTURE_CONSTRUCTION.md)
- [20 Фабрики, рецепты и очереди](20_FACTORIES_PRODUCTION.md)
- [29 Катастрофы и восстановление](29_DISASTERS_RECONSTRUCTION.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: проверены тесты SZ-19-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. Мощность, потоки, хранение энергии и услуги

MW expresses rate, MWh energy over interval; authoritative units stored separately. For a 10 MW source operating for 3 game hours at 80% condition, maximum24 MWh (before losses/inputs). Source generator has recipe consumes game fuel where needed, availability, maintenance, connected grid node, dispatch limit. Grid links have capacity/condition/access and loss ratio; no real engineering specifications, high-level economic model. Water/heat modeled similarly as service flows with distinct unit and network.
Grid balance per region/time: generation+imports+discharge = served loads+exports+charge+network losses+curtailment, within power/time and input constraints. Negative consumption invalid. Demand has consumer, priority, period, MWh, max tolerable partial service, budget/tariff policy. Allocation proposal essential services then contracted industrial orders then other consumers (tunable legal policy). Ties deterministic. Partial delivery changes factory work or societal access, not instant complete facility failure unless template says so.
| Grid state | Nominal available | Behavior |
|---|---|---|
| healthy | capacity×condition | dispatch up to demand |
| fuel shortage | recipe-constrained output | report fuel bottleneck |
| network unavailable | surviving edges | reroute or regional shortfall |
| maintenance | reduced availability | reserve work and time |
| surplus | extra generation | curtail or valid buffer charge |
| storage charged | stored qty | bounded discharge |
Storage record has capacityMWh, storedMWh, charge/discharge MW, efficiency, condition, mode per period, owner, connected node. Charging consumes input flow; stored += input×η. Discharging stored decreases and delivered reflects separate efficiency. Example charge10 at .8 stores8; cannot deliver10 later. Overcapacity reject/partial as explicit policy; no simultaneous charge/discharge arbitrage unless modeled per node/time with separate units. Energy not globally free inventory.
Production connects via allocation ID. A recipe needing2 MWh per batch and allocated5 permits two complete batches with leftover1, not three. Demand for households and services competes with industry according to approved priorities. Outage event affects availability, actual shortfall creates societal effects and recovery jobs; repeating event ID no second reduction. Grid asset repaired only via documented resource/work order.
UI grid map with separate MW/MWh labels, period dispatch summary, imports/exports, priority categories, fuel availability, outage timeline, storage graph, downstream blocked factories. Tests: zero fuel, negative request, junction limit, consumer priority tie, stored energy cap, charge/discharge efficiency, shortage when one edge down, fault restoration no duplicated energy, save/load mid-dispatch, hourly versus daily aggregation equal within fixed point policy.

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-19-G01 | Generator10 MW, period3h, condition.8, fuel sufficient. | Dispatch demand30 MWh. | Max24 delivered before losses; shortfall ≥6. |
| SZ-19-G02 | Buffer capacity10, stored0, charge10 at efficiency.8. | Charge then attempt discharge10. | Stored8; cannot discharge10; loss logged. |
| SZ-19-G03 | Supply100, eligible demand essential60/industry60, essential priority. | Dispatch. | 60 essential,40 industry under declared priority, total100. |
| SZ-19-G04 | Factory recipe requires2 MWh per batch, allocated5. | Production.ReserveBatch count3. | Only two full batches or explicit reject; one residual unit. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-19-P01: Power.Dispatch

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "gridId": "fixture:power_dispatch_gridid_existing",
  "period": {
    "start": "2000-02-01",
    "end": "2000-03-01"
  }
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-19-P01-01 | `gridId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:power_dispatch_gridid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-19-P01-02 | `period: Period` | typed nonempty interval [start,end), declared cadence | MISSING_FIELD | `{"start":"2000-03-01","end":"2000-02-01"}` → INVALID_INTERVAL | Close/query only appropriate past/current periods; no duplicate close and no unit mixing. |

### SZ-19-P02: Utility.SetPriority

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "consumerId": "fixture:utility_setpriority_consumerid_existing",
  "level": "essential"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-19-P02-01 | `consumerId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:utility_setpriority_consumerid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-19-P02-02 | `level: Enum` | closed registry enum, case-sensitive; declared allowed values essential, contracted, normal | MISSING_FIELD | `__unknown__` → UNKNOWN_ENUM; numeric ordinal not accepted | — |

### SZ-19-P03: Power.Charge

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "bufferId": "fixture:power_charge_bufferid_existing",
  "inputMWh": "10"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-19-P03-01 | `bufferId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:power_charge_bufferid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-19-P03-02 | `inputMWh: Qty` | canonical Qty | MISSING_FIELD | `NaN` → BAD_NUMBER; `99999999999999999999999999999999` → OVERFLOW; negative → RANGE | — |

### SZ-19-P04: Utility.Maintain

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "assetId": "fixture:utility_maintain_assetid_existing",
  "orderId": "fixture:utility_maintain_orderid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-19-P04-01 | `assetId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:utility_maintain_assetid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-19-P04-02 | `orderId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:utility_maintain_orderid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |


# SZ-SPEC-27 — Абстрактное игровое командование

**Milestone:** P4 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Relocate, patrol, exercise, escort, defend, resupply, relief; агрегированное разрешение конфликтов без реальных процедур применения и оптимизации оружия или целей.

## 2. Модель и абстрактные формулы

outcome=bounded fictional kernel(readiness,roleFit,terrainCategory,supply,seed), dimensionless only.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Order{id,unit,kind,region,status,start,end}`
- `Resolution{id,orderIds,seedKey,gameOutcome}`
- `Conflict{id,participants,status,context}`

## 4. Состояния и инварианты

Order pending→accepted→active/delayed→completed/cancelled; conflict open→ceasefire→resolved.

No actual strike coordinates, targeting procedures or weapon parameters in state schema; region is a game aggregate.

## 5. Команды, проверки и UX

### SZ-27-C01 — `Command.IssueOrder`

- Payload: `unitId:Id; kind:Enum; regionId:Id`.
- Предусловия и переход: Whitelist, компетенция, игровой доступ; pending order.
- Граничное условие: Неизвестный вид отклонить; нет координат целей.
- UI / проверяемый сценарий: Карточка региона.

### SZ-27-C02 — `Command.AdvanceOrder`

- Payload: `orderId:Id; period:Period`.
- Предусловия и переход: Due event, bounded progress и supply.
- Граничное условие: Shortage→delayed.
- UI / проверяемый сценарий: Причины задержки.

### SZ-27-C03 — `Conflict.Resolve`

- Payload: `conflictId:Id; epoch:Tick`.
- Предусловия и переход: Aggregate outcome по seeded game model.
- Граничное условие: Повтор seedKey не удваивает последствия.
- UI / проверяемый сценарий: Сводка без реальной тактики.

### SZ-27-C04 — `Conflict.Cease`

- Payload: `conflictId:Id; treatyId:Id`.
- Предусловия и переход: Действующий инструмент; запрет новых conflict orders.
- Граничное условие: Не меняет title без отдельной clause.
- UI / проверяемый сценарий: Кризисная панель.

## 6. Межсистемные связи

- [06 Государства и преемственность](06_COUNTRIES_BORDERS_SUCCESSION.md)
- [22 Транспорт и логистика](22_LOGISTICS_TRANSPORT.md)
- [26 Формирования и снабжение](26_UNITS_ORGANIZATION.md)
- [28 Сдерживание и кризисы](28_STRATEGIC_DETERRENCE_CRISIS.md)
- [29 Катастрофы и восстановление](29_DISASTERS_RECONSTRUCTION.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: проверены тесты SZ-27-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. Игровое командование и ограниченный интерфейс конфликтов

Все приказы агрегированы по игровым регионам, ролям и периодам. Никаких точек удара, реального планирования применения оружия, дальностей/траекторий, оперативной последовательности действий или инженерии. Разрешение конфликта — стилизованное ядро с ограниченными game outcomes, не имитация реальных атак. Даже sandbox не вводит реальные strike targets. Пользователь может задавать только game order types: relocate, patrol, exercise, escort, defend, resupply, relief, hold/cancel. Типы выбираются whitelist, mods не добавляют оперативные реальные процедуры.
| Order | Required state | Game effect | Completion |
|---|---|---|---|
| relocate | unit active, permitted region | abstract location transition | region arrival event |
| patrol | readiness/support | generic presence index | scheduled window |
| exercise | assigned training resources | bounded training change | consumed work |
| escort | allowed civilian shipment link | abstract reliability support | linked shipment status |
| defend | legal game role and region | abstract conflict posture | cancel/end event |
| resupply | warehouse lot and logistics | assigned game supply | receipt |
| relief | humanitarian need and supplies | aid delivery/help | eligible receipt |
OrderRecord: issuer/role, unitRef, kind, regionRef, intentionTick, expectedRevision, duration/game schedule, supply reservation, status, phase, outcomeEvent, reason. No arbitrary string accepted as operational action. Unit can have one primary order unless explicit concurrent support category policy. Cancellation releases future reserve while completed events stay. Order delayed due to supply or access, no progress without required resources. Completion cannot be retried for duplicate outcome. Conflict resolution applies bounded aggregate change events to game indices, legal status and resource ledger, no exact real casualties or real targeting optimization.
A synthetic example with two fictional factions and kernel scores 0..1: varying input supply from low to adequate may change generic readiness outcome, no mapping to real damage. Test determinism using seedKey (world seed, conflict ID, simulated period, kernel version), stable participant ordering. Results expressed as abstract status bands and economic/humanitarian consequences, not actual attack steps. If ceasefire treaty effective, reject new conflicting orders and transition existing by explicit policy; no border title change unless separate effective clause. No forced war after historic war event in alternate campaign.
UI gives high-level order list, unit generic status, region legal access, estimated resource demand, constraint reasons, abstract results and links to crisis/reconstruction; no targeting view. Access fog applies before projecting opposing aggregate indicators. Tests invalid enum, wrong owner, secret data query, order while disbanded, supply shortage, race cancel/completion, same conflict resolve twice, ceasefire activation boundary, humanitarian relief receipt, replay aggregate outcomes.

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-27-G01 | Unit active, invalid non-whitelisted order type. | IssueOrder. | Denied no game state mutation, no targeting data accepted. |
| SZ-27-G02 | Valid generic relocation order, supply allocation insufficient. | AdvanceOrder. | Delayed status and blocker, no free progress. |
| SZ-27-G03 | Fictional kernel event ID K same seed/participants. | Resolve twice, replay. | Single bounded game outcome, no repeated resource/effect. |
| SZ-27-G04 | Ceasefire treaty effective tick T, active abstract conflict pending. | Advance T, issue new conflict order. | Forbidden new order; legal border status separate. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-27-P01: Command.IssueOrder

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "unitId": "fixture:command_issueorder_unitid_existing",
  "kind": "relocate",
  "regionId": "fixture:command_issueorder_regionid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-27-P01-01 | `unitId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:command_issueorder_unitid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-27-P01-02 | `kind: Enum` | closed registry enum, case-sensitive; declared allowed values relocate, patrol, exercise, escort, defend, resupply, relief | MISSING_FIELD | `__unknown__` → UNKNOWN_ENUM; numeric ordinal not accepted | — |
| SZ-27-P01-03 | `regionId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:command_issueorder_regionid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-27-P02: Command.AdvanceOrder

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "orderId": "fixture:command_advanceorder_orderid_existing",
  "period": {
    "start": "2000-02-01",
    "end": "2000-03-01"
  }
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-27-P02-01 | `orderId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:command_advanceorder_orderid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-27-P02-02 | `period: Period` | typed nonempty interval [start,end), declared cadence | MISSING_FIELD | `{"start":"2000-03-01","end":"2000-02-01"}` → INVALID_INTERVAL | Close/query only appropriate past/current periods; no duplicate close and no unit mixing. |

### SZ-27-P03: Conflict.Resolve

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "conflictId": "fixture:conflict_resolve_conflictid_existing",
  "epoch": 100
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-27-P03-01 | `conflictId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:conflict_resolve_conflictid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-27-P03-02 | `epoch: Tick` | Tick exact integral value; max 9223372036854775807; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 9223372036854775808 → OVERFLOW/RANGE | Deadline/target/event time checked against simulation UTC and phase, not wall time. |

### SZ-27-P04: Conflict.Cease

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "conflictId": "fixture:conflict_cease_conflictid_existing",
  "treatyId": "fixture:conflict_cease_treatyid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-27-P04-01 | `conflictId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:conflict_cease_conflictid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-27-P04-02 | `treatyId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:conflict_cease_treatyid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |


# SZ-SPEC-26 — Формирования и снабжение

**Milestone:** P4 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Министерство→род→формирование→unit. Персонал, training, morale, condition, assigned equipment и supply; абстрактные индексы.

## 2. Модель и абстрактные формулы

readiness=min(staffFill,equipFill,supply)×training×condition, 0..1.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Formation{id,parent,branch,owner}`
- `Unit{id,formation,region,personnel,assignments,readiness,order}`
- `Template{id,roles,requiredStock,staff}`
- `Assignment{id,unit,lot,qty}`

## 4. Состояния и инварианты

Unit forming→active→training/servicing→reserve/disbanded; assignment held→released/damaged.

Personnel training and materiel are separate constraints; disbanded unit archived, ID not reused.

## 5. Команды, проверки и UX

### SZ-26-C01 — `Unit.DefineTemplate`

- Payload: `templateId:Id; roles:Map; staff:u32`.
- Предусловия и переход: Валидные generic классы, version.
- Граничное условие: Изменение не затрагивает прежние units.
- UI / проверяемый сценарий: Редактор структуры.

### SZ-26-C02 — `Unit.Assemble`

- Payload: `templateRef:Id; region:Id; count:u32`.
- Предусловия и переход: Люди и лоты доступны; assignments atomic.
- Граничное условие: Один лот не назначен двум units.
- UI / проверяемый сценарий: Мастер комплектации.

### SZ-26-C03 — `Unit.Reassign`

- Payload: `unitId:Id; parentId:Id`.
- Предусловия и переход: Право и дерево без cycles.
- Граничное условие: Нельзя родитель-потомок.
- UI / проверяемый сценарий: OOB.

### SZ-26-C04 — `Unit.Train`

- Payload: `unitId:Id; hours:Qty`.
- Предусловия и переход: Часы, расходники, supply; bounded training.
- Граничное условие: Нет supply→pause.
- UI / проверяемый сценарий: Readiness.

### SZ-26-C05 — `Unit.Dissolve`

- Payload: `unitId:Id; disposition:Id`.
- Предусловия и переход: Вернуть доступные люди/запасы, учесть damaged.
- Граничное условие: Повтор не возвращает еще.
- UI / проверяемый сценарий: Подтверждение.

## 6. Межсистемные связи

- [15 Труд, образование и кадры](15_LABOR_EDUCATION.md)
- [21 Склады и физическая бухгалтерия](21_WAREHOUSES_INVENTORY.md)
- [22 Транспорт и логистика](22_LOGISTICS_TRANSPORT.md)
- [24 Конструктор техники](24_EQUIPMENT_DESIGNER.md)
- [27 Абстрактное игровое командование](27_ABSTRACT_MILITARY_COMMAND.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: проверены тесты SZ-26-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. Военная организационная структура — игровые абстракции

Data objects: DefenseInstitution (legal mandate/owner), Branch (category), Formation (parent, role, region), UnitTemplate (version, abstract role slots, personnel requirements, equipment classes, generic upkeep), Unit (templateRef, parent, region, personnel, assignments, training, morale, supply, condition, status), Assignment (lotRef, qty, quality, locator), ServiceOrder. Hierarchy group tree cannot cycle; child owner/branch compatibility checked; disband archives persistent ID. Geography at region level; no real operational layouts or targeting.
Assembly path: select template → determine personnel and equipment requirements → choose storage and region → validate legal/command authority → reserve both personnel and lots → create forming unit → consume/assign at readiness checkpoint → active. Build equipment through production, not spawn default. If template requires100 staff and10 items but only80+10 available, either incomplete formation explicitly allowed with fill .8 or full assembly rejects; no magic 20 staff. Template edits create version, not replace all active structures. Training uses allocated hours and generic supply; no real combat training instructions. Maintenance uses spare parts and work; damaged assignment lowers equipmentFill.
| Metric | Range/meaning | Inputs |
|---|---|---|
| staffFill | 0..1 | assigned / required |
| equipmentFill | 0..1 | usable assigned / required |
| supplyIndex | 0..1 | delivered game supply vs demand |
| training | 0..1 | accumulated generic exercise work |
| morale | 0..1 | abstract conditions/policy |
| condition | 0..1 | service record |
| readiness | bounded aggregate | min fill×training×condition |
Example staff .8, equip .9, supply .7, training .75, condition .9 → min=.7, readiness .4725 before rounding. This is a game score, not actual readiness assessment. Do not add real unit locations/weapon details without source and safe abstraction. Logistics requirement per period based on template generic supply categories (civilian goods, spare parts, fuel game unit), route graph warehouse capacity. Assignments held physically in unit locator, not freely marketable. Reassign parent checks same owner, no cycle, role authority; moving unit generic region progress uses abstract order, no real path optimization.
Dissolve disposition releases staff to eligible cohort and equipment to valid storage, damaged/retired separately; active order canceled according to policy, WIP service tracked. Count before/after personnel and items conservation. Unit removal cheat still logs explicit disposal. UI OOB tree filters branch/formation, readiness breakdown, required/assigned stock, service queue, legal order availability, supply bottleneck. Tests missing personnel, double assign, wrong owner, hierarchy cycle, partial assembly, training no supply, maintenance bound, disband repeated, storage full on return, save while forming.

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-26-G01 | Template needs100 staff/10 equipment, availability80/10 full-only. | Unit.Assemble. | Rejected; no personnel or equipment consumed. |
| SZ-26-G02 | Readiness staff.8/equip.9/supply.7/train.75/condition.9. | Compute view. | .4725 before defined rounding; all inputs bounded. |
| SZ-26-G03 | Formation A parent B, B child of A proposed. | Reassign creating cycle. | Denied with cycle reason, original tree intact. |
| SZ-26-G04 | Unit holds10 equipment (2 damaged), personnel100. | Dissolve then repeat. | Return appropriate stock/personnel once; damaged separate. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-26-P01: Unit.DefineTemplate

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "templateId": "fixture:unit_definetemplate_templateid_new",
  "roles": {
    "logistics": 1
  },
  "staff": 1
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-26-P01-01 | `templateId: Id` | ID ref (common contract) | MISSING_FIELD | reuse same ID with changed payload → ID_CONFLICT | — |
| SZ-26-P01-02 | `roles: Map` | bounded string-keyed object with action-specific typed values | MISSING_FIELD | `[]` → BAD_TYPE; `{"unknown":null}` → UNKNOWN_FIELD or BAD_VALUE | — |
| SZ-26-P01-03 | `staff: u32` | u32 exact integral value; max 4294967295; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 4294967296 → OVERFLOW/RANGE | — |

### SZ-26-P02: Unit.Assemble

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "templateRef": "fixture:unit_assemble_templateref_existing",
  "region": "fixture:unit_assemble_region_existing",
  "count": 1
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-26-P02-01 | `templateRef: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:unit_assemble_templateref_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-26-P02-02 | `region: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:unit_assemble_region_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-26-P02-03 | `count: u32` | u32 exact integral value; max 4294967295; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 4294967296 → OVERFLOW/RANGE | — |

### SZ-26-P03: Unit.Reassign

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "unitId": "fixture:unit_reassign_unitid_existing",
  "parentId": "fixture:unit_reassign_parentid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-26-P03-01 | `unitId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:unit_reassign_unitid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-26-P03-02 | `parentId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:unit_reassign_parentid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-26-P04: Unit.Train

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "unitId": "fixture:unit_train_unitid_existing",
  "hours": "10"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-26-P04-01 | `unitId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:unit_train_unitid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-26-P04-02 | `hours: Qty` | canonical Qty | MISSING_FIELD | `NaN` → BAD_NUMBER; `99999999999999999999999999999999` → OVERFLOW; negative → RANGE | — |

### SZ-26-P05: Unit.Dissolve

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "unitId": "fixture:unit_dissolve_unitid_existing",
  "disposition": "fixture:unit_dissolve_disposition_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-26-P05-01 | `unitId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:unit_dissolve_unitid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-26-P05-02 | `disposition: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:unit_dissolve_disposition_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |


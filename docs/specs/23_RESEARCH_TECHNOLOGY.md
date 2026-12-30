# SZ-SPEC-23 — Наука и технологии

**Milestone:** P3/P4/P7 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

DAG с prerequisites, лабораториями, инженерами, tech license, индустриальной готовностью; вычисления, медицина, энергетика, материалы, агро, космос и абстрактная доктрина. Год не unlock.

## 2. Модель и абстрактные формулы

progress=min(remaining,hours×quality×readiness); prerequisites all unlocked.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Tech{id,era,field,prereqs,cost,unlocks,fiction}`
- `Research{id,tech,lab,hours,progress,status}`
- `Lab{id,location,fields,capacity}`
- `License{id,grantor,grantee,scope,expiry}`

## 4. Состояния и инварианты

Tech locked→available→researching→unlocked; project active/paused/completed/cancelled; license active/expired/revoked.

Research completion doesn't grant manufacturing line, inventory, personnel or legal export rights.

## 5. Команды, проверки и UX

### SZ-23-C01 — `Research.ValidateGraph`

- Payload: `packHash:Hash`.
- Предусловия и переход: Стабильная topo sort; циклы и refs.
- Граничное условие: A→B→A reject.
- UI / проверяемый сценарий: Визуализация дерева.

### SZ-23-C02 — `Research.Start`

- Payload: `techId:Id; labId:Id`.
- Предусловия и переход: Prereqs, часы, бюджет и lab capacity.
- Граничное условие: Будущая дата не unlock все.
- UI / проверяемый сценарий: Очередь.

### SZ-23-C03 — `Research.Advance`

- Payload: `projectId:Id; period:Period; hours:Qty`.
- Предусловия и переход: Списание часов/средств; progress.
- Граничное условие: Завершенный проект не накапливает очки.
- UI / проверяемый сценарий: Факторы прогресса.

### SZ-23-C04 — `Research.Complete`

- Payload: `projectId:Id; eventId:Id`.
- Предусловия и переход: Порог; unlock technology, не equipment.
- Граничное условие: Повтор не создает outputs.
- UI / проверяемый сценарий: Уведомление.

### SZ-23-C05 — `Research.GrantLicense`

- Payload: `grantee:Id; scope:Id; treatyId:Id`.
- Предусловия и переход: Действующий контракт; ограниченное право.
- Граничное условие: Expiry не удаляет старые лоты.
- UI / проверяемый сценарий: Панель лицензий.

## 6. Межсистемные связи

- [07 Сценарии и будущее](07_SCENARIOS_FUTURE_GENERATION.md)
- [14 Казна, налоги, долг](14_TREASURY_TAX_DEBT.md)
- [15 Труд, образование и кадры](15_LABOR_EDUCATION.md)
- [20 Фабрики, рецепты и очереди](20_FACTORIES_PRODUCTION.md)
- [24 Конструктор техники](24_EQUIPMENT_DESIGNER.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: проверены тесты SZ-23-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. Технологическая и научная модель — дерево, лицензии, исследования

TechDef fields: id, exact version, discipline, eraTag, prerequisites (all/any declared), researchCost work units, required skill/lab tags, industrialReadiness predicate, unlocks (recipe/component/policy class), confidence/source, fictional flag, license rules. DAG validation before content activation; missing node, self-cycle, multi-node cycle, incompatible version, ambiguous unlock type all fail. Historical technology availability marked per country and date; year alone never unlocks. Future nodes 2027+ fictional. Scientific branches computing, electronics, manufacturing, energy, aerospace/general space, materials, chemistry, medicine, infrastructure, agriculture, automation and abstract game doctrine, without real weapon design.
| Category | Example fictional topic | Gameplay consequence |
|---|---|---|
| computation | basic automation | recipe efficiency class |
| electronics | modular control package | designer slot tag |
| energy | utility reliability | generic condition modifier |
| materials | industrial quality control | QC band |
| medicine | public service capacity | social services |
| infrastructure | network coordination | transport throughput |
| agriculture | process modernization | food recipe |
| space | civilian observation | coarse knowledge coverage |
ResearchProject captures techRef, country, lab, allocated staff/hours, funds/consumed costs, progress, target, prerequisite revision, status, priority, blockers. Lab capacity finite across concurrent projects; engineers also demanded by industry. Progress accumulates only actual validated resources, with quality and readiness coefficients. Example tech cost100 work, assigned40 hours at .75 quality and .8 readiness →24 work; not 40 automatically. Remainder76, later allocation changes ETA. Paused project retains progress; cancel releases future reserves but sunk science effort remains archive. Duplicate unlock event no second bonus or equipment. If prereq removed via mod migration, project explicit review or cancel. Unlock grants availability for further actions, not a factory line, inventory, certification or patent.
License distinguishes know-how access, domestic manufacture, export, joint research and use; each has grantor/grantee, scope/version, duration, restrictions, source instrument, cancellation/expiry. License expiry stops new orders according to terms; finished inventory remains physically available. Joint R&D allocates contributions by participant and records share of unlock rights; pooling research hours not duplicate graduation. Technology transfer via treaty requires effective clause and legal authorization. No arbitrary research instant except named cheat policy with taint.
UI DAG includes locked/available/in progress/unlocked/obsolete, missing prereq edges, filters discipline/era, estimated cost/time with source, lab assignment, global budget, progress history, licenses. Tech compare previews gameplay consequences and linked template IDs; no real engineering instructions. Test cycle and missing prereq, wrong skill, zero lab capacity, budget shortage, identical tech names diff IDs, same-year different access, partial research, cancel, repeat completion, license expiry, mod migration, save mid-project and restore exact work/seed.

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-23-G01 | Tech A requires B, B requires A. | ValidateGraph. | Cycle report path A→B→A; content not active. |
| SZ-23-G02 | Cost100, assigned40h, quality.75 readiness.8. | Advance research. | 24 progress, remaining76, cost ledger exact. |
| SZ-23-G03 | Year2222, new country does not own prerequisite. | Start locked tech. | Denied despite date, fictional marker retained. |
| SZ-23-G04 | Manufacturing license expires after finished stock and one planned order. | Advance expiry, attempt new production. | Old stock retained; new order blocked by policy. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-23-P01: Research.ValidateGraph

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "packHash": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-23-P01-01 | `packHash: Hash` | digest (hex proposal) | MISSING_FIELD | `xyz` → MALFORMED_HASH; valid different digest → HASH_MISMATCH | — |

### SZ-23-P02: Research.Start

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "techId": "fixture:research_start_techid_existing",
  "labId": "fixture:research_start_labid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-23-P02-01 | `techId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:research_start_techid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-23-P02-02 | `labId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:research_start_labid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-23-P03: Research.Advance

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "projectId": "fixture:research_advance_projectid_existing",
  "period": {
    "start": "2000-02-01",
    "end": "2000-03-01"
  },
  "hours": "10"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-23-P03-01 | `projectId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:research_advance_projectid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-23-P03-02 | `period: Period` | typed nonempty interval [start,end), declared cadence | MISSING_FIELD | `{"start":"2000-03-01","end":"2000-02-01"}` → INVALID_INTERVAL | Close/query only appropriate past/current periods; no duplicate close and no unit mixing. |
| SZ-23-P03-03 | `hours: Qty` | canonical Qty | MISSING_FIELD | `NaN` → BAD_NUMBER; `99999999999999999999999999999999` → OVERFLOW; negative → RANGE | — |

### SZ-23-P04: Research.Complete

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "projectId": "fixture:research_complete_projectid_existing",
  "eventId": "fixture:research_complete_eventid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-23-P04-01 | `projectId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:research_complete_projectid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-23-P04-02 | `eventId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:research_complete_eventid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-23-P05: Research.GrantLicense

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "grantee": "fixture:research_grantlicense_grantee_existing",
  "scope": "fixture:research_grantlicense_scope_existing",
  "treatyId": "fixture:research_grantlicense_treatyid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-23-P05-01 | `grantee: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:research_grantlicense_grantee_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-23-P05-02 | `scope: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:research_grantlicense_scope_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-23-P05-03 | `treatyId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:research_grantlicense_treatyid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |


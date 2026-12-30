# SZ-SPEC-24 — Конструктор техники

**Milestone:** P4 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Оригинальные классы land, aircraft, surface, submarine, logistics, satellite, surveillance, deterrence. Слоты — исключительно игровые категории: frame, propulsion tag, sensor, electronics, support, abstract payload. Нет реальной оружейной инженерии.

## 2. Модель и абстрактные формулы

cost=ΣcomponentCost+integration; reliability=clamp(weightedQuality−complexityPenalty,0,1); game role score bounded.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Blueprint{id,owner,class,role,revision,status,components,bom,hours,abstractStats}`
- `Component{id,slot,compatTags,cost,techReq,gameModifiers}`
- `Revision{id,hash,parent}`
- `Constraint{id,predicate,error}`

## 4. Состояния и инварианты

Blueprint draft→invalid/valid→frozenCandidate→certified/deprecated; lineage immutable.

Changes to certified versions always create new refs; existing stock references exact old version even when UI defaults to newest.

## 5. Команды, проверки и UX

### SZ-24-C01 — `Design.Create`

- Payload: `classId:Id; roleId:Id; name:Text`.
- Предусловия и переход: Создать editable revision и required slots.
- Граничное условие: Имена не ID.
- UI / проверяемый сценарий: Мастер класса.

### SZ-24-C02 — `Design.SetComponent`

- Payload: `draftId:Id; slotId:Id; componentId:Id?`.
- Предусловия и переход: Совместимость, tech и license; обновить draft.
- Граничное условие: Пустой required slot invalid; несовместимое отвергнуть.
- UI / проверяемый сценарий: Сетка слотов.

### SZ-24-C03 — `Design.Evaluate`

- Payload: `draftId:Id; revision:u32`.
- Предусловия и переход: Превью BOM, labor, cost, generic reliability/support.
- Граничное условие: Не выдавать реальные характеристики поражения.
- UI / проверяемый сценарий: Сравнение стоимости; дорогой компонент не бесплатен.

### SZ-24-C04 — `Design.Freeze`

- Payload: `draftId:Id; expectedRevision:u32`.
- Предусловия и переход: Все required refs valid; immutable candidate hash.
- Граничное условие: После freeze edit только fork.
- UI / проверяемый сценарий: Производство v1 сохраняет BOM v1.

### SZ-24-C05 — `Design.Fork`

- Payload: `source:VersionedId; label:Text`.
- Предусловия и переход: Создать новый draft с lineage.
- Граничное условие: Не обновляет старые units автоматически.
- UI / проверяемый сценарий: Дерево версий.

## 6. Межсистемные связи

- [23 Наука и технологии](23_RESEARCH_TECHNOLOGY.md)
- [20 Фабрики, рецепты и очереди](20_FACTORIES_PRODUCTION.md)
- [25 Прототипы, закупки, модернизация](25_PROTOTYPES_PROCUREMENT.md)
- [26 Формирования и снабжение](26_UNITS_ORGANIZATION.md)
- [38 Моды, манифест и schema](38_MODS_CONTENT_SCHEMA.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: проверены тесты SZ-24-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. Оригинальный конструктор техники: категории, слоты и версии

Workflow create class/role → select era and permitted tech → choose generic frame tag → compatible slots → abstract support/payload tags → cost and resource preview → freeze candidate → prototype. Classes: ground support, civilian logistics, generic land forces, air transport/abstract aircraft, surface and submarine game platform, satellites and observation, strategic deterrence category. All are original game abstractions, no physical weapon specs, launch/targeting, real weapon engineering or operational calculations. Slot examples are generic tags not real parts: base frame, mobility category, observation electronics, support, defensive readiness modifier, abstract role package.
| Field | Type/constraint | Purpose |
|---|---|---|
| blueprintId | namespace stable ID | identity across versions |
| revision | positive integer | exact immutable ref |
| ownerCountry | active/archived ID | ownership and licensing |
| classId/roleId | registry ref | compatibility |
| slots | map slot→componentRef list | required/optional and cardinality |
| techReqs | set of versioned refs | research eligibility |
| bom | unit-bearing Qty records | production ledger |
| workHours/energy | nonnegative fixed quantities | line allocation |
| gameCost | checked currency amount | budget |
| reliabilityBand | bounded game index | QC and maintenance |
| supportCost | resource/time profile | upkeep |
| provenance | source or fictional | honesty |
| evaluatorVersion/hash | versioned | deterministic derived stats |
ComponentDef includes slot tags, compatibility/exclusive tags, cardinality, generic cost, material categories, manufacturing work, tech unlocks, generic quality and support burden. No real ballistic, explosive, nuclear, propulsion engineering or actionable optimization parameters. Rules engine assesses declared game balance. Example fictional design A: base100 budget units, module30, integration10 → gameCost140. If role points sum12 but design cap10, invalid or tradeoff per class policy; not actual physical limit. Low-cost stable design versus versatile design with higher maintenance/training creates meaningful choice. Generic reliability normalized between0 and1 independent of real-world performance.
Immutable frozen revision serializes exact component refs, derived BOM, game model version and source/fiction. Changing one slot creates new revision, even if displayed name unchanged. Existing orders retain recipe snapshot and old blueprint ref; no free retroactive upgrade. Imported design licensed only when law/contract permits, source data may record names/classes but unknown real stats remain unknown. User can export data-only original design when asset licenses allow. Deprecated version remains resolvable while referenced by stock, units and saves. Rebalancing mod uses explicit migrations/compatibility, not overwrites.
UI designer left categories and list of compatible modules, central abstract slots, right gameCost, BOM, labor, maintenance, training, role ratings, warnings and provenance. Compare v1/v2 under same evaluator. Draft preview never consumes resources. Required slot missing, incompatible tag, tech locked, license expired, cardinality exceeded all explicit validation errors. Tests freeze valid and invalid, duplicate component IDs, stale draft revision, fork v2, exact v1 order unchanged, deprecate v1 then load old save, prototype cost linked to BOM, no hidden real weapon parameters in schema/export.

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-24-G01 | Design needs frame/support slot; support missing. | Evaluate then Freeze. | Invalid with slot path, no frozen revision. |
| SZ-24-G02 | Game cost100 base+30 module+10 integration. | Evaluate design. | 140 cost in chosen currency scale; no actual physics claims. |
| SZ-24-G03 | Blueprint v1 frozen and production order created. | Fork v2, edit component, freeze. | Old order exact v1 BOM; v2 independent. |
| SZ-24-G04 | Owner A blueprint, B lacks license. | Attempt Design.Fork from B. | Denied ownership/license; existing source unchanged. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-24-P01: Design.Create

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "classId": "fixture:design_create_classid_existing",
  "roleId": "fixture:design_create_roleid_existing",
  "name": "Fixture display value"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-24-P01-01 | `classId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:design_create_classid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-24-P01-02 | `roleId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:design_create_roleid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-24-P01-03 | `name: Text` | bounded UTF8 text | MISSING_FIELD | `17` → BAD_TYPE; invalid UTF8 / over length → TEXT_LIMIT | — |

### SZ-24-P02: Design.SetComponent

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "draftId": "fixture:design_setcomponent_draftid_existing",
  "slotId": "fixture:design_setcomponent_slotid_existing",
  "componentId": "fixture:design_setcomponent_componentid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-24-P02-01 | `draftId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:design_setcomponent_draftid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-24-P02-02 | `slotId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:design_setcomponent_slotid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-24-P02-03 | `componentId: Id?` | ID ref (common contract) | optional absent/null | `fixture:design_setcomponent_componentid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-24-P03: Design.Evaluate

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "draftId": "fixture:design_evaluate_draftid_existing",
  "revision": 1
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-24-P03-01 | `draftId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:design_evaluate_draftid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-24-P03-02 | `revision: u32` | u32 exact integral value; max 4294967295; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 4294967296 → OVERFLOW/RANGE | Compare against consistent authoritative revision; older valid integer may still be STALE_REVISION. |

### SZ-24-P04: Design.Freeze

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "draftId": "fixture:design_freeze_draftid_existing",
  "expectedRevision": 1
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-24-P04-01 | `draftId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:design_freeze_draftid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-24-P04-02 | `expectedRevision: u32` | u32 exact integral value; max 4294967295; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 4294967296 → OVERFLOW/RANGE | Compare against consistent authoritative revision; older valid integer may still be STALE_REVISION. |

### SZ-24-P05: Design.Fork

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "source": {
    "id": "fixture:design_fork_source",
    "revision": 1
  },
  "label": "Fixture display value"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-24-P05-01 | `source: VersionedId` | ID + positive immutable revision; no latest-version alias | MISSING_FIELD | `{"id":"fixture:design_fork_source","revision":999}` → UNKNOWN_VERSION; revision 0 → RANGE | Fixture includes v1/v2 with different content hashes; ensure exact v1 is resolved. |
| SZ-24-P05-02 | `label: Text` | bounded UTF8 text | MISSING_FIELD | `17` → BAD_TYPE; invalid UTF8 / over length → TEXT_LIMIT | — |


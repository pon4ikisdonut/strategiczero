# SZ-SPEC-24 — Конструктор техники

**Milestone:** P4 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Оригинальные классы land, aircraft, surface, submarine, logistics, satellite, surveillance, deterrence. Слоты — исключительно игровые категории: frame, propulsion tag, sensor, electronics, support, abstract payload. Нет реальной оружейной инженерии.

## 2. Модель и абстрактные формулы

cost=ΣcomponentCost+integration; reliability=clamp(weightedQuality−complexityPenalty,0,1); game role score bounded.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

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

Критерий готовности: все SZ-24-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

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

# SZ-SPEC-35 — События, цели и наблюдатель

**Milestone:** P1/P8 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

События с условиями, выборами, effects и provenance; мир без обязательного финала; цели prosperity, peace, science, diplomacy, recovery; наблюдатель read-only.

## 2. Модель и абстрактные формулы

trigger=all predicates true; goal completion=threshold sustained for duration; unknown separate.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `EventDef{id,trigger,choices,effects,visibility,cooldown,source}`
- `Instance{id,def,scope,tick,status}`
- `Goal{id,metric,threshold,duration,optional}`
- `Chronicle{id,event,refs,visibility}`

## 4. Состояния и инварианты

Event queued→visible→choicePending→applied/expired; goal inactive→tracking→met; observer attached/detached.

Chronicle preserves original source versus post-start counterfactual; observer view obeys session rules.

## 5. Команды, проверки и UX

### SZ-35-C01 — `Event.Evaluate`

- Payload: `defId:Id; scopeId:Id`.
- Предусловия и переход: Trigger и cooldown; instance once.
- Граничное условие: Unknown не true.
- UI / проверяемый сценарий: Лента.

### SZ-35-C02 — `Event.Choose`

- Payload: `instanceId:Id; choiceId:Id`.
- Предусловия и переход: Visibility, deadline, role, resources; canonical commands.
- Граничное условие: Expired explicit default; no free effect.
- UI / проверяемый сценарий: Окно выбора.

### SZ-35-C03 — `Goal.Evaluate`

- Payload: `goalId:Id; period:Period`.
- Предусловия и переход: Visible metric и coverage; optional complete.
- Граничное условие: Не заканчивать sandbox принудительно.
- UI / проверяемый сценарий: Цели.

### SZ-35-C04 — `Observer.Follow`

- Payload: `countryId:Id?; layers:Set`.
- Предусловия и переход: Read-only view; spectator policy.
- Граничное условие: Не получает command capability.
- UI / проверяемый сценарий: Observer production denied.

## 6. Межсистемные связи

- [01 Концепция и цикл игры](01_PRODUCT_VISION.md)
- [04 Исторические данные и происхождение](04_HISTORICAL_DATA_PROVENANCE.md)
- [07 Сценарии и будущее](07_SCENARIOS_FUTURE_GENERATION.md)
- [34 Боты и планирование](34_AI_BOTS.md)
- [38 Моды, манифест и schema](38_MODS_CONTENT_SCHEMA.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-35-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

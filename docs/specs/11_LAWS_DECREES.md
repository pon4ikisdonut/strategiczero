# SZ-SPEC-11 — Законы, указы и программы

**Milestone:** P3 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Draft→jurisdiction→cost→approval→budget→implementation→monitor→repeal/amend. Налоги, промышленность, приватизация, образование, энергия, медицина, соцподдержка, экология, торговля; не магические buffs.

## 2. Модель и абстрактные формулы

effect=target×completedFraction×quality; spent≤funded; effects time bounded.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `PolicyDef{id,authority,cost,effects,conflicts}`
- `Draft{id,revision,parameters,status}`
- `Program{id,law,phases,reservation,progress}`
- `Impact{id,metric,delta,expires}`

## 4. Состояния и инварианты

Draft→legalReview→approved/rejected→funded→implementing→active→amended/repealed; program may be blocked.

Approval and funding are distinct; changing budget after approval pauses only unfunded phases.

## 5. Команды, проверки и UX

### SZ-11-C01 — `Law.Draft`

- Payload: `templateId:Id; params:Map`.
- Предусловия и переход: Проверка schema и смета, ничего не применять.
- Граничное условие: Цена stale после изменения рынка.
- UI / проверяемый сценарий: Редактор; draft не меняет налог.

### SZ-11-C02 — `Law.Approve`

- Payload: `draftId:Id; voteId:Id?`.
- Предусловия и переход: Юрисдикция, hash голосования, обязательные согласия.
- Граничное условие: Изменение текста после голосования требует нового.
- UI / проверяемый сценарий: Redline; неверный hash отклонен.

### SZ-11-C03 — `Law.Fund`

- Payload: `programId:Id; amount:Money`.
- Предусловия и переход: Казначейский резерв; частичная смета допустима по фазам.
- Граничное условие: Два проекта не резервируют те же деньги.
- UI / проверяемый сценарий: Смета; reserve≤available.

### SZ-11-C04 — `Law.TickPhase`

- Payload: `programId:Id; phaseId:Id`.
- Предусловия и переход: Списание ресурсов/часов, частичный измеримый эффект.
- Граничное условие: Shortage замораживает, без бесплатного эффекта.
- UI / проверяемый сценарий: Progress; 50% работы не 100% результата.

### SZ-11-C05 — `Law.Repeal`

- Payload: `lawId:Id; instrument:Id`.
- Предусловия и переход: Прекратить будущие эффекты, вернуть неиспользованный резерв.
- Граничное условие: Потраченные средства и обязательства остаются.
- UI / проверяемый сценарий: Последствия; повтор не возвращает деньги.

## 6. Межсистемные связи

- [09 Конституция и правительство](09_GOVERNMENT_CONSTITUTION.md)
- [10 Парламент и выборы](10_PARLIAMENT_ELECTIONS.md)
- [12 Кабинет и AI-министры](12_CABINET_DELEGATION.md)
- [14 Казна, налоги, долг](14_TREASURY_TAX_DEBT.md)
- [20 Фабрики, рецепты и очереди](20_FACTORIES_PRODUCTION.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-11-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

# SZ-SPEC-34 — Боты и планирование

**Milestone:** P1/P8 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Иерархия state strategy, economy, legislature, industry, diplomacy, research, game command, crisis. Боты ограничены той же видимостью и командами; hard не дает скрытые ресурсы. LLM optional cosmetic, offline no API.

## 2. Модель и абстрактные формулы

utility=Σweighted benefit−cost−risk; bounded candidate search; stable tie-break and seeded RNG; cadence by domain.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `BotProfile{id,goals,weights,risk,delegations}`
- `Memory{id,observedFacts,confidence}`
- `Plan{id,domain,intents,expires,score}`
- `Budget{nodes,candidates,period}`

## 4. Состояния и инварианты

Plan candidate→selected→submitted→accepted/rejected→replan/completed; bot controller active/paused/fallback.

Wall-clock timeout can stop scheduling but must not determine deterministic plan outcomes; use node budgets.

## 5. Команды, проверки и UX

### SZ-34-C01 — `AI.Observe`

- Payload: `botId:Id; viewRevision:u64`.
- Предусловия и переход: Только authorized view, memory expiry.
- Граничное условие: Не читать секретный world state.
- UI / проверяемый сценарий: Debug perception; разные роли видят разные facts.

### SZ-34-C02 — `AI.Plan`

- Payload: `botId:Id; domain:Id; tick:Tick`.
- Предусловия и переход: Cadence, mandate, bounded search; лучший feasible candidate.
- Граничное условие: Exhausted budget не зависает.
- UI / проверяемый сценарий: Одинаковые inputs→same plan.

### SZ-34-C03 — `AI.SubmitIntent`

- Payload: `planId:Id; index:u32`.
- Предусловия и переход: Общий command bus; replan on refusal.
- Граничное условие: Без steel бот не строит.
- UI / проверяемый сценарий: Журнал.

### SZ-34-C04 — `AI.EvaluateOffer`

- Payload: `botId:Id; revisionHash:Hash`.
- Предусловия и переход: Clause utility, accept/reject/counter.
- Граничное условие: Не раскрывать секретную memory.
- UI / проверяемый сценарий: Причины сделки.

### SZ-34-C05 — `AI.SetDifficulty`

- Payload: `botId:Id; profileId:Id`.
- Предусловия и переход: Изменяет search horizon/weights, не деньги или fog.
- Граничное условие: Нет omniscient cheats.
- UI / проверяемый сценарий: Настройка.

## 6. Межсистемные связи

- [01 Концепция и цикл игры](01_PRODUCT_VISION.md)
- [12 Кабинет и AI-министры](12_CABINET_DELEGATION.md)
- [13 Макроэкономика](13_MACROECONOMY.md)
- [20 Фабрики, рецепты и очереди](20_FACTORIES_PRODUCTION.md)
- [30 Дипломатия и отношения](30_DIPLOMACY_RELATIONS.md)
- [31 Конструктор договоров](31_TREATY_DESIGNER.md)
- [41 C++20 core и CommandBus](41_CORE_COMMAND_BUS.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-34-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

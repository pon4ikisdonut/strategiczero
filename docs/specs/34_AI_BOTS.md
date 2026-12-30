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

## 8. AI планировщики, bounded search и стабильность симуляции

AI layers: country strategic priorities cadence quarterly/yearly; finance monthly/when cash shock; industry daily/blocked; diplomacy on incoming proposal and periodic review; legislature on ballot; research when slots free; abstract command on generic readiness/relief cadence; crisis when signal/effect occurs. Each consumes authorized WorldView, memory and deterministic per-domain RNG, outputs typed intent candidates (command, reason, cost/benefit estimate, expiry, dependencies). Central arbiter allocates shared budget/stock; no ministry uses world mutable pointers. Planner may produce no feasible intent, reason visible in sandbox/debug. No mandatory external LLM/internet; optional text generation cosmetic and never changes state, deterministic fallback.
| Planning issue | Candidate actions | Constraint | Fallback |
|---|---|---|---|
| steel shortage | buy/move/order capacity | stock, route, budget | delay and reprioritize |
| deficit | reduce future expenses/propose taxes/debt | law, votes, debt | defer work |
| price inflation | adjust purchases, support supply | cost/availability | targets revised |
| unemployment | education/construction/service programs | funds/person-hours | gradual schedule |
| diplomatic offer | accept/reject/counter/consult | clauses, authority | narrower proposal |
| technology | choose feasible node/lab | prerequisites and skills | allocate elsewhere |
| humanitarian need | offer/request relief | supplies/route | partial delivery |
| stale plan | refresh view/re-evaluate | revision changed | no blind retry |
Utility scoring normalize each goal's unit: fiscal pressure, welfare, strategic political stability, scientific progress, trade benefit, opportunity cost and risk. Avoid currency-scale dominance by converting to bounded ratios or fixed policy normalization. Weight vector and personality kept separate from game difficulty. Candidate budget max nodes/depth/branches, deterministic tie-breaking stable ID or seeded stream. Wall time may limit scheduling work, but cannot change chosen outcome unpredictably; count logical expansions. Cache candidate evaluation keyed by relevant view revision, not hidden actual world revision. Replan on resource refusal, expiry, authorization change or opportunity; use cooldown and change penalty to prevent oscillation.
Bot difficulty changes planning horizon, risk tolerance, candidate budget, memory quality and delegation strategy. Never invisible subsidies, omniscient data or ignored authority. Memory record observation ID/time, subject, value, confidence, expiry; stale facts may guide risk cautiously, but unknown not true. Bot must not include private observations in diplomatic messages to unauthorized party. Hard mode tests exact view parity with human same permissions. Bots across 200 countries run bounded planner scheduler and report per-domain budget exhaustion. For multi-century simulation no accumulating outdated jobs, repeated rejected order loops, debt without buyer, free factory output.
Delegation and AFK: seat disconnected status, server timeout, fallback mandate, AI plan authorization; when human reconnects, atomically revoke fallback controller, pending uncommitted intents revalidated. No double commands due to role overlap. AI explanation shows considered alternatives, selected action, score breakdown, unavailable resources and expected horizon; not expose hidden opponent state.
Testing: identical seeds/lock/views/intent order produce equal hashes across speed modes and platforms; different personality may change decisions without invariant changes; bot cannot spend unavailable steel/cash; scarcity recovery scenario; treaty counteroffer and domestic rejection; cooldown oscillation; fallback race; 50,100,200-year synthetic runs with debt/stock conservation, event queue/memory growth, bounded price/support and failure reproducibility. Long-run instability is allowed as game outcome if caused by valid state, but overflow/negative inventory/unbounded memory are defects.

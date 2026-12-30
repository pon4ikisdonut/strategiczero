# SZ-SPEC-20 — Фабрики, рецепты и очереди

**Milestone:** P2/P4 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Сайт→permit→construction→commissioning→staff→recipe→QC→warehouse; линии, смены, ремонт, ETA и bottleneck. BOM, труд, энергия, время обязательны; output единожды.

## 2. Модель и абстрактные формулы

batches=min_i floor(freeInput_i/BOM_i), floor(hours/labor),floor(MWh/energy),capacity,remaining; good+rejected=produced.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Factory{id,site,owner,lines,condition}`
- `Recipe{id,version,inputs,outputs,hours,MWh,tech}`
- `Order{id,line,recipe,target,completed,priority,status}`
- `Batch{id,order,inputs,outputLots,quality}`

## 4. Состояния и инварианты

Order: queued→reserved→processing→QC→awaitingStorage→complete; paused/cancelled possible; batch unique ID.

Batch with 2 steel and 1 electronics plus 3 hours and 1 MWh: 10 steel,4 electronics,12 hours,8 MWh permits 4 batches, leaving 2 steel if all run.

## 5. Команды, проверки и UX

### SZ-20-C01 — `Factory.ConfigureLine`

- Payload: `lineId:Id; recipeRef:VersionedId`.
- Предусловия и переход: Совместимость и технология; setup job со временем.
- Граничное условие: Не стереть старые лоты; WIP блокирует неделимую переналадку.
- UI / проверяемый сценарий: Выбор рецепта.

### SZ-20-C02 — `Production.Enqueue`

- Payload: `lineId:Id; recipeRef:Id; qty:Qty`.
- Предусловия и переход: Положительная цель, валидная версия; pending order.
- Граничное условие: Нулевой заказ недопустим.
- UI / проверяемый сценарий: Очередь; enqueue не создает inventory.

### SZ-20-C03 — `Production.ReserveBatch`

- Payload: `orderId:Id; count:u32`.
- Предусловия и переход: Атомарный резерв BOM+hours+energy+storage.
- Граничное условие: Отсутствие одного входа не списывает остальные.
- UI / проверяемый сценарий: 10 steel и 0 electronics→0 готовых.

### SZ-20-C04 — `Production.StartBatch`

- Payload: `batchId:Id`.
- Предусловия и переход: Полный резерв и свободная линия; consume once; processing.
- Граничное условие: Отмена не возвращает все WIP.
- UI / проверяемый сценарий: Два запуска одного ID списывают один BOM.

### SZ-20-C05 — `Production.FinishBatch`

- Payload: `batchId:Id; quality:Enum`.
- Предусловия и переход: Работа завершена; seeded QC; good/damaged lots, completed.
- Граничное условие: Нет места→awaitingStorage, не повторять выпуск.
- UI / проверяемый сценарий: 100 units→95 usable+5 damaged.

### SZ-20-C06 — `Production.Cancel`

- Payload: `orderId:Id; mode:Enum`.
- Предусловия и переход: Освободить будущие резервы; WIP salvage policy.
- Граничное условие: Выпущенные лоты сохраняются.
- UI / проверяемый сценарий: Подтверждение; повтор cancel не возвращает еще ресурсы.

## 6. Межсистемные связи

- [14 Казна, налоги, долг](14_TREASURY_TAX_DEBT.md)
- [15 Труд, образование и кадры](15_LABOR_EDUCATION.md)
- [16 Рынки и ресурсы](16_RESOURCES_MARKETS.md)
- [19 Энергетика и коммунальные сети](19_ENERGY_UTILITIES.md)
- [21 Склады и физическая бухгалтерия](21_WAREHOUSES_INVENTORY.md)
- [24 Конструктор техники](24_EQUIPMENT_DESIGNER.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-20-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

## 8. Рецепты, партия и очередь производства — полная цепочка

Синтетический гражданский recipe: id demo:warehouse_cart, revision1, class logistics, batchSize4, inputs steel12 kg and electronics4 items, 8 person-hours, 2 MWh, output4 carts, prerequisite basic_assembly, compatible line assembly, qc profile generic. Это игровые количества, не реальная производственная инструкция. Recipe validation: required input refs and canonical units, positive batchSize, nonnegative bounded cost and work, explicit output units/quality, tech prerequisites, compatible facility tags, no duplicate IDs except declared aggregation. Detect free-output cycles; primary extraction has deposit/access/inputs, no unlimited stock.
Order record: owner, factoryId,lineId, exactRecipeRef, targetQty, remaining, reservedQty, completedGood, completedRejected, priority, schedule window, state, pause reason, version. Batch record: unique ID, order, planned count, input allocations, labor allocation IDs, energy allocation ID, line capacity time, WIP progress, consumed material ledger refs, QC outcome, output lot IDs, completion event. Order target not divisible by batch size: policy reject/round-up with explanation/partial recipe if explicitly allowed. Do not create extra items silently.
| Blocker | Validator | Player resolution |
|---|---|---|
| material absent | free usable quantities by unit | buy, move, reprioritize |
| labor absent | skill/hour pool | hire/train/assign |
| electricity absent | MWh allocation | adjust grid demand/capacity |
| incompatible tech | exact prerequisite | research/license |
| maintenance | line availability | fund work order |
| setup incomplete | recipe line configuration | wait or choose compatible |
| warehouse full | storage class and available space | arrange output receipt |
| ownership/embargo | permissions/restrictions | lawful alternative |
Phases: forecast demand/backorders, select line and priority, reserve inputs and staff/energy/storage atomically, consume at start or milestones as documented, advance WIP by work units, generate generic seeded QC, allocate usable/damaged outputs, arrange receiving, update order counts, close. Maintenance reserves slots and reduces productive hours. Multiple orders share finite line/shift capacity. StopWip cancellation records consumed inputs and salvage; afterBatch cancellation finishes current batch then releases future reserve. After QC no storage means awaitingStorage; lot exists in output buffer with capacity and may block line, not generate again.
Numeric fixture: 24kg steel, 8 electronics,16 hours,4 MWh permit two batches. Begin first: exactly12/4/8/2 consumed or allocated, one batch output4. Repeated finish with same event same IDs. If generic QC 3 good/1 damaged, total produced4, usable3, damaged1. After both batches total physical8. No material shortage in one category silently consumed others when atomic reserve fails. Add maintenance blocking second batch, check ETA. Save at queued, reserved, processing, QC and awaitingStorage, replay all to equal final hash.
UI queue per factory: recipe version, target/completed usable/rejected, line setup, priority, ETA range, active work, required versus assigned inputs, shortage reason, expected output warehouse, cost actual/forecast. Drill into material ledger and energy allocation. Button pause/resume/cancel/reorder always submits typed intent and reports ack/refusal; preview only doesn't spend. Model factory site commission, staffing, repair/upgrade/decommission. Existing output lots survive recipe deprecation and line changes.

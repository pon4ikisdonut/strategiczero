# SZ-SPEC-29 — Катастрофы и восстановление

**Milestone:** P4/P7 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Агрегированные инфраструктурные/экономические/социальные нарушения, миграция и среда; не реальные модели поражения. Мир продолжает игру; восстановление требует ресурсов.

## 2. Модель и абстрактные формулы

Δrecover=min(fundedWork,materials,staff,access)×quality; need'=max(0,need+new−delivered).

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Disaster{id,region,kind,severityBand,status}`
- `Damage{id,asset,conditionDelta,source}`
- `AidRequest{id,region,resource,need,fulfilled}`
- `Recovery{id,damageRef,cost,progress}`

## 4. Состояния и инварианты

Disaster active→stabilized→recovery→closed; aid requested→offered→allocated→shipped→delivered; project phases tracked.

Reconstruction doesn't erase migration or debt; report residual unmet need and repair cost.

## 5. Команды, проверки и UX

### SZ-29-C01 — `Disaster.Record`

- Payload: `eventId:Id; regionId:Id; band:Id`.
- Предусловия и переход: Ограниченные эффекты и спрос помощи.
- Граничное условие: Событие единожды.
- UI / проверяемый сценарий: Карта.

### SZ-29-C02 — `Aid.Offer`

- Payload: `requestId:Id; donor:Id; qty:Qty`.
- Предусловия и переход: Reserve stock/permission; pending.
- Граничное условие: Обещание≠доставка.
- UI / проверяемый сценарий: Предложения помощи.

### SZ-29-C03 — `Aid.Deliver`

- Payload: `shipmentId:Id; requestId:Id; qty:Qty`.
- Предусловия и переход: Receipt confirmed, списать и уменьшить need.
- Граничное условие: Не засчитать дважды.
- UI / проверяемый сценарий: Поставки.

### SZ-29-C04 — `Recovery.Plan`

- Payload: `damageId:Id; template:Id`.
- Предусловия и переход: Резервы, зависимости и очередь ремонта.
- Граничное условие: Завод без энергосети может не работать.
- UI / проверяемый сценарий: План восстановления.

## 6. Межсистемные связи

- [08 Население и общество](08_POPULATION_SOCIETY.md)
- [18 Инфраструктура и стройка](18_INFRASTRUCTURE_CONSTRUCTION.md)
- [19 Энергетика и коммунальные сети](19_ENERGY_UTILITIES.md)
- [21 Склады и физическая бухгалтерия](21_WAREHOUSES_INVENTORY.md)
- [22 Транспорт и логистика](22_LOGISTICS_TRANSPORT.md)
- [28 Сдерживание и кризисы](28_STRATEGIC_DETERRENCE_CRISIS.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-29-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

## 8. Гуманитарная и восстановительная экономика

DisasterDefinition содержит fictional category, affected region class, severity band, allowed effect variables, duration/recovery rules, source if historical. Эффекты стилизованы: accessibility, infrastructure condition, service capacity, food/housing demand, aggregate displaced population, environmental index; не моделируют точные последствия реального оружия. При event create DamageRecord per asset/category, NeedRequest per resource/service, possible MigrationFlow, economic shortfall and recovery work. Versioned effects applied once. Affected asset remains existing ID even offline. No direct deletion of debts or population without separate canonical transition.
| Need | Unit | Consumer | Fulfillment |
|---|---|---|---|
| food/water | canonical resource qty | region aid pool | delivered usable stock |
| shelter | household/capacity units | displaced cohorts | completed sites/services |
| health services | service capacity | region demand | staffed and powered |
| power restoration | game work/capacity | grid node | repair phases |
| transport | throughput | logistics users | repaired edge |
| reconstruction | project work units | damaged assets | commissioning |
Aid offer creates prospective obligation or reservation only, not arrival. Donor has stock and authority; recipient accepts if rule requires; transport reserves capacity; shipment arrives; receipt consumes/delivers; fulfillment decreases need. Additional need may accrue each period. Example initial need100, new demand20, verified delivery35 → remaining85; duplicate delivery no double reduction. Overdelivery can enter reserve/redirect only according to policy. Funding transfer is separate monetary transaction, not delivered goods. Aid priority policy includes urgency and capacity, no real disaster prediction.
Recovery project dependencies: utility access may be needed before factory restart, infrastructure repaired before regular transport, housing before reducing temporary displacement. Work formula min(allocated labor, material, budget, access) and quality. If condition initial .3, funded phase restores .2, new .5, never >1. After project completion, outstanding aid debt, social consequences and changed population persist. Region must proceed with normal economy; no hard-coded restart. Regime succession after catastrophe follows legal/scenario matrix.
UI humanitarian map with unmet need bands and uncertainty, eligible donors, supplies/reservations/transit, aid acceptance, recovery dependencies in project graph, actual versus estimated costs, service availability over time. No graphic casualty detail. Tests duplicate disaster/aid event, invalid severity, insufficient stock, route unavailable, partial aid, storage full, repair blocked on grid, repeated commissioning, ongoing displacement, region succession and save/load reconstruction. Goal recovery uses sustained service indices, not forced end.

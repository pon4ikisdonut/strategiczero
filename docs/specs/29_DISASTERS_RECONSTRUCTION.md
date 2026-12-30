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

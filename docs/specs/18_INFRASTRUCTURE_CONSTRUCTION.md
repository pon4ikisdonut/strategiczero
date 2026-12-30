# SZ-SPEC-18 — Инфраструктура и стройка

**Milestone:** P2 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Участки, разрешения, бюджет, материалы, труд, сети; строительство → commissioning → эксплуатация → maintenance → retire.

## 2. Модель и абстрактные формулы

Δprogress=min(materialFrac,laborFrac,budgetFrac,capacityFrac)×work; capacityEffective=capacity×condition.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Site{id,region,landUse,access}`
- `Project{id,site,template,phase,required,reserved,progress}`
- `Asset{id,type,capacity,condition}`
- `Permit{id,scope,expiry}`

## 4. Состояния и инварианты

Project: proposed→permitted→funded→building→inspection→commissioned/failed; asset active→maintenance→retired.

Cancellation releases unused materials only; spent inputs are sunk costs with explicit salvage if supported.

## 5. Команды, проверки и UX

### SZ-18-C01 — `Construction.SelectSite`

- Payload: `regionId:Id; templateId:Id`.
- Предусловия и переход: Проверить land use, участок, доступ.
- Граничное условие: Участок не занят двумя.
- UI / проверяемый сценарий: Карта и смета.

### SZ-18-C02 — `Construction.Reserve`

- Payload: `projectId:Id; trancheId:Id`.
- Предусловия и переход: Бюджет/материалы/часы; резерв фазы.
- Граничное условие: Частичная бронь не запускает неделимую работу.
- UI / проверяемый сценарий: Смета; доступный stock уменьшается.

### SZ-18-C03 — `Construction.Advance`

- Payload: `projectId:Id; work:Qty`.
- Предусловия и переход: Списать входы, увеличить progress.
- Граничное условие: Outage снижает выполнение.
- UI / проверяемый сценарий: ETA; одинаковый event ID не удваивает.

### SZ-18-C04 — `Construction.Commission`

- Payload: `projectId:Id; inspectionId:Id`.
- Предусловия и переход: Все фазы и проверка; создать объект once.
- Граничное условие: Повтор возвращает существующий ID.
- UI / проверяемый сценарий: Один проект — один завод.

## 6. Межсистемные связи

- [05 GIS и карта Земли](05_EARTH_MAP_GIS.md)
- [14 Казна, налоги, долг](14_TREASURY_TAX_DEBT.md)
- [15 Труд, образование и кадры](15_LABOR_EDUCATION.md)
- [19 Энергетика и коммунальные сети](19_ENERGY_UTILITIES.md)
- [20 Фабрики, рецепты и очереди](20_FACTORIES_PRODUCTION.md)
- [22 Транспорт и логистика](22_LOGISTICS_TRANSPORT.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-18-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

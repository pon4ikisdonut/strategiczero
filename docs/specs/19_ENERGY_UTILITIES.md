# SZ-SPEC-19 — Энергетика и коммунальные сети

**Milestone:** P2 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Потоки MW/MWh, вода, отопление; ограниченная сеть и supply; потребление населения и заводов.

## 2. Модель и абстрактные формулы

delivered≤min(generation+netImports+discharge,networkMW×hours,demand); storage efficiency≤1.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `GridNode{id,region,capacity,availability}`
- `Generator{id,recipe,maxMW,condition}`
- `Demand{id,consumer,qty,priority}`
- `Buffer{id,capacity,stored,efficiency}`

## 4. Состояния и инварианты

Utility asset: available/limited/offline→repairing→available; allocation: requested→delivered/shortfall.

MWh flows cannot be stored without buffer; separate capacity reserve from actual draw.

## 5. Команды, проверки и UX

### SZ-19-C01 — `Power.Dispatch`

- Payload: `gridId:Id; period:Period`.
- Предусловия и переход: Топливо, мощности, приоритеты; распределить энергию.
- Граничное условие: Нулевое топливо не дает выпуск.
- UI / проверяемый сценарий: 100 supply/120 demand→≤100.

### SZ-19-C02 — `Utility.SetPriority`

- Payload: `consumerId:Id; level:Enum`.
- Предусловия и переход: Право политики и допустимый приоритет.
- Граничное условие: Не создает мощность.
- UI / проверяемый сценарий: Панель дефицита.

### SZ-19-C03 — `Power.Charge`

- Payload: `bufferId:Id; inputMWh:Qty`.
- Предусловия и переход: Surplus, свободная емкость; списать поток.
- Граничное условие: Efficiency 0.8:10→8.
- UI / проверяемый сценарий: График; без переполнения.

### SZ-19-C04 — `Utility.Maintain`

- Payload: `assetId:Id; orderId:Id`.
- Предусловия и переход: Детали, часы, доступ, ремонт.
- Граничное условие: Condition≤1.
- UI / проверяемый сценарий: График обслуживания.

## 6. Межсистемные связи

- [16 Рынки и ресурсы](16_RESOURCES_MARKETS.md)
- [18 Инфраструктура и стройка](18_INFRASTRUCTURE_CONSTRUCTION.md)
- [20 Фабрики, рецепты и очереди](20_FACTORIES_PRODUCTION.md)
- [29 Катастрофы и восстановление](29_DISASTERS_RECONSTRUCTION.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-19-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

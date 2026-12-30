# SZ-SPEC-13 — Макроэкономика

**Milestone:** P2/P7 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

GDP, цены, зарплаты, занятость, отрасли, реальные/номинальные показатели, торговый баланс, региональный рост; bounded model, не реальные прогнозы.

## 2. Модель и абстрактные формулы

GDP=C+I+G+X−M; VA=output−intermediateInput; realGDP=nominal/priceIndex.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `NationalAccount{country,period,C,I,G,X,M,deflator,coverage}`
- `Sector{output,inputs,wages}`
- `PriceIndex{basket,base,value}`

## 4. Состояния и инварианты

Period: open→closing→closed→corrected revision; price index observed/estimated/unknown.

Stock and flow displayed with period units; GDP does not count treasury balance or undelivered construction plans.

## 5. Команды, проверки и UX

### SZ-13-C01 — `Economy.ClosePeriod`

- Payload: `countryId:Id; period:Month`.
- Предусловия и переход: Агрегировать закрытые subledgers; immutable revision.
- Граничное условие: Late correction создает новую revision.
- UI / проверяемый сценарий: Макросводка; повтор close не удваивает GDP.

### SZ-13-C02 — `Economy.ComputeIndex`

- Payload: `basketId:Id; period:Month`.
- Предусловия и переход: Вес корзины суммируется в 1, базовые цены положительны.
- Граничное условие: Missing price не 0.
- UI / проверяемый сценарий: График; все цены +10% дают 1.1.

### SZ-13-C03 — `Economy.AggregateSector`

- Payload: `sectorId:Id; period:Month`.
- Предусловия и переход: Выпуск минус intermediate; фиксировать discrepancy.
- Граничное условие: Отрицательная VA возможна с причиной.
- UI / проверяемый сценарий: Сектор; output 100/input 60→40.

### SZ-13-C04 — `Economy.ReportGrowth`

- Payload: `from:Period; to:Period`.
- Предусловия и переход: Сопоставимые дефляторы, coverage.
- Граничное условие: Нулевая база undefined.
- UI / проверяемый сценарий: Номинал 110 при 1.1 дает реальный 100.

## 6. Межсистемные связи

- [14 Казна, налоги, долг](14_TREASURY_TAX_DEBT.md)
- [15 Труд, образование и кадры](15_LABOR_EDUCATION.md)
- [16 Рынки и ресурсы](16_RESOURCES_MARKETS.md)
- [17 Торговля, валюта и санкции](17_TRADE_FX_SANCTIONS.md)
- [20 Фабрики, рецепты и очереди](20_FACTORIES_PRODUCTION.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-13-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

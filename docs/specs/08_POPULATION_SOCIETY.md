# SZ-SPEC-08 — Население и общество

**Milestone:** P2/P7 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Агрегированные возрастные, образовательные, трудовые когорты; благосостояние, услуги, миграция, жилье, здоровье и гуманитарная потребность.

## 2. Модель и абстрактные формулы

P'=P+birth−death+in−out; aging сохраняет P; wellbeing=weighted access/income/health with missing flags.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Cohort{id,region,ageBand,education,persons,employment}`
- `Migration{id,origin,dest,persons,status}`
- `ServiceAccess{region,type,capacity,demand,quality}`

## 4. Состояния и инварианты

Cohort: active→transitioned/merged; migration: proposed→departed→inTransit→arrived/returned.

Never apply age progression twice during fast-forward; service access and demographic counts are independent.

## 5. Команды, проверки и UX

### SZ-08-C01 — `Population.Age`

- Payload: `period:Year`.
- Предусловия и переход: Перенести когорты строго один раз.
- Граничное условие: Последняя открытая группа; общая численность неизменна.
- UI / проверяемый сценарий: Пирамида; сумма до/после равна.

### SZ-08-C02 — `Population.Move`

- Payload: `origin:Id; dest:Id; persons:u64`.
- Предусловия и переход: Снизить исходную, увеличить transit/приемную.
- Граничное условие: Отмена не дублирует людей.
- UI / проверяемый сценарий: Карта потоков; миграция 100 сохраняет P.

### SZ-08-C03 — `Society.AllocateService`

- Payload: `region:Id; category:Id; qty:Qty`.
- Предусловия и переход: Резерв бюджета/часов, постепенное изменение доступа.
- Граничное условие: Unknown не ноль, capacity ограничена.
- UI / проверяемый сценарий: Панель услуг; при нуле мощности индекс не растет.

## 6. Межсистемные связи

- [06 Государства и преемственность](06_COUNTRIES_BORDERS_SUCCESSION.md)
- [13 Макроэкономика](13_MACROECONOMY.md)
- [15 Труд, образование и кадры](15_LABOR_EDUCATION.md)
- [29 Катастрофы и восстановление](29_DISASTERS_RECONSTRUCTION.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-08-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

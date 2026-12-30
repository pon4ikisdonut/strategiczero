# SZ-SPEC-15 — Труд, образование и кадры

**Milestone:** P2/P7 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Часы, квалификация, рабочая сила, зарплаты, миграция; заводы, услуги и государство конкурируют. Обучение не создает людей.

## 2. Модель и абстрактные формулы

effectiveHours=min(assigned,available)×skillMatch×attendance; cost=paidHours×rate.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Workforce{region,skill,persons,hours}`
- `Allocation{id,employer,skill,hours,period}`
- `Training{id,capacity,duration,cost,graduates}`

## 4. Состояния и инварианты

Labor demand: open→partial/full→expired; course: planned→enrolled→active→graduated/dropped.

One employment-period belongs to a single allocation; training may use explicitly reserved hours.

## 5. Команды, проверки и UX

### SZ-15-C01 — `Labor.Request`

- Payload: `employerId:Id; skill:Id; hours:Qty`.
- Предусловия и переход: Сформировать demand с бюджетом.
- Граничное условие: Нехватка дает partial.
- UI / проверяемый сценарий: Вакансии; 2 работодателя не получают один час.

### SZ-15-C02 — `Labor.Allocate`

- Payload: `period:Period; ruleId:Id`.
- Предусловия и переход: Приоритет, tie-break stable ID, ограничение pool.
- Граничное условие: Не переполнять pool.
- UI / проверяемый сценарий: Таблица спроса; сумма ≤ available.

### SZ-15-C03 — `Labor.Pay`

- Payload: `allocationId:Id; actualHours:Qty`.
- Предусловия и переход: Проводка за фактические часы и ставка.
- Граничное условие: Недостаток ликвидности создает явную задолженность.
- UI / проверяемый сценарий: Ведомость; 20×5=100.

### SZ-15-C04 — `Education.Enroll`

- Payload: `programId:Id; cohortId:Id; seats:u32`.
- Предусловия и переход: Места, бюджет, срок; перенос skill только по завершению.
- Граничное условие: Отчисление не дает квалификацию.
- UI / проверяемый сценарий: График кадров; число людей сохраняется.

## 6. Межсистемные связи

- [08 Население и общество](08_POPULATION_SOCIETY.md)
- [14 Казна, налоги, долг](14_TREASURY_TAX_DEBT.md)
- [18 Инфраструктура и стройка](18_INFRASTRUCTURE_CONSTRUCTION.md)
- [20 Фабрики, рецепты и очереди](20_FACTORIES_PRODUCTION.md)
- [23 Наука и технологии](23_RESEARCH_TECHNOLOGY.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-15-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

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

## 8. Рабочая сила, образовательные потоки и конкуренция

WorkforcePool формируется из агрегированных cohorts по region, skill, participation, available hours; availability меняется по calendar period и state (education, employed, unemployed, mobilized game staffing, temporary unavailable). Трудочасы — flow, нельзя складировать их как сталь. Person count и allocated hours разные единицы; недопустимо одновременно назначить один full-time equivalent на несколько overlapping jobs. При part-time модель позволяет дробные часы с проверкой суммы.
| Спрос | Навык | Ограничения |
|---|---|---|
| extraction/agri | basic/technical | регион и machinery capacity |
| factory | operators/engineers | line requirements, shifts |
| construction | builders/specialists | phase and site access |
| utility | technicians | grid condition |
| healthcare | medical support | service capacity |
| science | researchers | lab slots |
| government | admin | budget |
| abstract forces | game staff | personnel/training supply |
Заявка labor demand содержит employer/region/skill/hours/period, wage offer, priority, required match, funding. Централизован allocator сортирует по policy: например essential service, then wage/priority, then stable ID, но формула должна быть объяснима. Skill mismatch допускается с ограниченным производительным коэффициентом только если role policy разрешает. Дефицит квалификации не компенсируется произвольным увеличением общей численности. Фактические часы не больше allocation; wage obligation фиксируется even on liquidity shortage according to rules. В отпуске/обучении availability уменьшается.
Учебное учреждение хранит skill outcomes, capacity, instructors, materials/services, duration и completion criteria. Cohort переход по graduate event once. Студент не одновременно full-time worker при полном учебном allocation. Dropout освобождает будущие места и возвращает соответствующую доступность, не получает квалификацию. Диплом/уровень навыка — абстрактная категория, не документ конкретного человека. В миграции workforce переносится после population movement; заявка на вакансии не телепортирует рабочих.
Пример: pool 1000 часов операторов; завод A просит 600, B 500, priority A; A600/B400, shortage100. Смена приоритета на следующий период не изменяет прошлую ведомость. Skill match0.8 и attendance0.9 дают 288 effective hours из 400. Paid hours определяются contract, не обязательно равны effective. Образовательная программа 40 seats с персоналом на 30 принимает ≤30, после duration переводит их в new skill, global persons unchanged.
Tests: demand greater pool, duplicate allocation, overlapping dates, partial fulfillment, wage cost, zero active workforce returns n/a, course interrupted, graduation repeated once, region migration and save roundtrip. UI panel показывает persons/available-hours отдельно, wage bands, hires, skill shortages, training ETA, allocation breakdown по министерствам; bottleneck заводов ссылается на реальный LaborAllocation.

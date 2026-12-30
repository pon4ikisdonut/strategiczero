# SZ-SPEC-08 — Население и общество

**Milestone:** P2/P7 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Агрегированные возрастные, образовательные, трудовые когорты; благосостояние, услуги, миграция, жилье, здоровье и гуманитарная потребность.

## 2. Модель и абстрактные формулы

P'=P+birth−death+in−out; aging сохраняет P; wellbeing=weighted access/income/health with missing flags.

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

Критерий готовности: проверены тесты SZ-08-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. Демография, услуги и социальные показатели

Когорты определяются region, age band, education level, participation status и persons; при необходимости добавить агрегированную специализацию. Не хранить индивидуальные чувствительные профили. Годовой переход: births добавляют youngest cohort; aging переносит определенную часть в следующую группу; deaths уменьшают группу; migration переводит между регионами через transit. Все потоки неотрицательные и ограничены текущими людьми. Открытая последняя age band сохраняет оставшихся. Сумма глобальной миграции нулевая без явно моделируемых внешних источников.
| Показатель | Единица | Источник модели |
|---|---|---|
| население | persons | суммы когорт |
| working age | persons | возрастные группы |
| labor participation | ratio | участие когорт |
| доступ к образованию | seats/eligible people | учреждения и спрос |
| доступ к медпомощи | service capacity/demand | мощности и персонал |
| welfare | индекс 0..100 | взвешенная доступность/доход/жилье |
| housing gap | units/households | строительство и миграция |
| humanitarian need | qty по ресурсам | агрегированные события и доставка |
Нельзя использовать welfare в качестве реального прогноза здоровья. Не показывать отсутствующую величину как нулевую; хранить coverage. Политическое недовольство может реагировать на длительный shortage/невыполненные обещания; эффект ограничен и различается от фактического медицинского состояния. Доступ к услуге min(capacity,demand) / demand при ненулевом demand, иначе n/a. Capacity зависит от staffing, энергии, материалов и состояния объекта. Расширение больницы не создаёт врачей. Уменьшение бюджета снижает будущее финансирование, уже построенное не исчезает.
Пример: регион 1000 человек, 600 активного возраста, 450 participating, 400 employed; 50 безработных среди active, 150 не участвующих working-age. Безработица 50/450, не 50/1000. При migration 30 из A в B глобальный total сохраняется; в transit учитывается 30 unarrived. Сервис 80 мест при спросе 100 дает access 0.8, не 100% из-за общего финансирования. Если demand unknown, coverage неизвестно.
Связи с рынком: рост зарплат влияет на доход, потребительский спрос и налоговую базу; обучение временно занимает часы, после выпускников меняется skill; строительство жилья увеличивает capacity, migration требует доступности. Aid delivery списывает товар и снижает need один раз. После кризиса сохранять displacement, debt и unmet service, пока не восстановятся. UI demographic pyramid по датам, employment table, карты service access и migration с агрегированными потоками; projection source label для future.

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-08-G01 | Регион A population1000, B500, миграция30. | Move и перейти arrival. | A970 B530, global1500; transit исчезает при приемке. |
| SZ-08-G02 | Age cohort100, transfer20 to next band. | Age once; replay same event. | Старая80, новая +20, global unchanged, повтор no-op. |
| SZ-08-G03 | Health service demand100, staffing limits80 seats. | Allocate service100. | Actual80, access .8; деньги не дают бесплатный персонал. |
| SZ-08-G04 | В регионе working-age600, active450, employed400. | Report unemployment. | 50/450, inactive150 separate; missing participation gives n/a. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-08-P01: Population.Age

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "period": 2000
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-08-P01-01 | `period: Year` | Year exact integral value; max calendar range; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; invalid year by scenario → OVERFLOW/RANGE | — |

### SZ-08-P02: Population.Move

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "origin": "fixture:population_move_origin_existing",
  "dest": "fixture:population_move_dest_existing",
  "persons": 1
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-08-P02-01 | `origin: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:population_move_origin_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-08-P02-02 | `dest: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:population_move_dest_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-08-P02-03 | `persons: u64` | u64 exact integral value; max 18446744073709551615; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 18446744073709551616 → OVERFLOW/RANGE | — |

### SZ-08-P03: Society.AllocateService

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "region": "fixture:society_allocateservice_region_existing",
  "category": "fixture:society_allocateservice_category_existing",
  "qty": "10"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-08-P03-01 | `region: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:society_allocateservice_region_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-08-P03-02 | `category: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:society_allocateservice_category_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-08-P03-03 | `qty: Qty` | canonical Qty | MISSING_FIELD | `NaN` → BAD_NUMBER; `99999999999999999999999999999999` → OVERFLOW; negative → RANGE | — |


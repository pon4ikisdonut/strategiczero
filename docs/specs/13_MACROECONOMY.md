# SZ-SPEC-13 — Макроэкономика

**Milestone:** P2/P7 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

GDP, цены, зарплаты, занятость, отрасли, реальные/номинальные показатели, торговый баланс, региональный рост; bounded model, не реальные прогнозы.

## 2. Модель и абстрактные формулы

GDP=C+I+G+X−M; VA=output−intermediateInput; realGDP=nominal/priceIndex.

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

Критерий готовности: проверены тесты SZ-13-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. Национальные счета, макроциклы и показатели

Суммы физического выпуска, номинального денежного значения, реального индекса, stock и flow должны быть различимы. GDP не равен cash, финансовая операция не окончательное потребление, импорт не отечественный выпуск. У каждого показателя period, unit, currency, deflator/baseYear, confidence, revision. Реальный рост не рассчитывается по номиналу без явного comparable deflator.
| Показатель | Формула/период | Ошибка интерпретации |
|---|---|---|
| Value added | output−intermediate inputs | не суммировать промежуточный продукт повторно |
| Expenditure GDP | C+I+G+X−M | не считать кредит GDP |
| Utilization | productive hours/capacity | n/a при capacity=0 |
| Unemployment | unemployed active / active | не делить на всю population |
| CPI-like index | Σ basket weight×price relative | отсутствующая цена не ноль |
| Real GDP index | nominal/base price index | не смешивать разные валюты/базы |
| Trade balance | exports−imports, comparable value | не баланс treasury |
| Regional income | household receipts−taxes | не весь corporate revenue |
| Debt ratio | debt / nominal GDP | n/a при missing/zero GDP |
| Welfare | weighted access/affordability/income | не реальный медицинский прогноз |
Сектора: primary extraction/agriculture, industry, construction, services, public sector, research/technology. Определить mapping recipe output и final/intermediate usage; проданный промежуточный товар записывается как input downstream, итоговая value added исключает двойной счет. Государственный заказ учитывает фактические поставки и услуги, не всю будущую смету договора. Выдача кредита изменяет assets/liabilities, а не real output. Запас в складе отражается inventory valuation по конкретной accounting policy без скрытого пересчета денег.
Synthetic monthly example: C50, I20, G10, X15, M5 → nominal GDP90. В отраслевом счете output150−intermediate60=90. Если доступные данные дают 85, статистическое расхождение 5 публикуется с coverage, не принудительно исправляется. Номинал 110 и index1.10 дают base-price 100. Нулевая база роста undefined. Изменение basket weights создает новый version и требует method for chain linking, не подмена истории.
Модель shock: event source, domain, affected variable, time curve, duration, recovery conditions, confidence. Цена может измениться из-за scarcity, объем зависит от labor/inputs; не умножать GDP напрямую вместо causal events. Product shortages влияют на real consumption; социальная реакция через unmet demand и policy effectiveness. Long-run caps ограничивают price rate, finite demand, budget interest, labor growth, technology progression. Никакие балансные значения не являются реальным макропрогнозом.
Закрытие периода: закрыть subledgers, проверить units, собрать sector accounts, согласовать expenditure/production views, сохранить revision, публиковать только authorized data. Поздняя поправка вводит revision с reason. Передача отчета в UI не мутирует ledger. Тесты: завод A продал input B, не считать дважды; долг не GDP; импорт уменьшает expenditure view; купленная но недоставленная партия не domestic output; месячные суммы совпадают с годовой агрегацией; неизвестный дефлятор не дает реального роста; ускоренный год равен помесячному replay. UI с графиками номинал/реальный, coverage and source, sector breakdown и drill-down к событиям.

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-13-G01 | C50 I20 G10 X15 M5; sector output150 inputs60. | ClosePeriod. | GDP90 both views, no discrepancy. |
| SZ-13-G02 | Nominal100→110, priceIndex1→1.1. | ReportGrowth. | Nominal+10%, real0% at declared rounding. |
| SZ-13-G03 | Factory A sells intermediate40 to B, B final output70. | Aggregate sectors. | No double count intermediate, total VA reflects actual input use. |
| SZ-13-G04 | Missing basket price and zero baseline growth metric. | ComputeIndex, ReportGrowth. | Coverage/missing flags; not fabricated inflation or infinity. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-13-P01: Economy.ClosePeriod

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "countryId": "fixture:economy_closeperiod_countryid_existing",
  "period": "2000-02"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-13-P01-01 | `countryId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:economy_closeperiod_countryid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-13-P01-02 | `period: Month` | YYYY-MM valid month | MISSING_FIELD | `2000-13` → INVALID_PERIOD | Close/query only appropriate past/current periods; no duplicate close and no unit mixing. |

### SZ-13-P02: Economy.ComputeIndex

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "basketId": "fixture:economy_computeindex_basketid_existing",
  "period": "2000-02"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-13-P02-01 | `basketId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:economy_computeindex_basketid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-13-P02-02 | `period: Month` | YYYY-MM valid month | MISSING_FIELD | `2000-13` → INVALID_PERIOD | Close/query only appropriate past/current periods; no duplicate close and no unit mixing. |

### SZ-13-P03: Economy.AggregateSector

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "sectorId": "fixture:economy_aggregatesector_sectorid_existing",
  "period": "2000-02"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-13-P03-01 | `sectorId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:economy_aggregatesector_sectorid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-13-P03-02 | `period: Month` | YYYY-MM valid month | MISSING_FIELD | `2000-13` → INVALID_PERIOD | Close/query only appropriate past/current periods; no duplicate close and no unit mixing. |

### SZ-13-P04: Economy.ReportGrowth

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "from": {
    "start": "2000-02-01",
    "end": "2000-03-01"
  },
  "to": {
    "start": "2000-02-01",
    "end": "2000-03-01"
  }
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-13-P04-01 | `from: Period` | typed nonempty interval [start,end), declared cadence | MISSING_FIELD | `{"start":"2000-03-01","end":"2000-02-01"}` → INVALID_INTERVAL | Close/query only appropriate past/current periods; no duplicate close and no unit mixing. |
| SZ-13-P04-02 | `to: Period` | typed nonempty interval [start,end), declared cadence | MISSING_FIELD | `{"start":"2000-03-01","end":"2000-02-01"}` → INVALID_INTERVAL | Close/query only appropriate past/current periods; no duplicate close and no unit mixing. |


# SZ-SPEC-14 — Казна, налоги, долг

**Milestone:** P2 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Fixed-point денежный ledger с двойной записью; cash, reserves, appropriations, debt, arrears отдельно. Дефицит возможен без скрытого создания денег.

## 2. Модель и абстрактные формулы

cash'=cash+receipts+borrow−payments−repay; debt'=debt+issued−redeemed; Σ debits=Σ credits per currency.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Account{id,currency,balance,kind}`
- `JournalEntry{id,tick,lines,cause,txId}`
- `Appropriation{id,limit,spent,reserved}`
- `Debt{id,principal,currency,rate,maturity}`

## 4. Состояния и инварианты

Reservation: pending→held→partiallySettled→spent/released; debt proposed→issued→servicing→matured/defaulted.

Expenses recorded only as economic events; cash and appropriation reservation are separate constraints.

## 5. Команды, проверки и UX

### SZ-14-C01 — `Treasury.Post`

- Payload: `txId:Id; lines:Posting[]`.
- Предусловия и переход: Сбалансировать проводки и проверить лимиты атомарно.
- Граничное условие: Duplicate id возвращает результат; overflow reject.
- UI / проверяемый сценарий: Журнал; несбалансированная запись не изменяет счета.

### SZ-14-C02 — `Fiscal.SetRate`

- Payload: `lawId:Id; taxType:Id; rate:Ratio`.
- Предусловия и переход: Действующий закон, версионировать с effective date.
- Граничное условие: Не ретроактивно без поправки.
- UI / проверяемый сценарий: Налоговый экран; 10%×1000=100.

### SZ-14-C03 — `Treasury.Reserve`

- Payload: `appropriationId:Id; amount:Money`.
- Предусловия и переход: Уменьшить available, не создавать расход.
- Граничное условие: Конкурентные резервы не превышают лимит.
- UI / проверяемый сценарий: Spent/reserved; при 100 запросы 70 и 70 не оба проходят.

### SZ-14-C04 — `Treasury.Settle`

- Payload: `reservationId:Id; amount:Money`.
- Предусловия и переход: Провести платеж, уменьшить резерв.
- Граничное условие: Сверх остатка требует новую проверку.
- UI / проверяемый сценарий: 50 зарезервировано, 30 оплачено, 20 остается.

### SZ-14-C05 — `Debt.Issue`

- Payload: `currency:Id; principal:Money; maturity:Date`.
- Предусловия и переход: Покупатель, рыночные условия, полномочие.
- Граничное условие: Без покупателя cash не появляется.
- UI / проверяемый сценарий: График долга; 1000 повышает debt и cash на 1000.

### SZ-14-C06 — `Debt.Service`

- Payload: `instrumentId:Id; period:Month`.
- Предусловия и переход: Наступил срок; оплатить либо зафиксировать arrears.
- Граничное условие: Не создавать отрицательный cash как скрытый overdraft.
- UI / проверяемый сценарий: Календарь; недостаток 10 отражен в arrears.

## 6. Межсистемные связи

- [11 Законы, указы и программы](11_LAWS_DECREES.md)
- [13 Макроэкономика](13_MACROECONOMY.md)
- [17 Торговля, валюта и санкции](17_TRADE_FX_SANCTIONS.md)
- [20 Фабрики, рецепты и очереди](20_FACTORIES_PRODUCTION.md)
- [37 Консоль и читы](37_CONSOLE_CHEATS.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: проверены тесты SZ-14-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. Бухгалтерский план счетов и примеры транзакций

Предлагаемый Money = signed checked fixed-point minor units per currency. Умножение с промежуточной расширенной разрядностью и явной политикой rounding (ADR P0). Никогда не использовать float для authoritative balance. Отдельно: entityId, accountId, currency, opening/closing balance, transactionId, eventId, period, debit/credit, purpose. Денежный invariant Σ debit=Σ credit для каждой валюты; физические quantities отдельны. Валютная операция проводит обе валюты через clearing, не складывает USD и условную локальную валюту.
| Операция | Debit | Credit | Источник ограничения |
|---|---|---|---|
| налоговый платеж | cash | tax revenue / receivable | tax rule и базовые события |
| заем | cash | debt liability | покупатель и debt policy |
| procurement commitment | encumbrance | offset | appropriation |
| payment | expense/payable | cash | cash и reserve |
| principal repayment | debt liability | cash | maturity |
| interest payment | interest expense | cash | rate/schedule |
| refund | cash | receivable/expense correction | explicit agreement |
| cheat add | cash | cheat adjustment | audit + taint |
| foreign exchange | target clearing/cash | source clearing/cash | отдельные балансные проводки |
Казна имеет cash available, restricted cash, appropriation, receivable, payable, debt principal, accrued interest, arrears. Резерв уменьшает свободный лимит, не является spent. Исполнение bill требует одновременно appropriation и cash (если разрешен кредит, отдельная выдача). Не создавать hidden overdraft. Лимит может быть годовой, месячный, целевой и ministry-specific; period rollover явно закрывает неиспользованную часть или переносит согласно закону. Обязательства следующего периода учитываются отдельно. Публичный бюджет показывает revenue/spend и финансирование, не смешивает deficit/debt.
Пример: cash1000, appropriation600, reserve A400 и B200. available0, cash1000. Оплата A150 → cash850, spent150, reserved450, available0. Отмена остатка A250 → reserve200, available250. Новый запрос300 отклоняется, даже если cash850. Пользователь видит, что проблема в статье, не деньгах. Отдельный reserve после пересмотра бюджета возможен через закон. Повтор платежа с тем же txId возвращает original ack.
DebtInstrument: issueDate, maturityDate, principal, currency, creditor, schedule type, rate, outstanding, arrears, version, status. Toy interest = principal×periodRate; amortizing/bullet schedules explicit; payment allocates interest/principal by rule. При недостатке cash начислить arrears, возможный дефолт влияет на risk/reputation по событиям; заем без покупателя не создает funds. Если buyer simulated, его finance asset и перевод cash в одной транзакции. Debt restructuring создает согласованный новый instrument и settlement, старый сохраняется в archive.
Fiscal template: base definition, brackets, thresholds, marginal rates, effective interval, exemptions, collection delay, source law. Tax due computed once per taxable event ID. Возврат требует reason и link to prior receipt. Tests: zero/negative/overflow amounts; unbalanced lines; forgotten currency; reserve race; partial payment; canceled reserve; duplicate tax period; interest due without cash; foreign clearing mismatch; save mid-period then close. UI ledger filters, currency/cash view, appropriation detail, obligations calendar, debt maturity ladder, actual versus forecast.

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-14-G01 | Cash1000, appropriation600, reserves A400/B200. | Settle A150, cancel A250, reserve new300. | Cash850, spent150, held200, available250; new300 denied. |
| SZ-14-G02 | Posting debit100 credit90 same currency. | Treasury.Post. | Unbalanced rejection, ledger unchanged. |
| SZ-14-G03 | Debt principal1000 buyer authorized, maturity due, cash insufficient10. | Issue then Service. | Initial cash/debt+1000, unpaid10 arrears explicit, no hidden overdraft. |
| SZ-14-G04 | Two concurrent reserves70 against100 at same revision. | Reserve both. | One holds70, other denied/stale; no total140. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-14-P01: Treasury.Post

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "txId": "fixture:treasury_post_txid_new",
  "lines": [
    {
      "account": "fixture:cash",
      "currency": "fixture:currency",
      "debit": "10",
      "credit": "0"
    },
    {
      "account": "fixture:counter",
      "currency": "fixture:currency",
      "debit": "0",
      "credit": "10"
    }
  ]
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-14-P01-01 | `txId: Id` | ID ref (common contract) | MISSING_FIELD | reuse same ID with changed payload → ID_CONFLICT | — |
| SZ-14-P01-02 | `lines: Posting[]` | versioned typed schema | MISSING_FIELD | `raw_eval()` → BAD_TYPE; missing nested required field → MISSING_FIELD at nested path | Require balanced debit/credit per currency and valid accounts. |

### SZ-14-P02: Fiscal.SetRate

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "lawId": "fixture:fiscal_setrate_lawid_existing",
  "taxType": "fixture:fiscal_setrate_taxtype_existing",
  "rate": "0.25"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-14-P02-01 | `lawId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:fiscal_setrate_lawid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-14-P02-02 | `taxType: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:fiscal_setrate_taxtype_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-14-P02-03 | `rate: Ratio` | fixed decimal in permitted policy range, default ratio 0..1 | MISSING_FIELD | `-0.01` → RANGE; `NaN` → BAD_TYPE | Tax rule may supply narrower legal limit; compare exact fixed representation. |

### SZ-14-P03: Treasury.Reserve

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "appropriationId": "fixture:treasury_reserve_appropriationid_existing",
  "amount": "10"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-14-P03-01 | `appropriationId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:treasury_reserve_appropriationid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-14-P03-02 | `amount: Money` | fixed minor Money | MISSING_FIELD | `NaN` → BAD_NUMBER; `99999999999999999999999999999999` → OVERFLOW; negative → RANGE | — |

### SZ-14-P04: Treasury.Settle

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "reservationId": "fixture:treasury_settle_reservationid_existing",
  "amount": "10"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-14-P04-01 | `reservationId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:treasury_settle_reservationid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-14-P04-02 | `amount: Money` | fixed minor Money | MISSING_FIELD | `NaN` → BAD_NUMBER; `99999999999999999999999999999999` → OVERFLOW; negative → RANGE | — |

### SZ-14-P05: Debt.Issue

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "currency": "fixture:debt_issue_currency_existing",
  "principal": "10",
  "maturity": "2000-02-29"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-14-P05-01 | `currency: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:debt_issue_currency_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-14-P05-02 | `principal: Money` | fixed minor Money | MISSING_FIELD | `NaN` → BAD_NUMBER; `99999999999999999999999999999999` → OVERFLOW; negative → RANGE | — |
| SZ-14-P05-03 | `maturity: Date` | ISO YYYY-MM-DD; valid Gregorian date; campaign range when relevant | MISSING_FIELD | `2100-02-29` → INVALID_DATE; `2222-13-01` → INVALID_DATE | — |

### SZ-14-P06: Debt.Service

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "instrumentId": "fixture:debt_service_instrumentid_existing",
  "period": "2000-02"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-14-P06-01 | `instrumentId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:debt_service_instrumentid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-14-P06-02 | `period: Month` | YYYY-MM valid month | MISSING_FIELD | `2000-13` → INVALID_PERIOD | Close/query only appropriate past/current periods; no duplicate close and no unit mixing. |


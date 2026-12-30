# SZ-SPEC-14 — Казна, налоги, долг

**Milestone:** P2 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Fixed-point денежный ledger с двойной записью; cash, reserves, appropriations, debt, arrears отдельно. Дефицит возможен без скрытого создания денег.

## 2. Модель и абстрактные формулы

cash'=cash+receipts+borrow−payments−repay; debt'=debt+issued−redeemed; Σ debits=Σ credits per currency.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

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

Критерий готовности: все SZ-14-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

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

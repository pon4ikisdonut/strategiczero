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

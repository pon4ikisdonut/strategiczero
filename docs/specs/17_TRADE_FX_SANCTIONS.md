# SZ-SPEC-17 — Торговля, валюта и санкции

**Milestone:** P2/P3 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Договоры поставок, тарифы, импорт/экспорт, курсы, резервы, санкции, инвестиции. Правовые ограничения без инструкций их обхода.

## 2. Модель и абстрактные формулы

landedCost=qty×price×FX+tariff+freight+fee; баланс каждой валюты через clearing.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `TradeContract{id,parties,goods,qty,price,currency,delivery}`
- `FxQuote{base,quote,rate,expiry}`
- `Restriction{issuer,target,scope,interval,exception}`

## 4. Состояния и инварианты

Trade contract: draft→signed→active→partial→fulfilled/disputed/cancelled; FX quote issued→used/expired.

Trade restriction starts at effective date; existing export contracts enter review where legal rules require.

## 5. Команды, проверки и UX

### SZ-17-C01 — `Trade.Sign`

- Payload: `draftId:Id; signatures:Set`.
- Предусловия и переход: Проверить стороны и экспорт; зафиксировать terms.
- Граничное условие: Одна подпись не активирует.
- UI / проверяемый сценарий: Редактор контракта.

### SZ-17-C02 — `FX.Exchange`

- Payload: `quoteId:Id; amount:Money`.
- Предусловия и переход: Действующая котировка, reserve; проводки по валютам.
- Граничное условие: Истекшая котировка rejected.
- UI / проверяемый сценарий: Превью курса; нельзя списывать USD как EUR.

### SZ-17-C03 — `Trade.Restrict`

- Payload: `lawId:Id; scope:Filter`.
- Предусловия и переход: Версионировать ограничение и исключения.
- Граничное условие: Товар вне scope доступен; существующие сделки review.
- UI / проверяемый сценарий: Матрица ограничений.

### SZ-17-C04 — `Trade.AcceptDelivery`

- Payload: `contractId:Id; arrivalId:Id; qty:Qty`.
- Предусловия и переход: Фактическая приемка, уменьшить outstanding, оплатить.
- Граничное условие: Недостача не закрывает полную сделку.
- UI / проверяемый сценарий: 80 из 100 оставляет 20.

## 6. Межсистемные связи

- [14 Казна, налоги, долг](14_TREASURY_TAX_DEBT.md)
- [16 Рынки и ресурсы](16_RESOURCES_MARKETS.md)
- [21 Склады и физическая бухгалтерия](21_WAREHOUSES_INVENTORY.md)
- [22 Транспорт и логистика](22_LOGISTICS_TRANSPORT.md)
- [31 Конструктор договоров](31_TREATY_DESIGNER.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-17-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.

## 8. Международная торговля, валютный settlement и ограничения

Контракт содержит parties, resource/version, unit/qty, unit price/currency, payment schedule, ownership-transfer event, delivery window, allowed substitution, quality tolerance, freight responsibility, fee responsibility, escrow, cancellation, dispute and legal instruments. Typed fields mandatory; prose terms can be displayed but not executed as scripts. Signature freezes terms. Amendment creates exact new revision; arrived/paid events from old terms stay historical. Trade ledger tracks buyer/seller and legal exporter/importer; physical shipment remains separate.
Example: contract100 units at5 currency/unit, tariff10%, freight40 → landed cost590 before extras. Buyer reserves appropriate amount according to delivery schedule. Shipment delivers60, obligation reduces to40 and payment calculated by declared terms. Customs event checks policy version effective at time; avoid double tariff on same crossing event. If a trade restriction enters force during transit, contract enters review under explicit rule; don't delete cargo. Humanitarian exceptions encoded legally, not ad hoc bypass or instructions evading real restrictions.
FX model: per-currency account, quote pair, rate precision, validFrom/expiry, spread and source revision. For exchange use balanced independent postings through clearing; residual rounding explicitly assigned. Example source100 in A at quote2 B/A less declared fee2 B → gross200, net198; source debit100 and target credit198 with fee/clearing recorded. Cannot sum raw denominations. Expired quote reject and show recalculation; no borrowing through hidden negative foreign reserve. Macro exports and imports valued in common base per declared period conversion, separate from cash.
| Restriction | Scope fields | Effect |
|---|---|---|
| tariff | goods, partner, rate, time | extra settlement at customs |
| quota | quantity/unit, period, partner | reserve allowable volume |
| embargo | resource tags, direction, interval | deny new orders; existing review |
| sanctions | legal instrument, target, affected actions | enforce typed policy |
| exemption | allowed category, beneficiary, signed authority | limited declared permission |
| sanctions relief | restriction ID, trigger date, conditions | remove future effect |
Order completion conditions: accepted quantity equals target, required payment settled, disputes handled or outstanding explicitly marked. Early cancellation releases only uncommitted future reserves; already delivered inventory not removed or returned automatically. Contract expiry doesn't erase unpaid invoices. Market and trade operate on same stock/money ledgers, no duplicate ownership. Cross-border logistics quote checks transit access and stock at origin; shipment payment tied to arrival event ID.
Tests: partial delivery80/100; tax applies once; wrong currency; expired quote during speed warp; embargo on goods outside scope; humanitarian exception with valid authorization; unauthorized exception denied; cancellation with transit; duplicate invoice event; unknown exchange rate returns estimate/blocked, not 0; trade balance reports correct valuation. UI contract designer, pricing summary, shipment map, currency accounts, tariff/restriction matrix, period trade ledger.

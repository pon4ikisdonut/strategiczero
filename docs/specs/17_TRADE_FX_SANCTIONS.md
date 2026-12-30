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

# SZ-SPEC-16 — Рынки и ресурсы

**Milestone:** P2 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Нефть, топливо, газ, уголь, гражданский абстрактный уран, пища, вода, MWh, сталь, алюминий, медь, редкоземельные, литий, химикаты, электроника, чипы, бетон, станки, детали, consumer goods. У каждого единица и storage class.

## 2. Модель и абстрактные формулы

P'=clamp(P×[1+α×(D−S)/max(D,S,ε)],floor,cap); fixed unit conversion.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Resource{id,unit,scale,storageClass,shelfLife,substitutes}`
- `MarketOrder{id,side,good,qty,limit,owner,expiry}`
- `Fill{id,buy,sell,qty,price}`

## 4. Состояния и инварианты

Order: open→partial→filled/cancelled/expired; price quote indicative/firm/expired.

Matching must reserve both money and goods; limit price not guaranteed settlement if fees exceed declared bound.

## 5. Команды, проверки и UX

### SZ-16-C01 — `Market.PlaceBuy`

- Payload: `resourceId:Id; qty:Qty; limit:Money`.
- Предусловия и переход: Положительный объем, денежный резерв.
- Граничное условие: Цена сверх лимита не проходит.
- UI / проверяемый сценарий: Стакан; cancel освобождает остаток.

### SZ-16-C02 — `Market.PlaceSell`

- Payload: `lotId:Id; qty:Qty; limit:Money`.
- Предусловия и переход: Free usable lot, reserve.
- Граничное условие: Damaged не продается как usable.
- UI / проверяемый сценарий: Наличие; двойной sell отклонен.

### SZ-16-C03 — `Market.Match`

- Payload: `marketId:Id; tick:Tick`.
- Предусловия и переход: Совместимые лимиты и доступ; fill и ledger.
- Граничное условие: Partial сохраняет остаток.
- UI / проверяемый сценарий: Сделки; buy100/sell40→40.

### SZ-16-C04 — `Market.Reprice`

- Payload: `marketId:Id; period:Period`.
- Предусловия и переход: Ограниченный пересчет по спросу и предложению.
- Граничное условие: Нулевой объем last known/unknown.
- UI / проверяемый сценарий: График цены; нет supply→cap, не infinity.

## 6. Межсистемные связи

- [14 Казна, налоги, долг](14_TREASURY_TAX_DEBT.md)
- [17 Торговля, валюта и санкции](17_TRADE_FX_SANCTIONS.md)
- [19 Энергетика и коммунальные сети](19_ENERGY_UTILITIES.md)
- [20 Фабрики, рецепты и очереди](20_FACTORIES_PRODUCTION.md)
- [21 Склады и физическая бухгалтерия](21_WAREHOUSES_INVENTORY.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-16-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.
